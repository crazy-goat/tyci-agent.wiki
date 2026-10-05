# SDR v0.7.0: Message bus

Status: **Draft**. Date: 2026-10-05.

Links: [[Home]] | previous: [[SDR-v0.6.0-Removals]] | next: [[SDR-v0.8.0-Async-Tools-and-Roles]]

Sources: roadmap `tyci-plan-v4.md` (milestone v0.7.0), background `tyci-orchestrator-plan.md` (A16, A17, A34a, A55, A59), bus proposal `tyci-message-bus.md`. Code references below were checked in the repository on 2026-10-05 (commit `400c5cc`). Line numbers drift; search by name if they do not match.

## 1. Context and goal

Today tyci has **five partial channels** that move information between the user, the main conversation, and background jobs:

1. `eventbus/` (a pub/sub bus whose only production consumer is the TUI jobs panel; a full channel silently drops the event).
2. The single `Registry.SetOnEvent` slot in `jobs/registry.go` (one callback; setting it again replaces the old one).
3. The job mailbox (`Registry.Post` / `DrainMessages`, per job id) used by the `message` tool, `/msg`, and `tools.notifyToParent`.
4. The `jobs.Notifier` queue (`jobs/notify.go`, cap 64 with silent drop of the oldest) wrapped by the global `JobNotices`.
5. The TUI input queue and commands channel (user lines are merged with notices by `mergeNextMessages`).

Each has its own rules for dropping, ordering and de-duplication (`QuestionSeq`, `MarkQuestionShown`, `ResidualMailbox` sweep with cap 5). This is the source of several past bugs (the TODO at `main.go` "item 54 review finding 2", duplicated ask notices, notices lost when a fork ends).

**Goal of v0.7.0 (from the plan):** one typed bus replaces the partial channels.

**Exit criterion (from the plan):** `eventbus/`, the mailbox, the Notifier queue and the single `SetOnEvent` slot are deleted.

**What the user sees afterwards:**
- Nothing changes visually, except: completion notices and questions are never lost; a question is shown once; a message to a finished agent is not swallowed; and when the orchestrator is busy, the user can still get a fast, read-only answer from a forked "btw" agent (A16, A17).
- Internally: one place to look for "who got which message", with a JSON-serializable message format so a later daemon can add a transport (A34a).

## 2. Scope and out of scope

**In scope (the five plan issues):**
1. feat(bus): typed JSON messages, direct and subtree broadcast (A59, A34a)
2. feat(bus): durable delivery for results, questions and missed pings; nothing is dropped (A55)
3. refactor(jobs): notices and mailbox go through the bus
4. refactor: remove `eventbus/` and the `SetOnEvent` slot
5. feat(conductor): btw-style fork answers while the orchestrator is busy (A16, A17)

**Out of scope (do not build):**
- Network transport, `RemoteBus`, acks, resumable cursors (daemon, v0.12.0 and later).
- Replacing `stream.Event` or `agent.Sink`. They stay as they are.
- Async tools and background handoff on a bus message (v0.8.0). v0.7.0 only makes sure the bus can carry such a message later.
- Decisions (`decision.request/reply`), ask timeouts (`ask.expired`), restart/kill escalation (v0.8.0).
- Ping colours in the TUI (v0.9.0). Pings and the watchdog already exist from v0.5.0; v0.7.0 only routes their `ping.missed` event through the bus as a Durable message. See open question 2.
- Role addressing ("all reviewers"). Only agent, orchestrator, user, TUI and subtree.
- Log rotation and retention.

## 3. Background: the current code that matters

All paths are relative to `/Users/piotr.halas/work/crazy-goat/tyci-agent`.

| Piece | Where | What it does today |
|---|---|---|
| `eventbus.Bus` | `eventbus/bus.go` | `Publish(topic, payload)` fans out to buffered channels; a full channel drops the event (select with `default`). |
| `eventbus.Coalesced` | `eventbus/coalesce.go` | Keeps only the newest event per key; `Ready()` signal plus `Drain()`; `WithReplaces` compares ordering. This logic is worth keeping. |
| `jobEventBus`, `JobNotices` | `main.go:36`, `main.go:44` | Process-wide globals. |
| `wireTools()` | `main.go:~838-1000` | Calls `JobRegistry.SetOnEvent(...)`. The closure publishes `"job.updated"` on `jobEventBus`, turns a blocked `ask_parent` into a notice (`Post` to parent mailbox, or `NotifyQuestion` on main), and sweeps `j.ResidualMailbox` to main (cap `residualMailboxSweepCap = 5`). Ends with `tools.SetJobNotifier(JobNotices)`. |
| `Registry.SetOnEvent` | `jobs/registry.go:37` | One `onEvent func(Job)` slot; called outside the lock at start, on completion, on `ask`, on `SetProgress` (around `registry.go:893`). `Job.EventSeq` is a per-job counter (`eventSnapshotLocked`). |
| Mailbox | `jobs/registry.go:983-1030` (`Post`, `IsLive`, `DrainMessages`), `Job.mailbox`, `Job.ResidualMailbox` (`jobs/job.go:276`) | Per-job FIFO of strings, only for live jobs (`jobLive`). |
| Mailbox tools | `tools/message.go` (`JobMailbox`, `SetJobMailbox`, `JobMailboxNextMessages`), `msgcmd.go` (`/msg`), `btw.go:160-167` (`jobMailboxAdapter`) | Wire the mailbox into agent loops via `agent.Config.NextMessages`. |
| `notifyToParent` | `tools/bgbash.go:186` | Posts to parent mailbox, else forwards to `jobNotifier` with a "forwarded here" tag. Same routing is duplicated in `main.go` (ask notices) and `btw.go:569` (btw results). |
| `jobs.Notifier` | `jobs/notify.go` | FIFO of notice strings, cap `maxPendingNotices = 64`, `Signal()` cap-1 channel, `NotifyQuestion`/`MarkQuestionShown` de-dup keyed by `(jobID, QuestionSeq)`. |
| Orchestrator consumers | `tui_mode.go:~312-345` (`drainJobNotices`, `select` on `JobNotices.Signal()`), `interactive.go:~103-125`, `commands.go:536` | Merge user lines and notices with `mergeNextMessages` (`main.go:60`), start an idle turn on `Signal()`. |
| TUI jobs panel | `display/tui_jobs_api.go` (`SetJobEventBus`, `subscribeJobUpdates`, `forwardJobUpdates`), `commands.go:631` | Subscribes with `SubscribeCoalesced("job.updated", ...)` and forwards to `prog.Send`. |
| Fork / resume | `btw.go:~225-250` (resume creates a **new** job id), `fork.go:57` (`ForkChildJob`) | Each of these wires `cfg.NextMessages = tools.JobMailboxNextMessages(jobID)`. |
| btw | `btw.go:510` (`startBtw`), `tools/btw_readonly.go:21` (`BtwReadOnlyGate`), `maxBtwEvaluations = 32` (`btw.go:326`), `promote_btw` tool | Read-only side agent started by `/btw`; its result goes to the parent as a notice. Allowed tools: agents, find, help, read, skills, web. |
| Busy turn | `conductor/conductor.go:202` (`Submit`, `ErrTurnInFlight`) | The conductor knows when a turn is in flight. |

