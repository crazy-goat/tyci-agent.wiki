# SDR v0.8.0: Async tools and roles in full

Status: **Draft**. Date: 2026-10-05.

Links: [[Home]] | previous: [[SDR-v0.7.0-Message-Bus]] | next: [[SDR-v0.9.0-TUI-Layout]]

Sources: `tyci-plan-v4.md` (milestone v0.8.0, section 5 answers), `tyci-orchestrator-plan.md` (A24, A41, A57-A64), `tyci-async-tools.md` (design, with its correction box), `tyci-message-bus.md`. Where the old async design and the answers A57-A64 disagree, the answers win.

---

## 1. Context and goal

Today a tool call blocks the agent loop. Only `bash` (after a timer) and `subagent` (after 60 s) can move to the background, and each has its own handoff code. A human typing in the TUI can push a running `bash` to the background through `SetUserPending`. Nothing else reacts when a message arrives. Also, a role (worker, review, ...) has only `model` and `prompt` (v0.3.0). Permissions, fallbacks, limits and network are not part of a role. A stuck worker cannot be replaced.

v0.7.0 gave us one typed bus. v0.8.0 uses it to make **every tool call interruptible**:

- A tool call blocks inline. It moves to the background (the model gets a placeholder `started, id=c7`) when **either** a bus message for the agent arrives (at once) **or** the per-tool timeout expires.
- The late result arrives as a bus message.
- `ask_parent` is async.
- Large background results are cut to the last ~16 KB.
- Roles get fallbacks, permission mode, network on/off and limits.
- The orchestrator can replace a stuck worker with a new agent of another role plus a summary.

What the user sees after v0.8.0: a long `bash` or `web` call no longer freezes a worker. A message to the worker (from the user or the orchestrator) is handled at once, and the worker can later read the result. A role in `config.json` can say "read-only, no network, max 40 rounds". A stuck worker shows up as replaced by `worker-critical` in the chat.

**Exit criterion (plan):** the async eval is green on Anthropic and on one OpenAI-compatible provider (A63).

## 2. Scope and out of scope

In scope (the six issues of the milestone; the eval is an exit test, not an issue):

1. Background handoff for every tool on a bus message (A57).
2. Timeouts before background: 2-3 s fast tools, 60 s slow tools (A58, A64).
3. Keep the last ~16 KB of large background results (A62).
4. Async `ask_parent` (A61).
5. Role fallbacks, permission mode, network and limits (A24).
6. Replace a stuck worker with another role plus a summary (A41).

The eval (A63) is the exit test. It is part of issue 1 (see 6.1) and of the testing strategy.

Out of scope (do not build):

- Plain blocking tool calls are **removed** in this milestone (plan section 4), so the old handoff code goes away (see 6.1, step "delete").
- No per-path read-after-write tracking, no temp-file-plus-rename for `write` (rejected in the async review notes).
- No fixed 1.5 s budget for all tools (replaced by A57/A58/A64).
- Idle detection, automatic pings, `report_progress`: v0.5.0. Effort per role: v0.5.0 (A49). TUI tree: v0.9.0 (later).
- Upward or sibling broadcast: never (A59). Up = direct message.
- Changing models mid-run: never (A41). Replace the agent instead.
- Sandboxed Lua tools: v0.11.0 (later).
- Follow-ups, not in this milestone: the `tool.cancel` kind and tool, the `request_timeout_extension` rework, `docs/async-eval.md`, a `replacements` array in `state.json`. The fast and slow values stay configurable.

## 3. Background: the code that matters

The line numbers are from `main` at commit `400c5cc`. They WILL move; search by name.

**Tool dispatcher** (`agent/tools_exec.go`, 217 lines)
- `executeTools` (line 62) groups the tool calls of one model response by tool name, runs each group (serial when `tools.MaxParallelFor(name) == 1`, else parallel), and blocks on `wg.Wait()` (about line 131). The whole batch returns at once. This barrier is what we change.
- `timeToolCall` (136) times one call. `runToolCall` (145) decodes the JSON arguments, picks the deadline in a `switch` (lines about 158-190: `read`/`write` 30 s, `bash`/`subagent`/`wait` 0, `lock`/`unlock`/`ask_parent`/`request_timeout_extension` 0, default 60 s), wraps the ctx, and calls `runner.Run`.
- `enforcePlanGuard` (31) is the plan guard. It must keep running before the call starts, in batch order.

**Agent loop** (`agent/agent.go`, 747 lines)
- `Config.NextMessages func() []string` (line 72) is the drain of pending input between iterations. `Config.PendingJobs` (102) keeps the loop alive while jobs run.
- `canDrain` (line 406): no drain on the last allowed iteration. Keep this rule.
- `Config.MaxIterations` (32): max tool-call iterations, 0 or -1 unlimited.

**Handoff code to delete in this milestone**
- `tools/bgbash.go:249` `SetUserPending`, `UserPending` (line about 257), set from `tui_mode.go:153`.
- `tools/bash.go:86-150`: `timeout`, `background_after` and the background timer (`bgAfterSec`, `BashBackgroundAfterSec`).
- `tools/subagent.go:56` `subagentBackgroundAfterSec` (60 s), `runWithHandoff` (1122), `watchForWaiting` (1075), `SetJobObserver` (about 244).
- `tools/ask.go:68` `AskUnroutableCtxKey`, set in `runWithHandoff` (subagent.go:1124) and read in `main.go:668`.
- `tools/bgbash.go:349` `KillAllBackgroundBash` **stays** (shutdown, plus a grace period).

**Tools**
- `tools/tool.go:1211` `MaxParallelFor`. MCP tools return 0.
- `tools/wait.go` (459 lines): `WaitTool.Run` (142) waits on a job id or sleeps. It uses `jobs.Registry` waiters today.
- `tools/ask.go` (213 lines): `AskTool` = `ask_parent` (79) blocks until the parent answers; `AnswerTool` = `answer_job` (171).
- `tools/lock.go`: locks are bound to the ctx they are acquired with. Therefore `lock` must get the agent ctx, not the per-call ctx.