Facts to keep in mind (verified):
- `SetProgress` **does** fire `onEvent` (`registry.go` around 874-901). Only `TouchActivity` does not.
- Resume and fork create a **new job id**. There is no stable agent id today. Messages to an old id stop working after a resume.
- Tests swap the globals (`withTestWiring` in `wiring_test.go:62`). New code must not add more globals.

## 4. Design

Principle: **smallest bus that replaces the five channels.** One package `bus`, in-process, pull-based subscribers, two delivery classes, one optional journal file.

### 4.1 Package and files

```
bus/
  message.go    // Message, Addr, Kind, Class, Origin, Payload registry
  bus.go        // Bus: Publish, Subscribe, Close
  queue.go      // per-subscriber queue: durable FIFO + latest (coalesced) map
  route.go      // address matching, subtree resolution
  journal.go    // optional append-only JSONL writer + reader
  *_test.go
```

The coalescing logic is moved from `eventbus/coalesce.go` (map by key in first-seen order, replace only if newer). Do not keep both.

### 4.2 Message

```go
package bus

type Kind string // "job.status", "notice.completion", ...

type Class uint8

const (
    Durable Class = iota // never dropped, journaled
    Latest               // coalesced by key: only the newest value per key survives
)

type Origin string

const (
    OriginHuman  Origin = "human"
    OriginSystem Origin = "system"
    OriginAgent  Origin = "agent"
)

// Addr says who sends or receives.
type Addr struct {
    Type string `json:"type"` // "user" | "orchestrator" | "agent" | "tui" | "subtree"
    ID   string `json:"id,omitempty"` // agent id for "agent" and "subtree"
}

type Message struct {
    Seq     uint64          `json:"seq"`      // assigned by Publish under one lock; bus-wide; also the message id
    At      time.Time       `json:"at"`
    Kind    Kind            `json:"kind"`
    From    Addr            `json:"from"`
    To      Addr            `json:"to"`
    ReplyTo uint64          `json:"reply_to,omitempty"` // Seq of the request (ask/answer)
    Origin  Origin          `json:"origin"`
    Payload json.RawMessage `json:"payload"`
}
```

Decision for the junior dev: the payload is stored as `json.RawMessage` **only on the wire/journal**. In memory, the producer passes a typed Go value through a helper:

```go
// Register declares a Kind once (in package init of the producer, or in bus/kinds.go).
func Register[T any](kind Kind, class Class, key func(Message, T) string /* nil for Durable */) 

// Typed publish: encodes payload to JSON, returns the assigned Seq.
func Publish[T any](b *Bus, kind Kind, from, to Addr, origin Origin, p T) (uint64, error)

// Typed decode for consumers.
func Decode[T any](m Message) (T, error)
```

Why JSON everywhere (not typed values in memory): A34a says messages must be serializable so a daemon can add a transport later. Encoding once at `Publish` also removes aliasing bugs (a consumer cannot mutate a shared payload). Cost is small for the message sizes here. If a reviewer disagrees, see open question 1.

Rules:
- Publishing an unregistered Kind returns an error. The producer cannot choose the class; the registry does.
- `Seq` is the id. No ULID, no extra dependency. After a restart, `Seq` continues from the journal tail.
- `Origin`: only `OriginHuman` becomes a plain user turn for the model. System and agent messages reach the model as a tagged line, for example `[notice from=agent:job-17 kind=notice.completion] ...`. (The existing text formats such as `[background job] ... is BLOCKED ...` are kept as the formatted body; do not rewrite them in v0.7.0.)

### 4.3 Kinds (v0.7.0)

Add a Kind only when it has a producer and a consumer in this milestone.

| Kind | Class | Key | Producer | Consumer |
|---|---|---|---|---|
| `job.status` | Latest | `job:<jobID>` | publisher adapter in `main.go` (5.4), fed by `jobs.Registry` events (replaces `"job.updated"`) | TUI jobs panel |
| `notice.completion` | Durable | | bg bash done, subagent done, btw result (`tools/bgbash.go`, `main.go` hook, `btw.go`) | orchestrator or parent agent |
| `ask.request` | Durable | | `ask_parent` (hook in `main.go`) | parent or orchestrator |
| `agent.message` | Durable | | `message` tool, `/msg` | target agent |
| `btw.answer` | Durable | | btw fork | TUI and orchestrator |
| `ping.missed` | Durable | | the v0.5.0 ping/watchdog code (wired in 5.3) | orchestrator or parent |