**Config and roles**
- `agent/config.go`: `TyciConfig` (line 23) has `default_model`, `favorite_models`, `max_tokens`, ... There is **no `models`/`roles` section in the code yet**. v0.3.0 adds `models`, `default_model`, `roles{model,prompt}`; v0.5.0 adds `effort`. This SDR assumes v0.3.0 and v0.5.0 are merged (Not verified: exact Go type names, see section 8).
- `internal/agentdefs/agentdefs.go`: markdown agent definitions with `Fallback []string`, `MaxIterations`, `Tools`. The plan (notes 2, 5) says roles live in `config.json`, not in md files. v0.6.0 removes presets.

**Bus (from v0.7.0)**: `bus.Publish`, `Subscribe`, `sub.Ready()`, `sub.Drain()`, `Message{Kind, From, To, ReplyTo, Origin, Payload}`, Durable and Latest classes, `Origin=Human|System|Agent`. Non-human messages reach the model as `<tyci-notice ...>` blocks. v0.8.0 adds kinds, it does not change the bus. If an API name differs in the merged v0.7.0, follow the code and fix this page.

## 4. Design

### 4.1 Rule of the milestone (A57, A58, A64)

```
tool_use -> Fire(call) -> call_id (local counter c1, c2, ...) -> goroutine runs tool.Run(ctx, args)
   inline wait = select {
        result ready                 -> tool_result = real content
        agent inbox has a message    -> BACKGROUND (immediately)
        per-tool timeout expired     -> BACKGROUND
        agent ctx done               -> cancelled
   }
BACKGROUND: tool_result = "started, id=cN; result arrives as a message or via wait(ids=[\"cN\"])"
            goroutine keeps running; on finish: bus.Publish(tool.result{call_id, content, failed, duration, truncated})
```

Simple rules for a junior:

- The tool is **not** restarted when it goes to the background. The same goroutine keeps running; only the waiting side stops waiting.
- Tools stay synchronous `Run(ctx, input) ToolResult`. Only the dispatcher in `agent/` knows about async.
- `call_id` is a per-agent counter, not a bus Seq. An inline call never touches the bus.
- Every `tool_use` gets exactly one `tool_result` (real or placeholder) in the next user message. A late result is **never** a second `tool_result` (providers reject it). It is a tagged user-role text block at the tail of the history.

### 4.2 Timeouts (A58, A64)

Two classes, keyed by tool name. Defaults:

| Class | Tools | Timeout before background |
|---|---|---|
| fast | `read`, `find`, `skills`, `agents`, `todo`, `write`, `edit`, `lock`, `unlock`, `report_progress` | 2.5 s |
| slow | `bash`, `web`, MCP tools (any name the MCP runner knows), `lua`, `lua_tool`, `lua_eval` | 60 s |
| never inline | `subagent` (becomes async-only in this milestone, 6.1 step 7), `wait`, `ask_parent` | 0 = placeholder at once, except `wait` (see 4.5) |

The "fast" default is 2.5 s because the plan says 2-3 s; pick 2.5 s, make it configurable. Unknown tool names are "slow" (safe: more inline waiting).

This timeout is **not** a kill deadline. It only decides when the caller stops waiting. Kill deadlines stay as they are in `runToolCall` (`read`/`write` 30 s, default 60 s, `bash` own deadline of 120 s via `BashDefaultTimeoutSec` and the `timeout` argument). One open point is that a backgrounded call must keep its own kill deadline, see section 8, Q2.

Config (all optional):

```json
{
  "tools": {
    "background_after_fast_sec": 2.5,
    "background_after_slow_sec": 60,
    "background_after_sec": { "bash": 10, "web": 30 },
    "result_tail_bytes": 16384
  }
}
```

Precedence: `background_after_sec[<tool>]` > class value > built-in default. A value of `0` means "go to the background at once". A negative value is a config error.

### 4.3 Bus kinds added in v0.8.0

| Kind | Class | From -> To | Payload |
|---|---|---|---|
| `tool.result` | Durable | System -> `agent:<id>` | `{call_id, content, failed, duration_ms, truncated, full_path}` |
| `ask.request` | Durable | `agent:<child>` -> parent (or orchestrator) | `{call_id, question}` |
| `ask.reply` | Durable | parent -> `agent:<child>` | `{call_id, answer}`, `ReplyTo` = request Seq |
| `job.status` | Latest, key `job:<call_id>` | System -> parent | `{call_id, tool, state, tail}` (reused for running calls) |

Register them with the v0.7.0 `Register` function, once, in `agent/` (or `bus/kinds.go`, follow where v0.7.0 put the others).

**What wakes an inline wait (the "bus message arrived" trigger):** the dispatcher calls `sub.Ready()` of the agent's own subscription. Rule: the result of the awaited call is handled by `<-c.done`; every other `tool.result` wakes. `job.status` (Latest) does not trigger (it is a progress tick). `user.message`, `agent.message`, `ask.reply`, `ask.request`, `tool.result` of any other call, `agent.ping`-missed notices from the orchestrator do trigger. Keep this list in one function `wakesInline(msg) bool` and unit-test it.

### 4.4 State diagram of one tool call

```mermaid
stateDiagram-v2
    [*] --> queued: Fire
    queued --> running: slot free (FIFO per worktree for mutations)
    running --> done: Run returns inside the wait
    running --> background: bus message OR timeout
    background --> done: Run returns, publish tool.result
    background --> failed: Run returns error
    background --> cancelled: agent ctx done
    running --> failed: error
    running --> cancelled: agent ctx done
    done --> [*]
    failed --> [*]
    cancelled --> [*]
```

Notes:
- Decided (A60), not optional: guard order is plan guard, then per-worktree FIFO, then parallel. `queued` exists because of A60: mutations (`write`, `edit`, `bash`, Lua with `ctx.run`/`ctx.write`) in one worktree run in a FIFO in `call_id` order; reads run in parallel; `bash` may pass `parallel=true` to skip the FIFO. Time in `queued` counts towards the inline wait (the model should not wait on a queue forever).
- If the FIFO and the dispatcher grouping (`MaxParallelFor`) disagree, the FIFO wins and the group serial rule stays for `wait` (MaxParallel = 1).

### 4.5 Sequence diagram

```mermaid
sequenceDiagram
    participant M as Model
    participant L as Agent loop
    participant D as Dispatcher (agent/)
    participant T as Tool goroutine
    participant B as Bus
    M->>L: tool_use bash c7
    L->>D: Fire(c7)
    D->>T: go Run(ctx, args)
    D->>D: wait: result | inbox message | timeout
    alt finished inside the wait
        T-->>D: result
        D-->>L: tool_result = real content
    else timeout or message
        D-->>L: tool_result = "started, id=c7 ..."
        L->>M: next model call (handles the message)
        T-->>D: result (later)
        D->>B: Publish tool.result{c7} To=agent
        B-->>L: Ready()
        L->>M: user-role text <tyci-notice kind=tool.result call_id=c7>...
    end
```

**The `wait` tool** (`tools/wait.go`) moves to the agent inbox: `wait(ids?, mode=any|all, seconds=60, kinds?)` returns when a listed `call_id` has its result, a message of a listed kind arrives (any, if no `kinds`), a `user.message` arrives (always), or the time is up. `job_id` stays as an alias of `ids`. Clamp 1..1800 s stays. It has timeout 0, selects on `ctx.Done()`, `MaxParallel` = 1. Messages are deduplicated by Seq so the loop's own `Drain` does not deliver them twice. Wait never uses the inline-timeout; it is the one tool that is *supposed* to block. A bus message ends it by its own rules, not by moving it to the background.

### 4.6 Large results (A62)

When a background call finishes, the dispatcher checks `len(content)`. If it is bigger than `tools.result_tail_bytes` (default 16384), then:

1. Write the full text to `<run dir>/tool-results/<call_id>.txt` (path from the run dir of v0.3.0; for a plain chat session use `~/.tyci/tool-results/<session>/<call_id>.txt`). Mode 0600.
2. Publish `tool.result` with the **last** 16 KB (cut at a UTF-8 boundary, with the prefix line `[truncated: showing the last 16384 of N bytes; full output: <path>]`), `truncated=true`, `full_path=<path>`.