Notes:
- `job.status` payload is a bus-local `JobStatus` struct (the `bus` package must not import `jobs`) with only the fields the TUI jobs panel reads: job id, parent id, kind, name, status, progress text, started/ended times, and whether a question is pending. The publisher adapter (5.4) converts `jobs.Job` into `JobStatus`. The bus-wide `Seq` replaces `EventSeq` as the ordering rule for coalescing.
- User input to the **main** orchestrator stays as it is in v0.7.0 (the TUI input queue). Moving user input onto the bus is not in the plan. Do not do it.

### 4.4 Addressing

| Address | Meaning |
|---|---|
| `{orchestrator}` | The main conversation (replaces `JobNotices`). |
| `{agent, ID}` | One agent's inbox (replaces the job mailbox). |
| `{tui}` | The TUI (jobs panel, btw answers). |
| `{subtree, ID}` | Broadcast to agent `ID`'s own subagents and theirs, **never up** (A59). `ID == ""` means the orchestrator's whole tree. The sender itself is not a receiver. |

A59 says everyone may broadcast, but only down the tree. Enforcement in `Publish`: `To.Type == "subtree"` is allowed only if `To.ID == From.ID` (an agent may broadcast only to its own subtree) or `From` is the orchestrator. Anything else returns `ErrBroadcastNotDown`.

Subtree resolution needs parent links. The bus does not know about jobs, so the host injects a function:

```go
type Tree interface {
    ParentOf(agentID string) (parentID string, ok bool) // "" parent = child of orchestrator
    IsLive(agentID string) bool
}
bus.New(bus.WithTree(tree))
```

`jobs.Registry` implements this (it has `ParentID` on each job; `IsLive` already exists at `jobs/registry.go:997`).

**Unknown or finished recipient:** a message to an agent that is not live is **not dropped**. The bus rewrites the destination to `{orchestrator}` and sets `Origin=OriginSystem` with a prefix in the formatted text ("for agent X, which has already finished"). This replaces `residualMailboxSweepCap`, the "cap 5" sweep and the three duplicated "forwarded here instead" code paths.

Direct messages from an agent are allowed only to its parent or to the orchestrator (same rule as the bus proposal, open question 4 in section 8).

### 4.5 Bus API

```go
type Bus struct { /* mu, seq, subs, journal, tree */ }

func New(opts ...Option) *Bus
func (b *Bus) Publish(m Message) (uint64, error) // never blocks on consumers
func (b *Bus) Subscribe(name string, f Filter) *Sub
func (b *Bus) Close() error

type Filter struct {
    To    []Addr // match by address; "subtree" messages are matched through Tree
    Kinds []Kind // exact; empty = all
}

type Sub struct{ /* ... */ }
func (s *Sub) Ready() <-chan struct{} // cap-1 level signal, like eventbus.Coalesced.Ready
func (s *Sub) Drain() []Message       // durable FIFO first, then Latest in first-seen order
func (s *Sub) Close()
```

There is **no `Request`/`Reply` method**. An ask is `Publish(ask.request)`; the reply carries `ReplyTo`.

### 4.6 Per-subscriber queue and "nothing is dropped" (A55)

- **Durable:** one FIFO slice. No hard cap, nothing is dropped. At `warnDepth` (a constant, 1024) queued messages the bus publishes one warning notice per crossing to the agent's parent (the orchestrator if the agent has none) (A55; the warning in the tree arrives in v0.9.0).
- **Latest:** a map by key in first-seen order; a new message replaces the old one only if its `Seq` is higher.
- `Drain` returns Durable first, then Latest. The user-first merge in `mergeNextMessages` is untouched because user input is not on the bus in v0.7.0.
- Producers never block: `Publish` takes the bus lock, assigns `Seq`, appends to each matching subscriber queue, signals `Ready` (non-blocking send on a cap-1 channel), and returns. The journal write is described next.

```mermaid
stateDiagram-v2
    [*] --> Published: Publish(m)
    Published --> Rejected: unregistered kind / broadcast up
    Published --> Routed: Seq assigned, class from registry
    Routed --> QueuedDurable: class=Durable
    Routed --> QueuedLatest: class=Latest (replace same key if newer)
    QueuedDurable --> Journaled: append JSONL (synchronous)
    QueuedDurable --> Drained: sub.Drain()
    QueuedLatest --> Drained: sub.Drain()
    Drained --> [*]
    Rejected --> [*]
```

### 4.7 Journal (optional file, minimal)

- Only **Durable** messages are written, one JSON object per line, to `<session dir>/bus.jsonl`; the host passes the path with `bus.WithJournal(path)`. If no path is given, the bus runs in memory only (tests).
- The write is synchronous, under a journal mutex, after the bus lock is released. Message rates are low. Do not add an fsync policy or a writer goroutine.
- Secrets: the line is passed through the redaction function that the v0.5.0 logs issue adds (the runlog redact function). No such function exists in the code today, so this step depends on that issue; the host passes it with `WithRedactor`.
- On `New`, if the file exists, read the last complete line, set `Seq` to its value, and ignore a torn (incomplete) last line.
- Replay of history for a late-attaching TUI is **not** built in v0.7.0 (the jobs panel only needs the Latest state, and `job.status` is Latest and in memory).

### 4.8 Ask and answer in v0.7.0

The existing blocking mechanism (`Registry.Ask`, `Registry.Answer`, `QuestionSeq`, `Waiting` status) **stays** in v0.7.0. The plan moves async `ask_parent` to v0.8.0. In v0.7.0 the bus only replaces the *notification* of a question:

- The `SetOnEvent` hook's ask branch becomes `Publish(ask.request)` to the parent's address (`ParentOf`), or to the orchestrator when there is no live parent.
- Because the bus delivers once per Seq to one inbox, `Notifier.NotifyQuestion` and `MarkQuestionShown` are deleted. The remaining duplicate path is the blocking `subagent` call's handoff message (`tools/subagent.go` `handOff` / `markQuestionsShown`). Replace the shown-key mechanism with this rule: the handoff message and the notice carry the same `(agent id, QuestionSeq)`; the **consumer** (the code that formats inbox messages for the model) skips an `ask.request` whose `(agent id, QuestionSeq)` it has already shown. That is a small `map[key]struct{}` in the orchestrator consumer, not a bus feature.
- The `wait` tool still returns `Waiting`/`Question` from the registry. Its `QuestionHasWaiter` check (B7) in the old hook is replaced by the same consumer-side rule. Keep `QuestionHasWaiter` in the struct if tests need it; remove only if unused after the change (`go vet` and `grep` decide).

```mermaid
sequenceDiagram
    participant C as Child agent (ask_parent)
    participant R as jobs.Registry
    participant A as publisher adapter (main)
    participant B as bus.Bus
    participant P as Parent inbox (agent or orchestrator)
    participant M as Model (next iteration)
    C->>R: Ask(question) -> status waiting_answer
    R->>A: JobEvent(job with question)
    A->>B: Publish(ask.request, To=ParentOf(child))
    B->>P: queue (Durable) + journal
    P->>M: Drain() at next NextMessages call
    M->>R: answer_job(child, text)
    R->>C: existing Registry.Answer path (child resumes; no bus message)
```

### 4.9 btw-style fork answers while the orchestrator is busy (A16, A17)

Rule from the plan: a fast fork answers the user while the orchestrator is busy, but it **only suggests actions to the main orchestrator; it never starts or cancels runs**.

Minimal design, reusing what exists:
- Trigger: the TUI has a user line and `conductor.Submit` would return `ErrTurnInFlight` (the orchestrator is mid-turn). Instead of only queueing the line, the TUI **also** calls `startBtw` with that line (the same function `/btw` uses, `btw.go:510`). The line is still queued for the orchestrator as today (user first). This is **always on** when the orchestrator is busy; there is no config key. Lines starting with `/` are not forwarded.
- The fork runs with `tools.BtwReadOnlyGate()` (read, find, web, agents, skills, help), so it cannot start or cancel runs by construction. It has no `subagent`, `kill_job` or `bash` tools.
- Its answer is published as `btw.answer` (Durable) to `{tui}` (shown in the chat as a block) **and** to `{orchestrator}` as a suggestion, with `Origin=OriginAgent`, formatted as `[btw suggestion] ...`. The orchestrator model decides what to do; `promote_btw` still exists for the existing promotion path.
- Limit: reuse the existing `maxBtwEvaluations` (32); no new limiter.

```mermaid
sequenceDiagram
    participant U as User
    participant T as TUI
    participant O as Orchestrator (busy turn)
    participant F as btw fork (read-only)
    participant B as bus.Bus
    U->>T: types a line while O is busy
    T->>O: queue line (unchanged)
    T->>F: startBtw(line)
    F->>F: read-only tools, quick answer
    F->>B: Publish(btw.answer, To=tui)
    F->>B: Publish(btw.answer, To=orchestrator, Origin=agent)
    B->>T: show answer block
    B->>O: delivered at next NextMessages call
```

### 4.10 Configuration

No new config keys. The journal is on whenever a session directory exists, and the warning depth is the constant `warnDepth = 1024` in the `bus` package (A55).

### 4.11 Error handling

- `Publish` errors: unknown Kind, broadcast up the tree, bus closed, payload not encodable. Callers in `wireTools` and tools **log and continue**; a failing bus must not crash a job.
- Journal write failure: log once to stderr, keep delivering in memory. Never block `Publish`.
- A subscriber that is closed stops receiving; its queue is discarded.
- `Close` is idempotent. After `Close`, `Publish` returns `ErrClosed`; `Drain` still returns what was queued.

### 4.12 Security notes

- Journal lines are redacted like session lines (4.7). The journal file is created with mode `0600`.
- Origin is set by the **bus caller in host code**, never taken from model output. Only the TUI input path sets `OriginHuman`. A model-written `message` tool call is `OriginAgent`. This is what stops a child from impersonating the user.
- Broadcast is down-only (A59), enforced in `Publish`.
- btw forks keep `BtwReadOnlyGate`; there is no path that gives a fork write or spawn tools.

### 4.13 Testability

- No new package globals. `bus.New(...)` is created in `main()` and injected; the existing `JobNotices`/`jobEventBus` globals are removed by this milestone. `withTestWiring` (`wiring_test.go:62`) must be updated to build a fresh `bus.Bus` instead of an `eventbus.Bus`.
- The bus uses `time.Now` directly; add a clock option only if a test needs one.

## 5. Implementation plan

Order of work (each step is one PR, mergeable alone; steps 3-4 depend on 1-2):
1 core bus -> 2 durable delivery and journal -> 3 notices and mailbox through the bus -> 4 remove eventbus and SetOnEvent slot -> 5 btw fork answers.

General rules: every new `*.go` file gets tests in the same PR. Run `bin/lint.sh` and `go test -race ./... -count=1` before the review. Commit messages in English.

### 5.1 feat(bus): typed JSON messages, direct and subtree broadcast (A59, A34a)

**Files to create:** `bus/message.go`, `bus/bus.go`, `bus/queue.go`, `bus/route.go`, `bus/bus_test.go`, `bus/route_test.go`, `bus/queue_test.go`.
**Files to change:** none outside `bus/` (the old `eventbus/` stays until 5.4). `AGENTS.md` layout table: add `bus/` row.