Inline results are not cut by this rule (they keep today's per-tool limits).

### 4.7 Async `ask_parent` (A61)

Today `ask_parent` blocks until the parent calls `answer_job` (`tools/ask.go:79`, `jobs.Registry.Ask`). New behavior:

- `ask_parent(question)` publishes `ask.request` To = `ParentAddr(agent)` (fallback: orchestrator) and returns **at once**. The one id is `q<Seq>` (Seq of the request); `wait` and `answer_job` use the same id: `question sent, id=q<Seq>; the answer arrives as a message. Call wait(kinds=["ask.reply"]) only if the answer blocks your work.`
- The parent answers with `answer_job` (name stays; it now publishes `ask.reply` with `ReplyTo=<request Seq>`).
- The reply is a normal bus message: it wakes inline waits and reaches the model as `<tyci-notice kind=ask.reply ...>`.
- The prompt rule (A61) is added to the worker and subagent system prompts: "ask_parent does not block. `wait` for the answer only when you cannot continue without it."
- The old `QuestionSeq` dedupe family can go after this lands. Sites: `btw.go:48`, `btw.go:81`, `main.go:945` (plus `jobs/job.go`, `tools/wait.go`, `tools/subagent.go`, `tools/bgbash.go`). Delete what is left and unused.
- `request_timeout_extension` stays as it is (follow-up).

### 4.8 Roles in full (A24, A47, A49 unchanged)

v0.3.0 role: `{model, prompt}`. v0.5.0 added `effort`. v0.8.0 adds the rest. All new keys are optional; absent = current behavior.

```json
// example values; defaults are 0
{
  "models": { "fast": "anthropic/claude-sonnet-5", "strong": "anthropic/claude-opus-5" },
  "default_model": "fast",
  "roles": {
    "worker": {
      "model": "fast",
      "fallback": ["strong"],
      "effort": "medium",
      "prompt": ".tyci/prompts/worker.md",
      "permission": "worktree-write",
      "network": true,
      "tools": ["read", "write", "edit", "find", "bash", "subagent", "wait", "ask_parent"],
      "limits": { "rounds": 60, "time_min": 90, "tool_calls": 400, "ping_min": 5 }
    },
    "review": { "model": "strong", "permission": "read-only", "network": false },
    "worker-critical": { "model": "strong", "permission": "worktree-write" }
  }
}
```

```go
// internal/tyciconfig or agent/config.go (follow where v0.3.0 put Role)
type Role struct {
    Model      string   `json:"model"`
    Fallback   []string `json:"fallback,omitempty"`   // names from "models"; tried in order
    Effort     string   `json:"effort,omitempty"`     // v0.5.0
    Prompt     string   `json:"prompt"`
    Permission string   `json:"permission,omitempty"` // "read-only" | "worktree-write" | "full"; default "worktree-write"
    Network    *bool    `json:"network,omitempty"`    // nil = true
    Tools      []string `json:"tools,omitempty"`      // nil = role default for the permission mode
    Limits     Limits   `json:"limits,omitempty"`
}

type Limits struct {
    Rounds    int `json:"rounds,omitempty"`     // maps to agent.Config.MaxIterations; 0 = unlimited (A1)
    TimeMin   int `json:"time_min,omitempty"`   // wall clock for the agent; 0 = unlimited
    ToolCalls int `json:"tool_calls,omitempty"` // 0 = unlimited
    PingMin   int `json:"ping_min,omitempty"`   // v0.5.0 ping interval; step > role > global > default (A33a)
}
```

**Permission modes**

| Mode | Tools allowed | bash | Notes |
|---|---|---|---|
| `read-only` | `read`, `find`, `skills`, `agents`, `todo`, `wait`, `ask_parent`, `message`, no MCP tools unless listed in `tools` | no bash | Reviewer, oracle, roadmap. |
| `worktree-write` | all of the above plus `write`, `edit`, `bash` | yes, cwd = role worktree | Worker. Writes outside the worktree are refused. |
| `full` | everything | yes | Only when asked for in config; the orchestrator never gives it by itself. |

Enforcement point: one function `tools.AllowedFor(role Role, name string) bool`, called in the dispatcher at Fire time (next to `enforcePlanGuard`, `agent/tools_exec.go:31`). A refused call returns a normal error result: `Error: tool "write" is not allowed for role "review" (permission read-only)`. For `worktree-write`, `write`/`edit` check that the resolved path (after `filepath.EvalSymlinks`) is inside the worktree. `bash` cannot be proven to stay inside the worktree; that is the sandbox (v0.11.0) problem. Say so in the docs; do not pretend otherwise.

**MCP**: `read-only` and `network:false` hide all MCP tools unless the role lists them in `tools`.

**Network**: `network:false` removes `web` and all MCP tools (unless listed in `tools`), and exports no proxy variables. It does **not** block network access from `bash` (a real block needs an OS sandbox, out of scope). Document that.

**Fallback**: when the role's model returns a non-retryable error or is out of retries, the agent loop switches to the next model of `fallback` for the rest of the run. `agent/fallback.go` already implements model fallback for the agent loop (exists today; read it first and reuse it; do not write a second mechanism). New work: take the list from the role, validate it, and log the switch as a bus notice.

**Validation at run start** (extends A30): unknown model name in `model`/`fallback`, unknown `permission`, negative limits, `effort` unsupported -> error naming role and key. Same-model worker/review stays a warning (A31).

**Limits**: `rounds` -> `agent.Config.MaxIterations`. `time_min` -> `context.WithTimeout` around the agent run. `tool_calls` -> counter in the dispatcher. Hitting a limit ends the agent with a clear reason string; the workflow runner then follows the `limit` transition or goes to `ask` (v0.3.0 rule A1). The orchestrator may use this as "stuck" input for 4.9.

### 4.9 Replace a stuck worker (A41)

No model change mid-run. The orchestrator ends the stuck agent and starts a new one with another role plus a summary.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant W as worker (stuck)
    participant R as worker-critical (new)
    O->>W: agent ctx cancel
    W-->>O: final message (reason)
    O->>O: build summary (see below)
    O->>R: start agent in the SAME worktree, role worker-critical, task + summary
    R-->>O: normal results
```

- Trigger (minimal): the orchestrator **model** decides, using the tool `replace_agent(agent_id, role, reason)`. It gets the stuck signal from v0.5.0 (missed pings) or from a hit limit (4.8). No automatic replacement rule in v0.8.0.
- Summary: built by tyci, not by the stuck worker: the worker's todo list, `git diff --stat` and `git log --oneline origin/<default>..HEAD` of the worktree, the last 20 lines of its progress history, and the stop reason. Cap at 4 KB. The first line is `Previous agent (role worker) was stopped: <reason>.`
- The new agent uses the same worktree and the same run, so the state machine still sees one `code` state. Visits are not reset: `max_visits` still counts (A1), so replacement cannot loop forever. It also counts towards the replacement cap: **at most 1 replacement per state visit** (hard-coded, decided).
- The old agent is cancelled first and its worktree mutations are finished (FIFO drained or cancelled) before the new one starts. Without this two agents write to one worktree.

### 4.10 Error handling

- `Fire` errors (bad JSON arguments, unknown tool, role forbids the tool) return an error `tool_result` inline. They never produce a placeholder.
- A panic in a tool goroutine is recovered, becomes `failed=true`, content `Error: tool panicked: <msg>`, and is published as `tool.result`. Never crash the agent.
- A `tool.result` that cannot be published (bus closed at shutdown) is written to the journal only.
- On resume (v0.5.0), every call still open in the log gets a synthetic `tool.result` with `failed=true, content="cancelled: session was restarted"`. Placeholders without a following notice must be accepted by replay/fork code (`session/`).
- Cancellation: ESC cancels the agent ctx; each call publishes a `cancelled` result (or only the journal if the loop already ended). For `bash` kill the process group.
- The agent ctx, not the call ctx, is given to `lock` (see section 3).

### 4.11 Security notes

- A role's `permission`, `network` and `tools` are checked in Go, in the dispatcher. A prompt can never widen them.
- Permission config comes from `~/.tyci/config.json` and `.tyci/config.json`. A repo-local file must **not** be able to raise a role to `full` or turn `network` on for a role the global file restricts. Rule: local config may only make a role stricter (`full` -> `worktree-write` -> `read-only`; `network` true -> false). A role defined only in local config is capped at `worktree-write`; `full` comes only from the global file. Test it, including the local-only case.
- Content of `tool.result` is untrusted text (web pages, issue text). It reaches the model only inside `<tyci-notice ...>` with `Origin=System`; it must never be rendered as a human turn.
- `full_path` files are 0600 and live in the run dir; they may contain secrets, so v0.5.0 log redaction (A12) applies to them later (Not verified whether v0.5.0 covers this path).
- `replace_agent` is only on the orchestrator, never on workers.

## 5. Config keys summary

| Key | Default | Meaning |
|---|---|---|
| `tools.background_after_fast_sec` | 2.5 | Inline wait for fast tools |
| `tools.background_after_slow_sec` | 60 | Inline wait for slow tools |
| `tools.background_after_sec.<tool>` | unset | Per-tool override |
| `tools.result_tail_bytes` | 16384 | Tail kept for large background results |
| `roles.<r>.fallback` | `[]` | Fallback model names |
| `roles.<r>.permission` | `worktree-write` | `read-only`, `worktree-write`, `full` |
| `roles.<r>.network` | `true` | Allow `web` and MCP tools |
| `roles.<r>.tools` | by mode | Explicit allow-list |
| `roles.<r>.limits.rounds/time_min/tool_calls` | 0 (none) | Per-agent limits (A1: no global default) |
| `roles.<r>.limits.ping_min` | 5 (default comes from v0.5.0) | Ping interval (v0.5.0 key, parsed here) |

## 6. Implementation plan

Order: 6.1 is the big one and ships a stub `timeoutFor` with fixed defaults (2.5 s fast, 60 s slow). 6.2 then adds the config. 6.1 blocks 6.2, 6.3, 6.4 and the eval. 6.5 and 6.6 come after. Order: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6.

Common rules: run `bin/lint.sh` and `go test -race ./... -count=1` before each commit; update `CHANGELOG.md` (removals are listed, A32); one issue = one PR.

### 6.1 feat(tools): background handoff for every tool on a bus message (A57)

**Files:** create `agent/dispatcher.go`, `agent/dispatcher_test.go`, `agent/wake.go`; change `agent/tools_exec.go`, `agent/agent.go`, `tools/wait.go`, `tools/bash.go`, `tools/bgbash.go`, `tools/subagent.go`, `tools/ask.go`, `tui_mode.go`, `main.go`, `commands.go`; add `docs/async-tools.md`.

**Tasks**
1. **Types** in `agent/dispatcher.go`:
   ```go
   type callState uint8 // queued, running, background, done, failed, cancelled
   type call struct {
       id      string        // "c7"
       name    string
       args    map[string]any
       state   callState
       done    chan struct{} // closed when Run returned
       result  string
       failed  bool
       started time.Time
       cancel  context.CancelFunc
   }
   type Dispatcher struct {
       mu     sync.Mutex
       seq    int
       calls  map[string]*call
       sub    bus.Subscription // the agent's own inbox
       pub    bus.Publisher
       agent  string
       cfg    DispatchConfig // timeouts, tail bytes, role policy
   }
   func (d *Dispatcher) Fire(ctx context.Context, tc stream.ToolCall) *call
   func (d *Dispatcher) Await(ctx context.Context, c *call) (content string, failed bool, placeholder bool)
   ```
2. **Fire**: decode args (reuse the first half of `runToolCall`), check the plan guard and the role policy, assign `c<N>`, derive the call ctx from the **agent** ctx, start the goroutine. The goroutine runs `runner.Run`, stores the result, closes `done`, and if the call was already marked `background`, calls `publishResult` (4.6 truncation included).
3. **Await** is the `select` of 4.1: `<-c.done`, `<-d.sub.Ready()` filtered by `wakesInline`, `time.After(timeoutFor(c.name))`, `<-ctx.Done()`. On wake/timeout take `d.mu`, re-check `done` (a race: the result may have just arrived; then return the real content), else set state `background` and return the placeholder text.
4. **executeTools**: keep the plan guard and per-tool grouping. Replace `wg.Wait()` by: Fire all calls in batch order, then `Await` each (in parallel goroutines, one per call, since awaits are independent), collect in order. Keep the `durations` and `failed` outputs (the display uses them). The display events (`ToolCallStart/End/Finish`) become keyed by `call_id`: add the display files to the Files list and one test, `TestDisplayEventsKeyedByCallID`.
5. **Loop** (`agent/agent.go`): 
   - Replace `cfg.NextMessages` drain with the v0.7.0 `sub.Drain` where v0.7.0 has not already done it. Keep the `canDrain` guard.
   - Placeholders are stored in history with `placeholder=true` in the session log.
   - A drained `tool.result` becomes one user-role text block `<tyci-notice kind=tool.result call_id=c7 failed=false>...</tyci-notice>` appended at the tail (do not insert into the middle, the cached prefix must stay stable). It may follow the `tool_result` blocks of the same user message.
   - **Turn end:** if the model made no tool calls and calls are in flight, block on `sub.Ready()`/ctx, drain, call the model again (extends the `PendingJobs` guard at line 429/562). Orchestrator exception: if only subagents run, the turn may end; `Ready()` wakes it later.
6. **`wait` on the inbox** as in 4.5. `tools/wait.go`: add `ids`, `mode`, `kinds`; keep `job_id` as alias; reuse `sleepInterruptibly`/`defaultSleep` for the plain-sleep path. Inject the inbox through an interface so the tool package does not import `agent/`.
7. **Delete** (separate commit, same PR): `SetUserPending`/`UserPending` and its call in `tui_mode.go:153-154`; bash `background_after` timer and param (bash then simply runs; the dispatcher backgrounds it); `runWithHandoff`, `watchForWaiting`, `subagentBackgroundAfterSec`, `SetJobObserver` handoff peek in `tools/subagent.go` (subagent becomes always-background: its `tool_result` is the placeholder at once; its final result is a `tool.result`/`job` message); `AskUnroutableCtxKey` and its use in `main.go:668`. Keep `KillAllBackgroundBash` for shutdown. `bash_output` and `kill_job` take a `call_id` (accept the old job id as alias for one release; list it in CHANGELOG).
8. **Locks:** `lock`/`unlock` receive the agent ctx (test: a lock without TTL survives past the call end and past the 2.5 s timeout).
9. **Headless** (`tyci run`, `--print`): after the model's last response, `wait for all in-flight` inside the host so no result is lost.
10. **Mutation FIFO (A60):** one FIFO per worktree for `write`, `edit`, `bash` and Lua with `ctx.run`/`ctx.write`, in `call_id` order. Reads run in parallel. `bash` with `parallel=true` skips the FIFO. Order at Fire time: plan guard, FIFO, parallel.
11. **Eval (A63):** `agent/eval/async_eval_test.go` with build tag `eval` (not in normal `go test`), see section 7.2.

**Tests**
- `TestAwaitInlineFastResult`: a stub tool returns after 10 ms; `Await` returns real content, `placeholder=false`.
- `TestAwaitTimeoutBackground`: stub sleeps 200 ms, fast timeout set to 20 ms; result is the placeholder `started, id=c1`, and later a `tool.result` is published with the real content.
- `TestAwaitBusMessageBackground`: stub sleeps 1 s; publish `user.message` at 20 ms; `Await` returns the placeholder within 100 ms.
- `TestAwaitIgnoresJobStatus`: a `job.status` message does not wake the wait.
- `TestWakesInlineTable`: table test of `wakesInline` for every kind.
- `TestAwaitRaceResultAndWake`: result and message at the same moment (run with `-race -count=50`); never both a real result and a duplicate notice.
- `TestOneToolResultPerToolUse`: batch of 3 calls, 1 backgrounded; the next user message has exactly 3 `tool_result` blocks and no extra for the late one.
- `TestLateResultIsTailTextBlock`: the notice is appended last and the earlier history bytes are unchanged.
- `TestCanDrainLastIteration`: no drain on the last allowed iteration (existing guard still holds).
- `TestLockSurvivesCallCtx`: lock without `seconds` is still held after the call is done.
- `TestMutationFIFOOrder`: two `write` calls to one worktree run in `call_id` order; `read` calls run in parallel.
- `TestBashParallelSkipsFIFO`: `bash` with `parallel=true` does not wait for the FIFO.
- `TestPlanGuardOrderKept`: a `todo` earlier in the batch counts for a later call.
- `TestWaitIDsAny`, `TestWaitIDsAll`, `TestWaitKinds`, `TestWaitWakesOnUserMessage`, `TestWaitJobIDAlias`: wait semantics from 4.5.
- `TestReplayAcceptsPlaceholderWithoutNotice` (in `session/`): replay and fork do not fail.
- `TestResumeClosesOpenCalls`: open call gets a synthetic cancelled result.
- Existing `tools/*_test.go` handoff tests that test deleted code are deleted or rewritten, not skipped.

**Acceptance criteria**
- [ ] A `bash sleep 30` call in the chat is backgrounded within the timeout, and a user message backgrounds it **immediately**.
- [ ] No reference to `SetUserPending`, `runWithHandoff`, `watchForWaiting`, `AskUnroutableCtxKey` is left (`grep -rn` returns nothing).
- [ ] Every `tool_use` has exactly one `tool_result` on Anthropic and OpenAI-compatible wire formats.
- [ ] `go test -race ./...` and `bin/lint.sh` are green.
- [ ] CHANGELOG lists the removals.

### 6.2 feat(tools): timeouts before background, 2-3 s fast and 60 s slow (A58, A64)

**Files:** change `agent/dispatcher.go` (a `timeoutFor(name)`), `agent/config.go` (or the file v0.3.0 used for the config types), `README.md` (public config); tests in `agent/dispatcher_timeout_test.go`.

**Tasks**
1. Add `ToolsConfig{BackgroundAfterFastSec, BackgroundAfterSlowSec float64; BackgroundAfterSec map[string]float64; ResultTailBytes int}` with the JSON keys from section 4.2. Use pointers or defaults-filled constructor so "absent" differs from `0`.
2. Merge global and local config like `LoadTyciConfig` does for `default_model` (see `agent/config.go:85-92`): local non-zero values win.
3. Class table in one place: `var fastTools = map[string]bool{...}`. Unknown or MCP -> slow. Use `tools.GetMCPToolRunner().HasTool(name)` (as in `MaxParallelFor`).
4. `timeoutFor(name)`: per-tool override > class > default.
5. Validation: negative -> config error with key name.
6. Keep kill deadlines from `runToolCall` unchanged (document the difference in `docs/async-tools.md`).

**Tests**
- `TestTimeoutDefaults`: `read` = 2.5 s, `find` = 2.5 s, `bash` = 60 s, `web` = 60 s, unknown = 60 s.
- `TestTimeoutMCPIsSlow`: a stub MCP runner tool gets 60 s.
- `TestTimeoutOverridePerTool`: `background_after_sec.bash=10` gives 10 s.
- `TestTimeoutZeroMeansImmediate`: `0` gives a placeholder at once.
- `TestTimeoutLocalOverridesGlobal` and `TestTimeoutNegativeIsError`.

**Acceptance criteria**
- [ ] `read` of a slow (network) file goes to the background after 2.5 s, not 60 s.
- [ ] Defaults and keys match section 5; README documents them.
- [ ] Kill deadlines are unchanged (existing tests green).

### 6.3 feat(tools): keep the last ~16 KB of large background results (A62)

**Files:** create `agent/result_tail.go`, `agent/result_tail_test.go`; change `agent/dispatcher.go` (`publishResult`).

**Tasks**
1. `func tailResult(content string, max int) (tail string, truncated bool)`: keep the last `max` bytes, advance to the next UTF-8 rune start, prefix with the `[truncated: ...]` line (the prefix is not counted in `max`).
2. `writeFull(runDir, callID, content) (path string, err error)` with `os.MkdirAll(dir, 0o700)` and `0o600`. If writing fails, still send the tail, set `full_path=""`, and add `(full output could not be saved)` to the prefix.
3. Call from `publishResult` only for background calls.
4. Add `truncated` and `full_path` to the `tool.result` payload and to the notice text.

**Tests**
- `TestTailKeepsLastBytes`: 40 KB input gives the last 16384 bytes after the prefix.
- `TestTailUTF8Boundary`: multi-byte rune at the cut is not split (result is valid UTF-8, `utf8.ValidString`).
- `TestTailSmallUntouched`: 100 bytes gives `truncated=false`, no file.
- `TestFullFileWritten`: file exists with mode `0600` and the full content.
- `TestFullFileWriteFailure`: read-only dir gives a tail plus the notice, no panic.
- `TestConfigTailBytes`: `result_tail_bytes=1024` is honoured.

**Acceptance criteria**
- [ ] A background `bash` printing 1 MB delivers about 16 KB to the model and the full output is on disk.
- [ ] The notice tells the model where the full file is.

### 6.4 feat(tools): async ask_parent (A61)

**Files:** change `tools/ask.go`, `jobs/registry.go` (the `Ask`/`Answer` path), `agent/dispatcher.go` (kinds), system prompt files for worker/subagent; delete leftovers of the dedupe family; tests `tools/ask_test.go`, `wiring_ask_notice_dedup_test.go` (rewrite).

**Tasks**
1. Register `ask.request` and `ask.reply` (4.3).
2. `AskTool.Run`: publish `ask.request`, return the text from 4.7 immediately. No blocking.
3. `AnswerTool.Run` publishes `ask.reply` with `ReplyTo`. Keep the tool name `answer_job`.
4. Parent resolution: `ParentAddr(agent)`, fallback orchestrator (bus rule from v0.7.0).
5. Add the prompt rule from 4.7 to the worker and subagent prompts (find them with `grep -rn "ask_parent" internal/agentdefs/builtin tools/ *.go`).
6. Remove dead code: the blocking path of `jobs.Registry.Ask`, `QuestionSeq` and `wiring_ask_notice_dedup` logic if unused after the change. `grep` before deleting.
7. Check that `ask_parent` works in workflow sessions (plan lists this as Not verified). If it does not, record it as a finding issue, do not widen this issue.

**Tests**
- `TestAskReturnsImmediately`: `Run` returns in under 50 ms with no answer.
- `TestAskReplyArrivesAsMessage`: after `answer_job`, the child's inbox has `ask.reply` with `ReplyTo` equal to the request Seq.
- `TestAskReplyWakesInlineWait`: a child in a backgroundable `bash` is woken by the reply.
- `TestAskNoParentGoesToOrchestrator`.
- `TestWaitKindsAskReply`: `wait(kinds=["ask.reply"])` returns on the reply.
- `TestAskDurable`: restart between request and answer: request is still delivered (v0.7.0 journal).

**Acceptance criteria**
- [ ] A child that asks and keeps working is not blocked.
- [ ] A child that calls `wait(kinds=["ask.reply"])` gets the answer.
- [ ] No blocking ask code remains.

### 6.5 feat(config): role fallbacks, permission mode, network and limits (A24)

**Files:** change the role config file from v0.3.0 (`Role`, loader, validator), create `tools/permission.go`, `tools/permission_test.go`; change `agent/dispatcher.go` (policy check), `agent/fallback.go` (take role list), `agent/agent.go` (limits), `agent/config_test.go`; update `README.md`.

**Tasks**
1. Extend `Role` as in 4.8; add `Limits`.
2. Merge rule: local config may only tighten (4.11). Implement `func tighter(global, local Role) Role`.
3. `Validate(cfg)` extends the v0.3.0 run-start validation (A30). Errors name role and key. Warnings (A31) unchanged.
4. `tools.AllowedFor(role, name)` and path check helper `insideWorktree(path, root)` using `filepath.EvalSymlinks`.
5. Dispatcher calls `AllowedFor` at Fire time; refused calls return an error result.
6. `network:false` filters `web` and MCP tools (unless listed in `tools`) out of the tool list sent to the model **and** refuses them at Fire time (double check).
7. Fallback: build the model chain `[model] + fallback`; hand it to the existing fallback code (`agent/fallback.go`). Publish a `System` notice when it switches.
8. Limits: `rounds` -> `MaxIterations`; `time_min` -> timeout ctx; `tool_calls` -> counter. On a limit, return an error with reason `limit: rounds|time|tool_calls` (typed error `ErrLimit` with the kind).

**Tests**
- `TestRoleParseFull`: JSON example from 4.8 parses to the expected struct.
- `TestRoleDefaults`: absent keys give `worktree-write`, network true, no limits.
- `TestRoleValidateUnknownModel`, `...UnknownPermission`, `...NegativeLimit`: error text names role and key.
- `TestLocalOnlyRoleCappedAtWorktreeWrite`: a role only in local config with `full` gets `worktree-write`.
- `TestLocalCannotWiden`: global `read-only`, local `full` -> `read-only`; global `network:false`, local `true` -> false.
- `TestReadOnlyRefusesWrite`, `TestReadOnlyAllowsRead`: dispatcher level.
- `TestWorktreeWriteRefusesOutside`: write to `../x` and via a symlink pointing out is refused.
- `TestNetworkFalseHidesWeb`: tool list has no `web`; a forced `web` call is refused.
- `TestFallbackSwitchesOnError`: stub provider fails the first model; second model is used; notice published.
- `TestLimitRounds`, `TestLimitTime`, `TestLimitToolCalls`: agent stops with `ErrLimit` of the right kind.
- `TestSameModelWarnsOnly` (A31) still passes.

**Acceptance criteria**
- [ ] A `review` role with `permission: read-only` cannot write or run bash, verified by test.
- [ ] A repo-local config cannot widen permissions.
- [ ] Hitting `rounds` ends the agent with a clear reason and the workflow goes to `ask` or the `limit` transition.
- [ ] README documents every new key with defaults.

### 6.6 feat(orchestrator): replace a stuck worker with another role plus a summary (A41)

**Files:** create `internal/orchestrator/replace.go`, `internal/orchestrator/replace_test.go`, `internal/orchestrator/summary.go`; change the orchestrator chat tool list (where `workflow_start` is registered in v0.3.0) and the orchestrator system prompt. If `internal/orchestrator` does not exist yet, follow v0.4.0 for the real location.

**Tasks**
1. Tool `replace_agent(agent_id, role, reason)`, orchestrator only. Validates: agent exists and belongs to a run; `role` is defined (A30); the run state has not used its replacement (4.9).
2. Cancel the old agent through the agent ctx and wait (bounded, 10 s) for its mutations to finish; if it does not end, kill and continue with a warning notice.
3. `BuildSummary(worktree, agent) (string, error)`: todo list, `git diff --stat`, `git log --oneline origin/<default>..HEAD`, last 20 progress lines, reason. Use `git` via `exec.CommandContext` with the worktree as `Dir`. Cap 4096 bytes (cut the progress part first).
4. Start the new agent with the same run, worktree and task text plus the summary; wire it to the same workflow state (no visit reset).
5. Record the replacement in `state.json` (one `replaced: {from_agent, to_role, reason, at}` entry per state visit) and send a chat notice.
6. Add one paragraph to the orchestrator prompt: when to use it (stuck pings, hit limit) and that it is a last resort.

**Tests**
- `TestReplaceValidatesRole`: undefined role -> error, the old agent is not touched.
- `TestReplaceOnlyOncePerState`: second call returns an error.
- `TestReplaceKeepsVisits`: `max_visits` counter unchanged after replacement.
- `TestSummaryContents`: temp git repo with a commit and a dirty file; summary has the diff stat and the log line and is at most 4096 bytes.
- `TestSummaryCapDropsProgressFirst`.
- `TestReplaceCancelsOldBeforeStartingNew`: the new agent starts only after the old one's last mutation finished (fake agents with ordered events).
- `TestReplaceWritesStateJSON`.
- `TestWorkerCannotCallReplace`: tool is absent from the worker tool list.

**Acceptance criteria**
- [ ] With a worker that is made to hang (stub), the orchestrator replaces it with `worker-critical`; the run finishes.
- [ ] `state.json` records the replacement; no second replacement is possible in the same state visit.
- [ ] The new agent's first message contains the summary.

## 7. Testing strategy

### 7.1 Unit and integration

- Unit: all tests named above. Use fake tools (sleeping stubs), a fake bus (v0.7.0 has an in-memory bus; use it), a fake provider.
- Race: `go test -race ./agent/... ./tools/... ./jobs/... -count=20` for the dispatcher. The races that matter: result vs wake, cancel vs finish, publish after close.
- Integration (`wiring_*_test.go` style in the repo root): start an agent with a stub provider that issues `bash sleep`, send a user message, assert the placeholder, then the notice, then a coherent history that the provider accepts (stub validates "every tool_use has one tool_result").
- Build matrix: `go test -tags "noanthropic,nogemini" ./... -count=1` must still pass.

### 7.2 Async eval (A63, exit criterion)

A small, repeatable eval, build tag `eval`, run by hand (it costs money, it is not in CI):

```bash
cd ~/work/crazy-goat/.worktrees/tyci-agent/issue-<N>
ANTHROPIC_API_KEY=... go test -tags eval ./agent/eval -run TestAsyncProtocol -v -count=1 -args -provider anthropic/<model>
OPENAI_API_KEY=... OPENAI_BASE_URL=... go test -tags eval ./agent/eval -run TestAsyncProtocol -v -count=1 -args -provider <openai-compatible>/<model>
```

Cases (each runs 3 times, must pass 3/3 or 2/3 with a recorded reason; threshold to confirm, see Q1):
1. Model calls `bash sleep 5`, gets the placeholder, then receives a `tool.result` notice, and answers using the result.
2. Model calls two tools, one is backgrounded; it does not call the backgrounded tool again.
3. User message arrives during a long call; model answers it first.
4. `wait(ids=[...])` returns the result.
5. `ask_parent` then continues work, reads `ask.reply` later.
6. A 100 KB result: model notices the truncation and, if needed, reads the full file.
Pass = no provider API error (no missing `tool_result`), and the final answer contains the expected marker string. Write the results table into the PR description.

### 7.3 Manual runbook

```bash
make build
./tyci                       # TUI chat
```
1. Ask: "run `sleep 20 && echo done` with bash". First set `"tools":{"background_after_sec":{"bash":3}}` in `~/.tyci/config.json` (required). Expect a placeholder after 3 s. Then "done" arrives as a notice.
2. While it runs, type "what is 2+2". Expect an immediate answer (the bash call is moved to the background at once).
3. Ask "read file X" on a slow mount (or use `find /` ): expect a placeholder after 2.5 s.
4. Print 1 MB: `yes x | head -c 1000000` via bash; expect `[truncated: ...]` and the file in `~/.tyci/...tool-results/`.
5. Role test: set `roles.review.permission` to `read-only`; run a review agent; ask it to write a file; expect the refusal text.
6. Config safety: put `"permission":"full"` in `.tyci/config.json` for a role that the global file sets `read-only`; start; expect `read-only`.
7. Replacement: start a workflow, make the worker hang (prompt it to run `sleep 3600`), tell the orchestrator to replace it; check `state.json` and the new agent's first message.
8. Checks: `grep -rn "SetUserPending\|runWithHandoff\|watchForWaiting\|AskUnroutableCtxKey" --include='*.go' .` (no output); `bin/lint.sh`; `go test -race ./... -count=1`.

## 8. Risks and open questions

Real risks:
- **R1: provider history rules.** A missing or duplicate `tool_result` makes Anthropic and OpenAI reject the request. Mitigation: the test that validates history on every stub turn, and the eval.
- **R2: races in the dispatcher** (result vs wake vs cancel). Mitigation: one mutex per call state, `-race -count=50` tests.
- **R3: prompt cache.** Late results must go only at the tail. A test pins the old bytes.
- **R4: `read-only` is not a sandbox.** `bash` and network from `bash` are not blocked. Doc must say so; real isolation is later (v0.11.0 sandbox work).
- **R5: big deletion** (handoff code, 4 files). Many old tests cover it; expect a large diff in 6.1. Do the delete as a separate commit.

Open questions (decide with Piotr before or during the work):
- **Q1.** Eval pass threshold (3/3, or 2/3?) and which OpenAI-compatible provider and model. Not decided.
- **Q2.** When a call goes to the background, does it keep its old kill deadline (read/write 30 s, bash 120 s, default 60 s) or run with no deadline until `kill_job`/cancel? Proposed minimal: keep the old kill deadlines; a call killed by its deadline publishes `failed` with `timed out`. Not decided.
- **Q7.** Check that v0.6.0 removed the `Tools` field of `agentdefs`, so the role `tools` list has no conflict. Not verified.
- **Q8.** Not verified: exact names/signatures of the v0.7.0 bus API (`Subscription`, `Publisher`, `Register`) and of the v0.3.0/v0.5.0 `Role` type and loader. Check them first and adjust the sketches.
- **Q9.** Not verified: whether `ask_parent` works in workflow sessions (plan, "Not verified").

## 9. Glossary

- **A57, A58, ...**: decision numbers in `tyci-orchestrator-plan.md`.
- **Agent ctx / call ctx**: the `context.Context` of the whole agent / of one tool call.
- **Background (a call)**: the caller stopped waiting; the tool goroutine runs on and its result comes later as a bus message.
- **Bus**: the typed message bus from v0.7.0 (`Publish`, `Subscribe`, `Ready`, `Drain`).
- **call_id**: per-agent id of one tool call (`c1`, `c2`, ...), used by `wait`, `bash_output`, `kill_job`.
- **Dispatcher**: the code in `agent/` that fires tool calls and decides inline vs background.
- **Durable / Latest**: bus delivery classes (never dropped / newest per key only).
- **Fallback (model)**: next model of a role used after the main model fails.
- **FIFO (mutation)**: one queue per worktree for calls that change files (A60).
- **Inline**: the caller waits for the real result in the same step.
- **Notice**: a `<tyci-notice ...>` block, a non-human message shown to the model.
- **Permission mode**: `read-only`, `worktree-write` or `full`, set per role.
- **Placeholder**: the `tool_result` text `started, id=cN; ...` for a backgrounded call.
- **Role**: a named agent setup (model, prompt, permissions, limits) in `config.json`.
- **Run / worktree**: one workflow execution / its git worktree under `~/.tyci/worktrees`.
- **Stuck worker**: a worker with missed pings or a hit limit that the orchestrator decides to replace (A41).