**Tasks**
1. Write `message.go` with the types from 4.2, `Register`, `Publish[T]`, `Decode[T]`. Use a package-level registry map guarded by a mutex **only for Kind registration** (a static table; it is not instance state). Duplicate registration with a different class panics at init.
2. Write `queue.go`: `type queue struct { mu; durable []Message; order []string; latest map[string]Message; ready chan struct{} }`. Port the replace-if-newer rule from `eventbus/coalesce.go` (`put` and `Drain`).
3. Write `route.go`: `match(sub Filter, m Message, tree Tree) bool`. For `subtree` messages, a subscriber at `{agent, X}` matches when `X` is a strict descendant of `m.To.ID` (walk `ParentOf` up to the root, with a depth limit of 64 to survive a cycle). `m.To.ID == ""` matches every `agent` subscriber except the sender.
4. Write `bus.go`: `Publish` validates Kind and the down-only rule, takes the lock, assigns `Seq`, encodes the payload, builds the message, appends to every matching queue, then signals. 
5. Doc comments on every exported name (the repo's lint requires sensible comments; follow the style in `eventbus/`).

**Tests (names and assertions)**
- `TestPublish_UnregisteredKind_ReturnsError`
- `TestPublish_AssignsIncreasingSeq_UnderConcurrency` (100 goroutines, all Seq unique and gapless).
- `TestDurable_NeverDropped` (publish 5000 Durable messages with no consumer; `Drain` returns 5000 in order).
- `TestLatest_KeepsNewestPerKey` (3 `job.status` for the same key, 1 for another; `Drain` returns 2, the newest of each).
- `TestLatest_OlderSeqDoesNotReplaceNewer`.
- `TestDrain_DurableBeforeLatest`.
- `TestReady_SignalCoalesces` (many publishes, one pending signal; after `Drain` no stale signal).
- `TestPublish_NeverBlocks_SlowSubscriber` (subscriber never drains; 10000 publishes finish under 1 s).
- `TestRoute_DirectAddress` (message to `agent:a` not seen by `agent:b`).
- `TestRoute_SubtreeReachesDescendantsOnly` (tree: orch -> a -> b -> c, sibling d; broadcast from a reaches b and c, not a, d, orchestrator).
- `TestRoute_SubtreeUpIsRejected` (agent b broadcasting to subtree a returns `ErrBroadcastNotDown`).
- `TestRoute_DeadRecipientGoesToOrchestrator` (message to a non-live agent is delivered to the orchestrator inbox with `Origin=system`).
- `TestRoute_CycleInTreeDoesNotHang`.
- `TestJSONRoundTrip` (message encoded and decoded equals the original; payload decodes into the typed struct).

**Acceptance criteria**
- [ ] `go build ./...`, `go vet ./...`, `bin/lint.sh` pass.
- [ ] `go test -race ./bus/... -count=1` passes.
- [ ] `Publish` never blocks (test above).
- [ ] Broadcast up the tree is impossible (test above).
- [ ] `bus` does not import `jobs`, `tools`, `agent` or `display` (check with `go list -deps ./bus`).

### 5.2 feat(bus): durable delivery for results, questions and missed pings; nothing is dropped (A55)

**Files to create:** `bus/journal.go`, `bus/journal_test.go`, `bus/kinds.go` (the Kind table from 4.3 with payload structs).
**Files to change:** `bus/bus.go` (options `WithJournal`, `WithRedactor`).

**Tasks**
1. In `kinds.go` define payload structs and register Kinds. Sketches:
   ```go
   type Completion struct { Text string `json:"text"`; Agent string `json:"agent,omitempty"` }
   type AskRequest struct { Agent string `json:"agent"`; Question string `json:"question"`; QuestionSeq int `json:"question_seq"`; Text string `json:"text"` }
   type AskReply  struct { Agent string `json:"agent"`; Text string `json:"text"`; FromUser bool `json:"from_user"` }
   type AgentMessage struct { Text string `json:"text"` }
   type PingMissed struct { Agent string `json:"agent"`; QuietFor time.Duration `json:"quiet_for"` }
   type BtwAnswer struct { Question string `json:"question"`; Text string `json:"text"`; JobID string `json:"job_id"` }
   // job.status payload: bus-local JobStatus (fields listed in 4.3); bus must not import jobs.
   type JobStatus struct { ID, ParentID, Kind, Name, Status, Progress string; Started, Ended time.Time; Question bool }
   ```
2. Journal writer: open append-only with `0600`; encode with `json.Marshal`; write synchronously under a journal mutex after releasing the bus lock.
3. Redaction hook: `WithRedactor(func([]byte) []byte)`; the host passes the redact function from the v0.5.0 logs issue.
4. Seq recovery: on open, scan to the last complete line.
5. Depth warning: when a Durable queue crosses `warnDepth` upward, publish one `notice.completion` to the agent's parent (orchestrator if none): "agent X inbox has N unread messages", once per crossing.
6. `ping.missed`: register the payload; the producer wiring is in 5.3.

**Tests**
- `TestJournal_WritesOnlyDurable` (Latest messages are not in the file).
- `TestJournal_SeqRecoveredAfterReopen`.
- `TestJournal_TornLastLineIgnored` (truncate the file in the middle of the last line; reopen, Seq equals the last complete line).
- `TestJournal_RedactsSecrets` (redactor replaces a token; file has no token).
- `TestJournal_FileMode0600`.
- `TestJournal_WriteFailure_DoesNotBlockOrDropInMemory` (journal path made read-only after open; Publish still returns, Drain still gets the message).
- `TestWarnDepth_FiresOncePerCrossing`.
- `TestKinds_ClassTable` (each Kind in 4.3 has the documented class).

**Acceptance criteria**
- [ ] Results, questions and `ping.missed` are Durable (test).
- [ ] 50,000 messages with no consumer: none lost, memory growth is linear (no panic).
- [ ] Journal file replays to the same messages (decode every line).
- [ ] No secret appears in the file in the redaction test.

### 5.3 refactor(jobs): notices and mailbox go through the bus

This is the largest step. Do it producer by producer, inside one PR but in separate commits, each with a delivery-count test.

**Files to change:**
- `main.go`: create the bus in `main()`; pass to `wireTools`; replace `JobNotices` uses.
- `main.go` `wireTools` hook: ask branch -> `Publish(ask.request)`; residual sweep branch deleted.
- `jobs/registry.go`: implement `bus.Tree` (`ParentOf`, `IsLive`); remove `Post`, `DrainMessages`, `Job.mailbox`; keep `IsLive`, `Resolve`.
- `jobs/job.go`: remove `ResidualMailbox` and its copy in `Snapshot` (`job.go:276`, `:353`).
- `jobs/notify.go` and `jobs/notify_test.go`: delete (after consumers move). `PendingLines` is defined at `jobs/registry.go:1259` (not in `notify.go`), is used by `commands.go:338` as `agent.Config.PendingJobs`, and is tested in `jobs/notify_test.go:268` and `:316`. It stays; move those two tests to a `jobs/registry_test.go` file before deleting `notify_test.go`.
- The v0.5.0 ping/watchdog code: publish `ping.missed` through the bus to the parent (orchestrator if none).
- `tools/message.go`: `JobMailbox` interface becomes `Messenger { Resolve; Send; IsLive }` backed by the bus; `JobMailboxNextMessages(jobID)` becomes `AgentInboxNextMessages(sub *bus.Sub)`.
- `tools/bgbash.go`: `notifyToParent` becomes a bus publish of `notice.completion` to `ParentOf(parentID)` (the routing and "forwarded" tags now live in the bus). Delete `markQuestionsShown`.
- `tools/subagent.go`: remove `markQuestionsShown` calls; add the consumer-side question de-dup (4.8).
- `btw.go`: `jobMailboxAdapter` removed; the notice at `btw.go:569` becomes a publish; resume (`btw.go:~245`) and fork (`fork.go:67`) create their inbox subscription for the (new) job id.
- `msgcmd.go`: `postMsgCommand` publishes `agent.message`.
- `tui_mode.go`, `interactive.go`, `commands.go:536`: replace `JobNotices.Drain/Signal/Clear` with the orchestrator subscription's `Drain/Ready`.
- `display/tui_jobs_api.go`: `SetJobEventBus` takes a `*bus.Sub` (see 5.4).
- `wiring_*_test.go`, `wiring_test.go`: update helpers.

**Tasks**
1. Add `bus` creation and the orchestrator subscription (`Filter{To: [{orchestrator}]}`) in `main()`; store them in a small `app` struct passed to `wireTools` instead of globals. If a full struct is too large a change for this PR, keep **one** transitional package variable `appBus *bus.Bus` and delete it in the same milestone (acceptance below).
2. Agent inbox: when a job starts, subscribe `{agent, jobID}`; unsubscribe when the job is terminal. Wire `cfg.NextMessages` to drain that sub and format each message (`Origin` rules in 4.2).
3. Format function in one place, `formatInbox(m bus.Message) string`, in package main. It prefixes non-human origins and applies the shown-question de-dup.
4. Move producers one at a time: (a) bg bash completion, (b) btw result, (c) ask notice, (d) `message` tool and `/msg`, (e) residual sweep removed (replaced by 4.4 rewrite), (f) `Notifier` queue removed.
5. Dead recipient: remove the "forwarded here instead" copies; the bus rewrite (4.4) sets the system origin and the formatter adds the sentence once.
6. **Stable agent id across resume/fork:** not required by the plan for v0.7.0. Resume and fork keep creating a new job id, and the new job gets its own inbox sub (as today with `JobMailboxNextMessages(newJobID)`). Messages sent to the old id after a resume go to the orchestrator (dead recipient rule). Do not add an `agentID` concept in this milestone (open question 3).

**Tests**
- `TestWiring_BgBashDone_DeliveredOnce_ToOrchestrator`
- `TestWiring_BgBashDone_FromFork_DeliveredOnce_ToParentInbox_NotMain`
- `TestWiring_AskRequest_DeliveredOnce_ToParent` (replaces the `MarkQuestionShown` tests; count exactly 1).
- `TestWiring_AskRequest_HandoffAndNotice_ShownOnce` (blocking subagent handoff message plus the notice carry the same `(agent, QuestionSeq)`; the model-facing text shows the question once, in either arrival order).
- `TestWiring_MessageTool_ToLiveChild_Delivered`
- `TestWiring_MessageTool_ToFinishedChild_GoesToOrchestratorTagged`
- `TestWiring_ChildFinishesWithUndeliveredMessage_NothingLost` (replaces the C3 residual-mailbox tests, `wiring_c3_residual_mailbox_test.go`).
- `TestWiring_ResumeCreatesNewInbox_OldIdFallsBackToOrchestrator`
- `TestWiring_ManyNotices_NoneDropped` (200 notices, orchestrator drains 200; the old 64-cap behaviour is gone).
- `TestFormatInbox_NonHumanOriginIsTagged`
- Existing tests to port, not delete: `wiring_b1_resume_mailbox_test.go`, `wiring_b7_dedup_test.go`, `wiring_c3_residual_mailbox_test.go`, `wiring_ask_notice_dedup_test.go`, `wiring_bgbash_test.go`, `wiring_message_test.go`, `jobs/mailbox_test.go`, `jobs/notify_test.go`. For each, either rewrite the assertion against the bus or delete it with a one-line reason in the commit message if the behaviour no longer exists.

**Acceptance criteria**
- [ ] `grep -rn "JobNotices\|NewNotifier\|NotifyQuestion\|MarkQuestionShown\|ResidualMailbox\|DrainMessages" --include='*.go' .` returns nothing.
- [ ] `Registry.Post` is gone. `message` tool, `/msg`, bg bash, btw, ask notices all use the bus.
- [ ] Every producer above has a "delivered exactly once" test.
- [ ] Manual runbook step 1 and 2 (section 6.3) pass.

### 5.4 refactor: remove eventbus/ and the SetOnEvent slot

**Files to change/delete:**
- Delete `eventbus/` (`bus.go`, `coalesce.go`, both tests).
- `main.go`: delete `jobEventBus`, `jobEventBusSize`, the `eventbus` import.
- `jobs/registry.go`: remove `onEvent` field and `SetOnEvent`; replace with an explicit publisher given at construction: `NewRegistry(pub EventPublisher)` with `type EventPublisher interface{ JobEvent(Job) }`. The registry calls it at the same six places it calls `onEvent` today (outside the lock, as today). A nil publisher is a no-op.
- `main.go` `wireTools`: the closure body is gone; the publisher is a small adapter in package main that converts `jobs.Job` to `bus.JobStatus`, publishes `job.status`, and handles the ask branch from 5.3.
- `display/tui_jobs_api.go`: `SetJobEventBus(bus *eventbus.Bus)` -> `SetJobEvents(sub *bus.Sub)`; `subscribeJobUpdates`, `jobEventKey`, `jobEventReplaces` move into `bus` (key function) or become trivial. `forwardJobUpdates` takes `*bus.Sub` and decodes `job.status`.
- `commands.go:631`: pass the subscription.
- `AGENTS.md`: remove `eventbus/` from the layout table; `README.md` if it mentions it.
- `CHANGELOG.md`: list the removals (A32): `eventbus/`, `Registry.Post/DrainMessages`, `jobs.Notifier`, `SetOnEvent`.

**Tasks**
1. Confirm nothing else imports `eventbus` (`grep -rn '"github.com/decodo/tyci/eventbus"'`). Currently only `main.go`, `display/tui_jobs_api.go` and tests do.
2. Port the late-snapshot test `TestForwardJobUpdates_LateSnapshotDoesNotOverwriteTerminalState` (in `display/`) to the bus subscription (older `Seq` never overwrites a terminal state).
3. Replace the registry hook; run the whole suite with `-race`.
4. Delete the old package last, in its own commit.

**Tests**
- `TestRegistry_PublishesStartAndTerminalEvents_InOrder` (jobs package, with a fake publisher).
- `TestRegistry_NilPublisher_NoPanic`.
- `TestForwardJobUpdates_LateSnapshotDoesNotOverwriteTerminalState` (ported).
- `TestTUI_JobsPanel_ShowsRunningThenDone` (uses a real `bus.Bus`).
- `TestRegistry_PublisherMayCallBackIntoRegistry` (no deadlock; this was the documented property of `SetOnEvent`).

**Acceptance criteria**
- [ ] `eventbus/` does not exist; `go build ./...` passes.
- [ ] `grep -rn "SetOnEvent\|jobEventBus\|eventbus" --include='*.go' .` returns nothing.
- [ ] Jobs panel behaves as before (manual runbook step 3).
- [ ] CHANGELOG lists the removals; AGENTS.md layout updated.
- [ ] No transitional package variable for the bus remains (5.3 task 1).

### 5.5 feat(conductor): btw-style fork answers while the orchestrator is busy (A16, A17)

**Files to change:** `tui_mode.go` (the line-submit path), `btw.go` (`startBtw` publishes `btw.answer`; sink reuse), `btw_test.go` (new tests), `README.md` (document the behaviour). No new files.
**Optional:** `conductor/conductor.go`: expose `Busy() bool` if `ErrTurnInFlight` is not enough for the TUI (check how `tui_mode.go` decides to queue vs submit first; reuse that decision, do not add a second source of truth).

**Tasks**
1. In the TUI submit path, when the line is queued because a turn is in flight and does not start with `/`, call `startBtw` for it.
2. Line length: checked in the code, `/btw` has no line length limit (only `maxBtwEvaluations = 32` active evaluations, `btw.go:326`, enforced at `btw.go:512`). Do not add one.
3. Call `startBtw(ctx, cond, line, sink)` with the same `BtwSink` the `/btw` command uses so the TUI renders it the same way.
4. In `startBtw`, after a successful evaluation, publish `btw.answer` to `{tui}` and to `{orchestrator}` (instead of the direct `notices.Notify` / `reg.Post` branch, which 5.3 already changed to a bus publish). The orchestrator copy is `Origin=OriginAgent` and its formatted body starts with `[btw suggestion]`.
5. System-prompt addition for the fork (one sentence): "You are answering while the main assistant is busy. Answer briefly. You cannot start or stop work; suggest actions only." Put it next to the existing btw prompt (`forkMessagesForBtw`, `btw.go:301`).
6. Never auto-promote. `promote_btw` stays an orchestrator decision.

**Tests**
- `TestBusyBtw_BusyTurn_StartsFork`
- `TestBusyBtw_ForkToolGate_DeniesBashSubagentKillJob` (assert the gate used is `BtwReadOnlyGate`: `bash`, `write`, `subagent`, `kill_job` denied).
- `TestBusyBtw_AnswerPublishedToTuiAndOrchestrator_Once`
- `TestBusyBtw_OrchestratorCopyIsTaggedAgentOrigin`
- `TestBusyBtw_SlashCommandLineIgnored`
- `TestBusyBtw_NotBusy_NoFork` (idle turn: the line is a normal prompt).

**Acceptance criteria**
- [ ] A line typed during a busy turn yields a read-only answer block in the chat and a `[btw suggestion]` line to the orchestrator.
- [ ] The fork cannot call any mutating tool (test).
- [ ] No run is started or cancelled by the fork (test and manual step 5).

## 6. Testing strategy

### 6.1 Unit tests
Per issue above. Run:
```bash
cd /Users/piotr.halas/work/crazy-goat/.worktrees/tyci-agent/issue-<N>
go test ./bus/... -race -count=1
go test ./jobs/... ./tools/... ./display/... -race -count=1
go test ./... -count=1
go test -race ./... -count=1
go test -tags "noanthropic,nogemini" ./... -count=1
bin/lint.sh
```

### 6.2 Integration (package main wiring tests)
`wiring_test.go` style tests with a real `bus.Bus`, a real `jobs.Registry` and fake model clients. Each producer has a delivery-count assertion (see 5.3). Add one stress test: 20 concurrent children each emit 50 notices and 1 ask; the orchestrator drains exactly 1000 notices and 20 asks.

### 6.3 Manual runbook
Build once: `make build` (creates `./tyci`). Use a scratch repo; a provider key must be set as usual.

1. **Background completion notice.** Start `./tyci`, ask: "run `sleep 5; echo done` in the background and tell me when it finishes". Expect the notice line in the chat after about 5 s and the model reacting to it once. Count: exactly one notice.
2. **Child question.** Ask: "start a subagent that must ask me which colour to use, using ask_parent". Expect one `BLOCKED waiting for an answer` notice, not two. Answer; the child continues.
3. **Jobs panel.** Start two background subagents; the jobs panel shows running, then done, with no stale rows. Compare with the same steps on the v0.6.0 binary.
4. **Message to a finished agent.** Start a short subagent, wait for it to finish, then `/msg #<n> hello`. Expect a tagged notice in the main chat (not an error, not silence).
5. **Busy fork.** Ask for a long task (for example "read all files in docs/ and summarise each"). While it runs, type "what files are in docs/?". Expect a short answer block within seconds, and the main task continuing untouched. Check `/jobs` shows no extra write job.
6. **Journal.** After steps 1-4, run `tail -n 5 <session dir>/bus.jsonl` and `jq -c '{seq,kind,to}' <session dir>/bus.jsonl`, with `<session dir>` the full session directory path. Expect one line per Durable message, increasing `seq`, and no API key text (`grep -ci 'sk-' <session dir>/bus.jsonl` prints 0).
7. **Crash safety.** Run `kill -9 <tyci pid>` during step 1, restart, send a message; `seq` in the journal continues from the last value.

## 7. Testing strategy notes (what not to test)
Do not add tests that depend on wall-clock sleeps longer than 200 ms. Use channels and `Ready()`. The past flaky macOS tests (#136, #140) came from sleeps.

## 8. Risks and open questions

**Risks**
- The biggest step is 5.3: many files and many existing tests change. Mitigation: one producer per commit, each with a delivery-count test, full suite green per commit.
- Behaviour change: the 64-notice cap and the 5-message residual cap disappear. Large floods now accumulate. Mitigation: the warn-depth notice (5.2).
- Resume and fork still create new ids (no stable agent id). Messages to the old id go to the orchestrator. This is an accepted limitation in v0.7.0.
- `SetProgress` events: they reach the TUI today through `onEvent`. The new publisher must keep publishing them (Latest `job.status`), or the progress text in the jobs panel will stop updating. Covered by `TestTUI_JobsPanel_*`; also add a progress case.

**Open questions (for Piotr)**
1. JSON in memory (`json.RawMessage` payloads) or typed Go values with JSON only in the journal? This SDR chooses JSON at `Publish` for A34a and aliasing safety. A typed-value design is simpler to write but needs a second encode step later.
2. Pings and the watchdog exist from v0.5.0 (only the TUI colours are v0.9.0). The bus proposal puts `agent.ping` in v0.5.0 and the roadmap puts the bus in v0.7.0. This SDR keeps the v0.5.0 code and only routes its `ping.missed` event through the bus. Does the v0.5.0 code expose one hook point for that, or does it need a small refactor?
3. Is a stable agent id across resume and fork needed already in v0.7.0? The bus proposal says yes (step 7); the roadmap does not list it. This SDR defers it.
4. Agent-to-agent direct messages: only to parent or orchestrator (as in the proposal). Is that too strict for siblings that share a task?
5. Is a warning at 1024 queued Durable messages the right behaviour (A55 says warn, never drop), or should the producer get an error at some hard limit?

## 9. Glossary

- **Agent:** an LLM loop (`agent.Run`) with tools. The orchestrator, workers and btw forks are agents.
- **Orchestrator:** the main conversation the user talks to.
- **Job:** a background run in `jobs.Registry` (subagent, bash, btw fork). Each has an id like `job-<unixnano>-<n>`.
- **Bus:** the in-process message router introduced here (`bus` package).
- **Message / envelope:** one `bus.Message`, a typed JSON record with `Seq`, `Kind`, `From`, `To`, `Origin`, `Payload`.
- **Kind:** the message type name, for example `job.status`.
- **Class (Durable / Latest):** Durable messages are never dropped and are journaled. Latest messages are coalesced by key; only the newest survives.
- **Seq:** bus-wide increasing message number. It is also the message id.
- **Origin:** who caused the message: human, system or agent. Only human messages are plain user turns.
- **Inbox:** a subscriber queue for one address.
- **Subtree broadcast:** a message to an agent's own subagents and their subagents, never upward (A59).
- **Journal:** the append-only `<session dir>/bus.jsonl` file of Durable messages.
- **Coalescing:** replacing an older message with the same key by a newer one.
- **Mailbox (old):** per-job string queue in `jobs.Registry`; removed in this milestone.
- **Notifier (old):** the global FIFO of notice strings (`jobs.Notifier`); removed in this milestone.
- **btw:** "by the way", a read-only side conversation started by `/btw` (`startBtw`). Promotion into a real subagent uses `promote_btw`.
- **Handoff message:** the result a blocking `subagent` call returns when its child is moved to the background or blocked on a question.
- **A-numbers (A16, A55, ...):** decision ids in `tyci-orchestrator-plan.md`.
