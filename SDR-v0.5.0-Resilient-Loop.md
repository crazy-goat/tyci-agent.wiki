# SDR v0.5.0: a loop that survives problems

Status: Draft | Date: 2026-10-05 | [[Home]] | Previous: [[SDR-v0.4.0-Roadmap-and-Workers]] | Next: [[SDR-v0.6.0-Removals]]

Sources: `tyci-plan-v4.md` (milestone v0.5.0, decisions and Piotr's answers of 2026-10-05), `tyci-orchestrator-plan.md` (A12, A33, A40, A49, A56, A65, A9, notes 3, 5, 8).

## 1. Context and goal

v0.3.0 gives tyci one loop: `check_done -> code -> review loop -> push -> ci loop -> merge`, driven by a JSON state machine that writes `state.json` after every transition. v0.4.0 adds the roadmap greeting and 3 parallel runs. Both are built by tyci on its own `accepted` issues (dogfooding).

A loop that runs for hours meets four problems. v0.5.0 fixes exactly these:

1. The tyci process is restarted (crash, update of the installed binary, laptop sleep). Every run in flight is lost today, even though `state.json` exists.
2. An agent hangs: no model output, no running tool. Nobody notices.
3. Agents do not say what they are doing. The user and the parent see silence.
4. There is no record of what an agent did, and when there is one it may contain secrets.

Plus two smaller items: reasoning effort per role, and PR review comments that flow back to the worker.

**Exit criterion (from the plan):** 10 issues merged in a row with no human fix to the loop.

**What the user sees after v0.5.0:**

- After `tyci` is restarted, runs that were in flight continue from the state they were in, with a notice in the chat ("resumed run X at state Y").
- When an agent is silent for 3 minutes, its parent gets a message. After 3 more minutes it goes up the tree, and in the end to the human in the chat.
- Every agent posts a progress line at least every 5 minutes, even if the model forgets (the model is nudged at 2.5 minutes; at 5 minutes the harness posts one from the tool calls).
- Each run has a folder `~/.tyci/runs/<repo>/<run>/agents/` with one transcript per agent. Secrets are replaced by `[REDACTED]`. Runs older than 30 days are deleted.
- Roles in `config.json` can set `effort`.
- The reviewer posts its findings as one PR review; comments written by team members go back to the worker as new work.

## 2. Scope / out of scope

In scope (the six issues of the milestone):

| # | Issue title |
|---|---|
| 1 | feat(workflow): resume runs from state.json after a restart |
| 2 | feat(watchdog): idle detection from lastActivity, escalation to the parent after 3 min (note 8, A65) |
| 3 | feat(agent): automatic pings from tool calls, default 5 min, and a report_progress tool (A33) |
| 4 | feat(logs): agent transcripts under runs/<run>/agents, redacted secrets, 30-day retention (A12, A56) |
| 5 | feat(config): effort per role mapped per provider (A49) |
| 6 | feat(review): review posts PR comments; comments from team members go back to the worker (A40) |

Out of scope (do not build here):

- The message bus (v0.7.0). Escalation and pings in v0.5.0 use what exists: the `jobs` registry mailbox (`Registry.Post`) and `JobNotices`.
- Async tools and "replace a stuck worker with another role plus summary" (A41, v0.8.0). The watchdog only notifies; the parent decides.
- Role fallbacks, permission mode, network and limits (v0.8.0, A24).
- Durable delivery of pings (A55, v0.7.0). In v0.5.0 a missed ping is lost.
- TUI tree with ping colours (v0.9.0). v0.5.0 only exposes the data (see 5.3).
- Removal of console modes, `/model`, presets (v0.6.0).
- Resuming an agent's model conversation mid-turn. Resume restarts the current state (see 5.1).

## 3. Background: the code that matters

All paths are in `/Users/piotr.halas/work/crazy-goat/tyci-agent` (module `github.com/decodo/tyci`). Line numbers are from `main` at commit `400c5cc`.

Important: the v0.3.0 workflow runner (JSON state machine, `state.json`, `~/.tyci/runs`) is not in `main` yet. `internal/workflow/` today holds the older Lua engine (`engine.go`, `discover.go`). Issue 1 and issue 4 therefore depend on v0.3.0 issues "write state.json per transition" and "agent state runs a role through the existing subagent code". Names of v0.3.0 types below (`Run`, `RunState`) are assumptions: **Not verified**, the junior must check the merged v0.3.0 code first.

What exists and is reused:

| Area | Where | What it does today |
|---|---|---|
| Jobs registry | `jobs/registry.go`, `jobs/job.go` | Every subagent runs as a `jobs.Job` started with `Registry.Start` (`registry.go:104`). Jobs have `Status` (running, waiting_answer, terminal), a mailbox (`Post`, `registry.go:983`) and notices. |
| Last activity | `jobs/job.go:155-174` (`lastActivity int64`), `Registry.TouchActivity` (`registry.go:967`), `Job.LastActivity` (snapshot copy, `job.go:153`) | Unix-nano of the last sign of life. Set at `Start` (`registry.go:145`). Touched on every streamed Text/Thinking/ToolCall event (`tools/subagent.go`, `streamingCollector`) and on every line of a backgrounded bash. Used only by the jobs panel (`display/tui_jobs_panel.go:175-182`). No code acts on it. |
| Progress notes | `tools/progress.go:62` (`report_progress` tool), `Registry.SetProgress` (`registry.go:874`), `ProgressHistory` capped at 20 notes (`registry.go:854`), 2000 runes per note (`registry.go:866`) | A model can post a note. History is shown by `wait` and the jobs panel. |
| Progress heartbeat (nudge) | `Registry.NeedsProgressHeartbeat` (`registry.go:935`), `tools/heartbeat.go:62-86`, `agent/agent.go:154` (`Config.ProgressHeartbeat`), `agent/agent.go:638` (`buildProgressHeartbeatReminder`), wired in `main.go:527-545` | Asks the model to call `report_progress` when it was quiet. The threshold is `SubagentBackgroundAfterSec()` = 60 s (`tools/subagent.go:56`), which is a different thing (blocking-call handoff time) reused as a threshold. The nudge only reaches the model; nothing is sent to the parent. |
| Worktree | `internal/worktree/worktree.go:49` (`Add`) | Creates a temp worktree from HEAD. v0.3.0 replaces the location for runs with `~/.tyci/worktrees/<repo>/issue-N`. |
| Session files | `session/session.go:178` (`Open`), `WriteMessage` (`:264`), `WriteSessionEnd` (`:776`), `RebuildMessages` (`:1000`) | JSONL per main conversation in `~/.tyci/sessions/<project>/`. Subagents do NOT open a session file (`session.Open` is only called from `fork.go`, `commands.go`, `conductor/`). So a subagent transcript does not exist on disk today. |
| Provider URI options | `internal/tyciconfig/uri.go:17-60` (`?reasoning=xhigh`), `providers/config.go:507-528` (`uriOptions`), `connector/openai.go:11-18` (`OptReasoning`, `OptReasoningEffort`), `connector/responses.go:37` | Effort exists only for the OpenAI Responses protocol, as a URI query. `connector.Request` (`connector/message.go:34`) has no effort field. The Anthropic connector (`connector/anthropic.go:41`) and Gemini send nothing about thinking. |
| Ledger | `internal/ledger/ledger.go` | Per-model token and USD accounting. Unrelated to run logs; do not mix. |
| Redaction | none | `grep -ri redact` finds no code. Must be written. |

## 4. Design overview

Keep each piece small. No new process, no database, no scheduler. Everything is plain files plus one goroutine.

```mermaid
flowchart LR
  subgraph Run["run (internal/workflow runner, v0.3.0)"]
    S[state.json]
    A1[agent: worker]
    A2[agent: review]
  end
  W[watchdog goroutine]
  P[ping source: tool calls + report_progress]
  L[transcript writer + redactor]
  A1 -- TouchActivity --> W
  A1 -- tool call --> P
  P -- SetProgress --> J[(jobs.Registry)]
  W -- reads LastActivity --> J
  W -- Post to parent --> J
  A1 -- every message --> L
  L --> F[(runs/repo/run/agents/*.jsonl)]
  S -- on startup --> R[resume scan]
  R --> Run
```

Config keys added in v0.5.0 (all optional; defaults shown). They live in `~/.tyci/config.json` and `.tyci/config.json` (the v0.3.0 file, project overrides user):

```json
{
  "models": {
    "sonnet": {"provider": "anthropic", "id": "claude-sonnet-5-5"},
    "opus": {"provider": "anthropic", "id": "claude-opus-4-5"}
  },
  "default_model": "sonnet",
  "roles": {
    "worker": {"effort": "low"},
    "review": {"model": "opus", "effort": "low"}
  },
  "ping_interval": "5m",
  "watchdog": {"idle_after": "3m", "escalate_after": "3m"},
  "logs": {"retention_days": 30}
}
```

| Key | Default | Meaning |
|---|---|---|
| `ping_interval` | `5m` | A33 and note 3. Interval of progress notes. The `[auto]` note is written after one interval; the model nudge is sent after half of it. Global only, no per-role value. |
| `watchdog.idle_after` | `3m` | A65. No `lastActivity` for this long means idle. |
| `watchdog.escalate_after` | `3m` | A65. Parent did not react for this long means escalate one level up. |
| `logs.retention_days` | `30` | A56. `0` means never delete; negative is an invalid config error. |
| `default_effort`, `roles.<r>.effort` | unset | A49. Values: `low`, `medium`, `high`, `xhigh`, `max`. |

Durations use Go `time.ParseDuration` strings. An invalid value fails config load with the key name in the error (same pattern as the v0.3.0 A30 role check).

## 5. Design per area

### 5.1 Resume runs after a restart (issue 1)

**Idea:** `state.json` is the only source of truth. At startup, tyci scans `~/.tyci/runs/*/*/state.json`, finds runs that are not finished, and restarts each at its current state. We do not try to resume a model conversation. A state that was an agent state is simply run again from its start in the same worktree. This is the minimal option: worktree and branch keep the work already done, so the new agent sees the files and `git log`.

State file (v0.3.0 shape is assumed; v0.5.0 adds these fields, marked `+`):

```json
{
  "run_id": "20261005T101500Z-issue-42",
  "repo": "crazy-goat/tyci-agent",
  "workflow": "issue-to-merge",
  "issue": 42,
  "worktree": "/Users/x/.tyci/worktrees/tyci-agent/issue-42",
  "state": "ci",
  "status": "running",
  "visits": {"code": 2, "ci": 1},
  "history": [{"state": "code", "at": "2026-10-05T10:15:03Z", "result": "done"}],
  "pid": 48211,
  "resumed": 1
}
```

- `+ pid`: process id of the tyci instance that owns the run.
- `+ resumed`: counter of resumes of this run.
- `+ agent_seq`: run-wide agent sequence number, used for transcript file names (5.4).
- `+ last_comment_id`: see 5.6.

`status` values: `running`, `ask` (paused for the user), `done`, `failed`. Only `running` is resumed. `ask` stays paused (the user answers with `workflow_resume`; the notice is re-shown after restart).

```mermaid
stateDiagram-v2
  [*] --> running: workflow_start
  running --> running: transition (state.json rewritten)
  running --> ask: limit hit / ask state
  ask --> running: workflow_resume (user)
  running --> orphaned: owner process died
  orphaned --> running: resume scan (new process)
  orphaned --> ask: resumed > max_resumes (3)
  running --> done
  running --> failed
```

`orphaned` is not stored; it is a computed condition: `status == "running"` and the owner is gone. The owner is gone when `pid` is not alive (`syscall.Kill(pid, 0)` returns `ESRCH`). This is the only check; a heartbeat is an optional follow-up (it would also cover PID reuse and a frozen process). A live PID means another tyci instance owns the run: do not touch it. This also stops two tyci instances from running the same issue (the v0.4.0 rule "never two runs on one issue").

```mermaid
sequenceDiagram
  participant T as tyci (new process)
  participant FS as ~/.tyci/runs
  participant R as runner
  participant U as chat
  T->>FS: scan state.json files
  FS-->>T: run 42 status=running, pid dead
  T->>FS: write pid=self, resumed=resumed+1
  T->>R: Resume(run, state="ci")
  R->>R: verify worktree dir exists and branch is checked out
  R->>U: notice "resumed run 42 at state ci"
  R->>R: run state "ci" as on a fresh visit (visits NOT incremented again)
```

Rules:

1. Resume re-enters the saved `state` without increasing `visits[state]`. Otherwise a crash loop would eat the `max_visits` budget. Instead `resumed` is capped at 3 (`max_resumes`, constant, not configurable); above it (a fourth resume would be needed) the run goes to `ask` with the message "resumed 3 times, please check".
2. Check scripts are idempotent by design in v0.3.0 (`push.sh`, `merge.sh` use explicit refs and `--match-head-commit`); `merge.sh` must treat "already merged" as `merged`. Add that case if missing.
3. If the worktree directory is gone, the run goes to `ask`, never silently recreated.
4. Resume is automatic at startup but only for runs of the repo of the current session (A20, one repo per session).
5. Each resume is appended to `history` with `result: "resumed"`.

Go sketch (file `internal/workflow/resume.go`, new; adapt to the v0.3.0 types):

```go
// ScanResumable returns runs of repo that were running when their owner died.
func ScanResumable(runsDir, repo string, now time.Time) ([]RunState, error)

// ownerGone reports whether the process that wrote st is dead.
func ownerGone(st RunState) bool {
	if st.Status != "running" {
		return false
	}
	err := syscall.Kill(st.PID, 0)
	return errors.Is(err, syscall.ESRCH)
}
```

State file writes must be atomic: write `state.json.tmp`, `fsync`, `os.Rename`. If v0.3.0 does not do this yet, issue 1 adds it (a half-written file after a crash is the most likely real bug here).

### 5.2 Watchdog (issue 2)

Note 8 and A65: no activity means the watchdog pings the PARENT; the parent handles its child (nudge, ask, restart, kill). No reaction for another 3 minutes goes to the grandparent, up to the human.

"Activity" is `Job.LastActivity` (already tracked, no new code in the hot path). It counts model output and backgrounded bash output. A foreground tool that runs a long time with no output (for example `ci_wait.sh` sleeping) would look idle. Mitigation (minimal): a check state runs as a runner step, not as an agent job, and has no watchdog. Agent jobs that call a long foreground tool: the tool call itself counts as activity at `ToolCallEnd`, and the watchdog threshold is 3 min; long silent foreground tools in agent states are a known gap (open question 2).

Tree: parent of an agent job is `Job.ParentID` (`jobs/job.go:59`; `Registry.Start` takes `parentID`, `registry.go:104`). The parent of a top-level run agent is the run itself, represented by the orchestrator (the main conversation). The top of the chain is the human, reached through a chat notice.

```mermaid
stateDiagram-v2
  [*] --> Active
  Active --> Idle: now - LastActivity > idle_after (3m)
  Idle --> Active: any activity
  Idle --> PingedParent: message to parent (level 1)
  PingedParent --> Active: any activity of the child
  PingedParent --> PingedGrandparent: escalate_after (3m) with no activity
  PingedGrandparent --> PingedHuman: escalate_after again, no parent left
  PingedHuman --> Active: any activity
```

Algorithm (one goroutine, ticker every 15 s, file `internal/watchdog/watchdog.go`, new package):

```go
type Watchdog struct {
	Reg        *jobs.Registry
	IdleAfter  time.Duration // default 3m
	EscalateAfter time.Duration // default 3m
	Notify     func(toJobID string, text string) // parent == "" means the human
	state      map[string]*escState // jobID -> level + lastEscalationAt
}

type escState struct {
	level  int       // 0 none, 1 parent, 2 grandparent, ...
	sentAt time.Time // when the last message was sent
}

func (w *Watchdog) Tick(now time.Time) {
	for _, j := range w.Reg.List() { // List returns snapshots (registry.go:404)
		if j.Status != jobs.StatusRunning { delete(w.state, j.ID); continue }
		idle := now.Sub(j.LastActivity)
		st := w.state[j.ID]
		switch {
		case idle < w.IdleAfter:
			delete(w.state, j.ID) // activity resets the ladder
		case st == nil:
			w.escalate(j, 1, now)
		case now.Sub(st.sentAt) >= w.EscalateAfter:
			w.escalate(j, st.level+1, now)
		}
	}
}
```

`escalate(j, level)` walks `level` steps up the parent chain from `j`; when it runs past the top, it sends the human notice. Message text to a parent (English, plain; the idle time is the real `now - LastActivity` rounded to the minute, not a fixed value):

```
[watchdog] Agent <id> (role <role>, run <run>) has shown no activity for <idle, e.g. 3m>.
Last progress note: "<latest note or none>".
You may: send it a message, ask it a question, or cancel it.
```

Delivery in v0.5.0: `Registry.Post(parentID, text)` for agent parents (arrives at the parent's next loop iteration boundary), and the existing `JobNotices` chat notice for the human. If the parent is the workflow runner (not an agent), the runner has no loop to read a mailbox: the watchdog calls `Notify("")` immediately (the human notice) and the ladder stops there; there are no further levels. **Not verified:** how v0.3.0 represents the run as a job parent.

What the parent can do (no new tool): it already has `send_message`/`kill` style tools (**Not verified**: exact names in `tools/message.go`, `tools/killjob`; check with `grep -n 'Name()' tools/*.go`). The watchdog never kills anything by itself.

The watchdog stops reacting when the job is `waiting_answer` (the child is waiting for its parent; the parent is the slow one). That case is covered by escalation of the question (A55, v0.7.0).

### 5.3 Automatic pings and `report_progress` (issue 3)

A33 / note 3: every agent reports at a fixed interval, default 5 min; pings may be automatic from tool calls.

What exists: the `report_progress` tool and a nudge to the model after `SubagentBackgroundAfterSec` (60 s). What is wrong for v0.5.0:

1. The nudge threshold is the wrong knob (60 s, tied to blocking-call handoff). Replace it by half of `ping_interval` (default 5 min, so 2m30s).
2. The nudge depends on the model complying. After the interval, if the model still did not call `report_progress`, the harness must post an automatic ping itself.
3. The nudge is skipped when the role's tool whitelist lacks `report_progress` (`main.go:527-545`). The new automatic ping does not need the tool.

Minimal design:

- Keep `report_progress` and `ProgressHistory` unchanged (they are the ping store; the v0.9.0 tree reads them).
- Add `Registry.AutoProgress(id string, after time.Duration, text string) bool`: like `NeedsProgressHeartbeat`, but when `now - max(lastProgressAt, lastAutoAt) >= after` it calls `SetProgress(id, "[auto] "+text)` itself and returns true. `text` is built by the agent loop from the last tool call, for example `running bash: go test ./...` or `editing tools/foo.go`.
- In `agent/agent.go` at the same iteration boundary where `ProgressHeartbeat` is checked (~`agent.go:154` config; the check site is in `Run`, **Not verified** line), call a new `Config.AutoPing func(last string)` with a short description of the last tool call (tool name + first 80 chars of the main argument, no file contents).
- Order: first the model nudge (`buildProgressHeartbeatReminder`) at half of `ping_interval` (2m30s by default). If the model replies with `report_progress`, the clock resets. If a full `ping_interval` (5 min) passes with no note, the harness writes the `[auto]` note.
- The text posted by the harness must pass through the redactor of 5.4 (a bash command can carry a token).

Ping format in `ProgressHistory` stays a plain string. For the v0.9.0 colours, the tree needs only `lastProgressAt` (already on the job, unexported). Add a snapshot field `Job.LastProgressAt` copied in `Snapshot` (the comment at `job.go:130` explains why it must be copied). Colours are v0.9.0; do not build them.

Interval source: global `ping_interval`, else 5 min. `tools.JobProgressHeartbeatCheck` (`tools/heartbeat.go:73`) takes the nudge threshold (`ping_interval/2`) as an argument instead of reading `SubagentBackgroundAfterSec()`.

```mermaid
sequenceDiagram
  participant M as model
  participant AL as agent loop
  participant R as jobs.Registry
  participant P as parent / UI
  M->>AL: tool calls (no report_progress)
  Note over AL: half interval since last note
  AL->>M: system-reminder: call report_progress
  alt model complies
    M->>R: report_progress("fixing lint")
  else full interval (5 min) of silence
    AL->>R: AutoProgress("[auto] running bash: go test")
  end
  R-->>P: progress event (existing onEvent snapshot)
```

### 5.4 Agent transcripts, redaction, retention (issue 4)

A12: every agent in a run has its transcript in `~/.tyci/runs/<repo>/<run>/agents/`. A56: secrets redacted; runs older than 30 days removed.

Layout:

```
~/.tyci/runs/<repo>/<run>/
  state.json
  agents/
    001-worker.jsonl
    002-review.jsonl
    003-worker.jsonl        # next visit of code
```

File name: `<NNN>-<role>.jsonl`, `NNN` = run-wide agent sequence number (`agent_seq` in `state.json`, incremented for every agent start, including after a resume), so file names are unique and sorted.

Format: reuse the existing session JSONL (`session.Open` + `WriteMessage`, `session/session.go:178,264`) so the existing `transcript_viewer` and `RebuildMessages` read it with no new reader. Today subagents write no session. Issue 4 therefore adds: in the agent-state code path of the runner (v0.3.0), open a session at `agents/<NNN>-<role>.jsonl`, and hand it to the child agent loop. **Not verified:** how `agent.Run` is given a session (the main loop gets it in `commands.go:357`; check whether `agent.Config` has a session hook the subagent path can use). If not, the smallest change is a `Config.OnMessage func(role string, blocks []session.ContentBlock)` called where the loop appends messages.

Redactor (new package `internal/redact`, file `redact.go`):

```go
// Redact returns s with secrets replaced by "[REDACTED]".
func Redact(s string) string

// Add registers an exact secret string (loaded at start from the auth source).
func Add(secret string)
```

Built-in patterns (Go `regexp`, compiled once). Keep the list short and testable:

| What | Pattern idea |
|---|---|
| GitHub tokens | `\b(gh[pousr]_[A-Za-z0-9]{36,}|github_pat_[A-Za-z0-9_]{50,})\b` |
| Anthropic / OpenAI style keys | `\bsk-[A-Za-z0-9_\-]{20,}\b` |
| AWS access key id | `\bAKIA[0-9A-Z]{16}\b` |
| Bearer headers | `(?i)(authorization:\s*bearer\s+)[A-Za-z0-9._\-]+` keep the prefix group |
| `KEY=value` env style | `(?i)\b([A-Z0-9_]*(TOKEN|SECRET|PASSWORD|API_?KEY)[A-Z0-9_]*)\s*[=:]\s*\S+` keep the name |
| Private key blocks | `-----BEGIN [A-Z ]*PRIVATE KEY-----[\s\S]*?-----END [A-Z ]*PRIVATE KEY-----` |
| Values from `~/.tyci/auth.json` | exact strings loaded at start (all key values with length >= 8) |

The last row matters most: the tokens tyci really holds are known exactly. Load them from the provider auth source (`providers.AuthChain`, `providers/config.go` ~`:530`, **Not verified** a public accessor) and redact them literally.

Where to redact: in the writer, before bytes reach the disk. Not in the display path, and not in the model conversation (the model must still see what it needs; this is a log feature). Transcripts are written already redacted, so no later step can forget.

Retention (A56): at startup and then once per 24 h, `runlog.Prune(runsDir, retentionDays, now)` removes `~/.tyci/runs/<repo>/<run>` directories whose `state.json` has `status` in (`done`, `failed`) and whose age (mtime of `state.json`) is more than `retention_days`. With `retention_days: 0` nothing is deleted. Never delete a run with status `running` or `ask`. Delete the whole run directory (state included). Log the count with `debug` (`internal/debug`).

Security notes: file mode `0600`, dirs `0700`. Redaction is best effort; the README of the feature must say so. Never write the contents of `auth.json` or env dumps to the transcript on purpose.

### 5.5 Effort per role (issue 5)

A49: levels `low`, `medium`, `high`, `xhigh`, `max` plus `default_effort`; mapped per provider; a model without effort support: ignore with a warning.

Today: effort exists only as a URI query for OpenAI Responses (`?reasoning=xhigh`, `connector/responses.go:37`). Connectors have no effort in `connector.Request`.

Design (minimal): add one field and one mapping function.

```go
// connector/message.go, in Request
// Effort is the neutral level ("low".."max"); "" means provider default.
Effort string
```

Mapping (new file `connector/effort.go`; each connector reads `req.Effort` in `Stream`):

| Neutral | OpenAI Responses `reasoning.effort` | Anthropic | Gemini |
|---|---|---|---|
| low | `low` | thinking budget small | **Not verified** |
| medium | `medium` | medium budget | **Not verified** |
| high | `high` | large budget | **Not verified** |
| xhigh | `xhigh` | largest budget | **Not verified** |
| max | `xhigh` (highest available) | max budget | **Not verified** |

The exact Anthropic parameter (extended-thinking `budget_tokens` or the newer effort field of the model in use) must be read from the current Anthropic API docs when the issue is done. **Not verified**; the claude-api skill/docs are the source. For chat-completions OpenAI-compatible endpoints, send `reasoning_effort` only when `OptReasoning` is on (existing flag); otherwise ignore with a warning.

Resolution order for a role: `roles.<r>.effort`, else `default_effort`, else unset (provider default). A model that does not support effort: log one warning per model per process (`internal/debug` or the existing config-warning path, `providers.ConfigWarnings`), never an error. An unknown level string is a config error at load (name the key).

The URI query `?reasoning=` stays working and wins when both are set (no breaking change; removal of presets is v0.6.0). Open question 3 asks whether this precedence is right.

Wiring: the v0.3.0 role loader (`internal/tyciconfig` or the new config package from v0.3.0) puts `Effort` into the resolved role; the code that builds the child `connector.Request` sets `req.Effort`.

### 5.6 Review comments on the PR and back to the worker (issue 6)

A40: review posts comments on the PR; comments from team members on the diff go back to the worker as new work.

Current v0.3.0 flow: the reviewer writes `review.md` with the first line ACCEPT or CHANGES, and the verdict drives the loop. The PR exists only after `push` (after the review loop). So there are two moments to consider; minimal option first:

- After `push` opens the PR (v0.3.0 step), a new check script `post_review.sh` posts the final `review.md` as ONE PR review (`gh pr review <N> --comment --body-file review.md`), One call, no new agent.
- Team comments: a new check `fetch_comments.sh` runs in the `ci` loop (before `merge`). It lists review comments and issue comments newer than the stored `last_comment_id`, keeps only authors with write/admin permission (same API as `check_done`: `gh api repos/{o}/{r}/collaborators/{user}/permission`) and excludes the bot/own login. It prints `none` or `new`, and writes the filtered comments to `<worktree>/../comments.md` (outside the repo tree, not committed). `new` goes to `code` with `comments.md` added to the worker task. `none` continues.
- Comments from non-team users are never given to an agent (the same rule as in v0.3.0 for issues). This is the main security note of this issue: a PR comment is untrusted text if the author is not on the team.

Line comments on the diff are out of scope for v0.5.0 (follow-up issue). The reviewer posts ONE summary review.

State file additions: `last_comment_id` (int64) in `state.json`, so a resume does not re-send old comments.

Visit accounting: going back to `code` because of team comments counts as a normal `code` visit (`max_visits: 3`, answer 3 of Piotr), then `ask`. No new limit.

## 6. Implementation plan (one subsection per issue)

Order: 1, 4, 3, 2, 5, 6 (4 first after 1 because 2 and 3 use run paths; 5 and 6 are independent and can run in parallel with the rest). Each is one PR, built by tyci on itself, so each needs the usual `AGENTS.md` checks: `bin/lint.sh`, `go test ./... -count=1`, `go test -race ./...`.

### Issue 1: feat(workflow): resume runs from state.json after a restart

Files: `internal/workflow/resume.go` (new), `internal/workflow/resume_test.go` (new), the v0.3.0 state writer (change: atomic write, new fields), `main.go` or the v0.4.0 orchestrator start-up (call the scan).

Tasks:
1. Read the merged v0.3.0 `state.json` writer. Add `pid`, `resumed`, `agent_seq` to the struct and JSON. Make the write atomic (tmp + fsync + rename).
2. Write `ownerGone` and `ScanResumable` (5.1).
3. Write `Resume(ctx, st)`: claim (write own pid, `resumed++`), check worktree exists, check `resumed <= 3`, then enter the saved state without touching `visits`.
4. Call the scan once at start-up after config load and before the v0.4.0 greeting plans new work. Resumed runs count toward the worker limit (v0.4.0 counter in `internal/orchestrator`). **Not verified**: how that counter is exposed.
5. Chat notice for each resumed run through `JobNotices`, and re-show the notice of every `ask` run (so the user sees runs waiting for them after a restart).
6. Make `merge.sh` print `merged` when the PR is already merged (check `gh pr view --json state`).

Tests (names and asserts):
- `TestOwnerGone_DeadPID`: a state with a dead PID (start and wait a `true` process, use its PID) is orphaned.
- `TestOwnerGone_LivePID`: own PID is not orphaned.
- `TestScanResumable_SkipsDoneAskFailed`: only `running` orphans are returned.
- `TestResume_DoesNotIncrementVisits`: `visits` identical before and after.
- `TestResume_CapAtThree`: fourth resume moves the run to `ask`.
- `TestResume_MissingWorktreeGoesToAsk`.
- `TestScanResumable_ReshowsAskNotice`: a run with status `ask` is not resumed, but its ask notice is shown again after restart.
- `TestStateWrite_Atomic`: a leftover `state.json.tmp` does not break a read, and the old `state.json` stays valid.
- `TestResume_EndToEnd_StubScripts`: runner with stub scripts; kill the runner after state `ci` is written, start a new runner, assert it finishes at `merged` and `history` has a `resumed` entry.

Acceptance:
- [ ] Killing tyci with `kill -9` during a run and starting it again continues the run at the saved state.
- [ ] `max_visits` is not consumed by a resume.
- [ ] A second tyci instance does not take over a run whose PID is alive.
- [ ] Crash while writing `state.json` never leaves an unreadable file.
- [ ] `ask` runs stay paused after restart.

### Issue 2: feat(watchdog): idle detection from lastActivity, escalation to the parent after 3 min

Files: `internal/watchdog/watchdog.go`, `watchdog_test.go` (new); `main.go` (start the goroutine); config loader (keys `watchdog.*`).

Tasks:
1. Confirm how the run/orchestrator is represented as a parent (`Job.ParentID` exists, `jobs/job.go:59`).
2. Implement `Watchdog.Tick` (5.2) with an injected clock (`now` argument) so tests do not sleep.
3. Parent chain walk and `Notify` implementation: `Registry.Post` for agent parents, chat notice for the human.
4. Message text as in 5.2, with the real idle time and the last progress note. Add a test `TestTick_MessageUsesRealIdleTime`.
5. Start one goroutine with a 15 s ticker, stopped by the process context.
6. Config keys with the defaults from section 4 (global only).

Tests:
- `TestTick_NoActivityBelowThreshold`: idle 2m59s sends nothing.
- `TestTick_PingsParentOnce`: idle 3m sends exactly one message to the parent, a second `Tick` 15 s later sends none.
- `TestTick_EscalatesToGrandparent`: after 3 more minutes with no activity the grandparent gets a message.
- `TestTick_EscalatesToHuman`: top of chain reached, `Notify("")` is called.
- `TestTick_RunnerParentNotifiesHumanImmediately`: parent is the runner; the first idle tick calls `Notify("")` and no later level is sent.
- `TestTick_ActivityResetsLadder`: `TouchActivity` between ticks clears state; a new idle period starts at level 1.
- `TestTick_IgnoresWaitingAnswerAndTerminal`.

Acceptance:
- [ ] A stub agent that sleeps produces a parent message after 3 min (fake clock in test; manual run with `idle_after: "20s"`).
- [ ] No message for a job that streams output.
- [ ] Nothing is killed by the watchdog.
- [ ] Config values validated at load.

### Issue 3: feat(agent): automatic pings from tool calls, default 5 min, and a report_progress tool

Files: `jobs/registry.go` (`AutoProgress`), `jobs/job.go` (`LastProgressAt` snapshot field), `tools/heartbeat.go` (interval parameter), `agent/agent.go` (`AutoPing` hook), `main.go:527-545` (wiring, interval from config), config loader.

Tasks:
1. `report_progress` already exists (`tools/progress.go:62`): keep it, make sure it is in the default tool list of the `worker` and `review` roles of v0.3.0 (check `tools/toolgate.go`). Add `report_progress` to `alwaysAllowedTools` (`tools/toolgate.go:158`, today `{"help", "lua"}`) so the whitelist can never hide it; this removes the trap noted at `main.go:527`. Verify the registered tool name first (`grep -n 'report_progress' tools/progress.go`).
2. Replace the `SubagentBackgroundAfterSec` threshold by `ping_interval/2` (nudge) in `JobProgressHeartbeatCheck`; `AutoProgress` uses the full `ping_interval`.
3. Add `Registry.AutoProgress` (5.3) with the same lock discipline as `NeedsProgressHeartbeat` (check-and-set under `r.mu`).
4. In the agent loop keep a `lastToolSummary string` updated after each tool call; call `AutoPing(summary)` when the model nudge was already sent and the full `ping_interval` passed.
5. Pass summaries through `redact.Redact` (issue 4 package; if issue 4 is not merged yet, merge order is 4 before 3, or land a stub).
6. Copy `lastProgressAt` into `Job.LastProgressAt` in `Snapshot`.
7. System prompt of `worker` and `review` roles: add one sentence "Call report_progress every few minutes with one short line." (prompt text lives in the v0.3.0 roles).

Tests:
- `TestAutoProgress_FiresAfterInterval` and `TestAutoProgress_NotBeforeInterval` (registry, fake times through a `now` hook or small intervals).
- `TestAutoProgress_ResetsOnModelNote`: a real `SetProgress` resets the clock.
- `TestAutoProgress_NotForTerminalJob`.
- `TestAgentLoop_AutoPingAfterIgnoredNudge`: stub model that never calls `report_progress`; with `ping_interval: 10ms` assert one `[auto]` note appears and the nudge came first.
- `TestAutoPing_Redacted`: a tool summary with `ghp_` + 36 chars is stored as `[REDACTED]`.
- `TestSnapshot_LastProgressAt`.

Acceptance:
- [ ] A silent stub agent shows an `[auto]` note in `ProgressHistory` after one `ping_interval`.
- [ ] A model that calls `report_progress` itself gets no `[auto]` note.
- [ ] Default interval is 5 min; the global `ping_interval` overrides it.
- [ ] No change in the hot path cost of `TouchActivity` (benchmark not needed; do not take `r.mu` there).

### Issue 4: feat(logs): agent transcripts under runs/<run>/agents, redacted secrets, 30-day retention

Files: `internal/redact/redact.go`, `redact_test.go` (new); `internal/runlog/runlog.go`, `runlog_test.go` (new: open transcript, prune); v0.3.0 agent-state code (open a transcript per agent visit); `agent/agent.go` (message hook if needed); config loader (`logs.*`).

Tasks:
1. Implement `redact.Redact` with the patterns of 5.4 and the exact-token list loaded from the auth source. Keep names after the colon of `KEY=` so logs stay readable.
2. Create `agents/` dir with mode 0700 and the file `NNN-role.jsonl` (0600) per agent start, `NNN` from `agent_seq`.
3. Route every message the child writes (assistant text, tool calls, tool results) through the session writer with `Redact` applied to every string before write. Do this inside one function (`runlog.Writer.Write`), not at each call site.
4. `runlog.Prune(runsDir, days, now)` (5.4). Call at start-up and every 24 h.
5. Config: `logs.retention_days` (30; 0 = never delete; negative fails config load naming the key).
6. Document in `README.md` where logs are and that redaction is best effort.

Tests:
- `TestRedact_Table`: one row per pattern in 5.4 (input, expected output); includes `Authorization: Bearer abc` keeps the prefix, `OPENAI_API_KEY=sk-...` keeps the name.
- `TestRedact_NoFalsePositive`: a normal Go file and a git SHA stay unchanged.
- `TestRedact_ExactTokens`: a configured token value is replaced anywhere, also inside JSON.
- `TestWriter_NeverWritesSecret`: write a message with a token, read the file bytes, assert the token is absent.
- `TestWriter_FileModes`: 0600 and 0700.
- `TestPrune_RemovesOldDoneRuns`, `TestPrune_KeepsRunningAndAsk`, `TestPrune_ZeroKeepsAll`, `TestPrune_KeepsNewRuns`.

Acceptance:
- [ ] After a run, `~/.tyci/runs/<repo>/<run>/agents/` has one file per agent visit, readable by the existing transcript viewer (**Not verified**; if not, readable with `jq`).
- [ ] `grep` for a known test token in the whole run directory finds nothing.
- [ ] A `done` run with mtime 31 days old is deleted at start; a `running` one is not.
- [ ] No secret value appears in `state.json` either (check the writer; it should only hold ids and states).

### Issue 5: feat(config): effort per role mapped per provider

Files: v0.3.0 config package (role struct + validation), `connector/message.go` (`Request.Effort`), `connector/effort.go` (new, mapping), `connector/responses.go`, `connector/anthropic.go`, `connector/gemini.go`, `connector/openai.go`, tests next to each.

Tasks:
1. Add `Effort string` and `DefaultEffort` to the config structs; validate against the five levels.
2. Add `Request.Effort`. Set it from the resolved role where the child `Request` is built.
3. Implement per-connector mapping (table in 5.5). Read the provider docs for the Anthropic and Gemini parameters first and put the links in the PR. Unsupported model: one warning, no error.
4. Keep `?reasoning=` precedence (URI wins).
5. Add `effort` to the example in `README.md` config section.

Tests:
- `TestEffortValidate`: valid levels pass, `"ultra"` fails with the key name.
- `TestRoleEffortResolution`: role value, then default, then empty.
- `TestResponsesEffortMapping`: `max` becomes `xhigh` in the request body JSON.
- `TestAnthropicEffortMapping`: request JSON contains the thinking parameter chosen in step 3 for each level; empty effort leaves the body unchanged (golden compare with today's body).
- `TestUnsupportedModelWarnsOnce`.
- `TestURIReasoningWins`.

Acceptance:
- [ ] A role with `effort: "low"` changes the outgoing request on Anthropic and OpenAI Responses (seen in a recorded request body in tests).
- [ ] No effort set means byte-identical requests to today.
- [ ] Unknown level fails at config load.

### Issue 6: feat(review): review posts PR comments; comments from team members go back to the worker

Files: `.tyci/checks/post_review.sh`, `.tyci/checks/fetch_comments.sh` (new, per answer 4 of Piotr checks live in the repo), embedded defaults copy in the binary, builtin `issue-to-merge.json` (new states `post_review`, `comments`), tests with stub `gh`.

Tasks:
1. `post_review.sh`: after the PR exists, post `review.md` as one PR review. Exit 0 even when posting fails (print `fail`; the runner goes on).
2. `fetch_comments.sh`: list PR review comments and issue comments after `last_comment_id`; filter by collaborator permission (write/admin) and drop the agent's own login; print `none` or `new`; write `comments.md`.
3. Workflow changes in `issue-to-merge.json`: `push -> post_review -> ci`; in the CI loop before `merge`: `fetch_comments`, `new -> code`, `none -> merge`. `code` task text includes `comments.md` when it exists.
4. Persist `last_comment_id` in `state.json`.
5. Do not let the reviewer post anything itself (it stays read-only; the script posts).
6. Per answer 2 of Piotr: PRs touching `.github/**`, `.tyci/**` or check scripts stop at `ask` before merge. This issue edits `.tyci/checks/`, so its own PR is such a case and needs a human merge.

Tests (stub `gh` on `PATH`, shellcheck clean per `bin/lint.sh`):
- `TestPostReview_Body` (assert the stub `gh` got the review body).
- `TestFetchComments_FiltersNonTeam`: comment from a user with `read` permission is absent from `comments.md`.
- `TestFetchComments_NewerThanLastID`.
- `TestFetchComments_ExcludesOwnLogin`.
- `TestRunner_CommentsGoBackToCode` (runner test with stub scripts: `new` goes to `code` and consumes a visit; the third one goes to `ask`).

Acceptance:
- [ ] The PR shows the review text as a review.
- [ ] A comment from a team member leads to a new `code` visit with that comment in the task.
- [ ] A comment from an outsider is never seen by an agent.
- [ ] No duplicate processing of a comment after a resume.

## 7. Testing strategy

Unit: every package has table tests with fake clocks; no `sleep` over 100 ms (the repo had flaky tests before, see commit `5bad4ee`). Run `go test -race ./... -count=1`; the watchdog and registry code is concurrent. Also run `go test -tags "noanthropic,nogemini" ./... -count=1` because issue 5 touches connectors that are excluded by those tags.

Integration (runner with stub scripts, no network, no model): reuse the v0.3.0 stub-script runner tests. Add scenarios: crash and resume, silent agent with watchdog, comments loop.

Exit criterion check: 10 merged issues in a row. Procedure: label 10 small real issues `accepted` in milestone v0.6.0 and let v0.4.0 workers drain them; record per run whether a human edited anything in the loop. Count a "human fix to the loop" as any commit by a human to `internal/workflow`, `.tyci/checks`, or a manual `git`/`gh` step on a run. Keep the table in the milestone issue.

Manual runbook (after install: `make install`; v0.3.0 runbook has the label step):

```bash
# 1. Resume
tyci                                   # chat: "work on #N"
# in another terminal, while state is "code" or "ci":
cat ~/.tyci/runs/crazy-goat-tyci-agent/*/state.json | jq '{state,status,pid,resumed}'
pkill -9 tyci
tyci                                   # expect notice "resumed run ... at state ..."
jq '.resumed' ~/.tyci/runs/*/*/state.json   # 1

# 2. Watchdog (short thresholds in .tyci/config.json: "watchdog": {"idle_after": "20s", "escalate_after": "20s"})
# start a run whose worker task is "sleep 120 in bash"; expect a parent notice at ~20s, a human notice at ~60s.

# 3. Pings
# set "ping_interval": "30s"; run a long task; then
# open the jobs panel and read the progress history of the agent. Expect "[auto]" notes.

# 4. Logs
ls ~/.tyci/runs/*/*/agents/
grep -R "ghp_" ~/.tyci/runs/ || echo clean
touch -d '31 days ago' ~/.tyci/runs/<repo>/<old-done-run>/state.json && tyci   # old run removed (on macOS: touch -t 202608301200)

# 5. Effort
# set roles.worker.effort = "high"; run with debug on and look at the outgoing request body (see internal/debug).

# 6. Review comments
gh pr view <N> --comments
gh pr comment <N> --body "please rename X"   # as a team member; expect a new code visit
```

## 8. Risks and open questions

Risks:

- v0.5.0 sits on top of v0.3.0 types that are not merged yet. First task of issues 1 and 4 is to read the merged v0.3.0 code and adjust names here. **Not verified:** run and state struct names, how the run is a job parent, how agent states pass a session.
- The watchdog can false-alarm on a long silent foreground tool. It only notifies, so the cost is a noisy message.
- Redaction is regex based; an unknown token format leaks. Exact-token redaction of the user's own configured keys covers the main case.
- Resume re-runs an agent state from its start; a worker may repeat work. Worktree and commits keep the result, and `max_visits` is not consumed, so the cost is time and tokens.
- Anthropic and Gemini effort parameters: **Not verified** (docs must be read during issue 5).

Open questions (need Piotr):

1. Resume of an agent state: restart the state from scratch (this SDR), or also replay the old conversation from the agent transcript? Replay is more work and not needed for the exit criterion.
2. Watchdog on long silent foreground tools: accept the gap, or pause the idle clock while a foreground tool runs?
3. Effort: should `?reasoning=` in a model URI win over the role `effort` (this SDR) or the reverse?
4. Automatic resume at start: always, or only after a prompt in the chat? This SDR resumes without asking and prints a notice.

## 9. Glossary

| Term | Meaning |
|---|---|
| Run | One execution of a workflow for one issue, stored in `~/.tyci/runs/<repo>/<run>/`. |
| State | A node of the workflow JSON (`check`, `agent`, `end`, `ask`). |
| `state.json` | The file with the current state of one run, rewritten at each transition (A9). |
| Resume | Continue an unfinished run from its saved state after a restart. |
| Orphaned run | A run with status `running` whose owner process is dead or silent. |
| Job | A running subagent in `jobs.Registry`. |
| Parent | The agent (or orchestrator) that started a job. |
| `lastActivity` | Timestamp of the last sign of life of a job (`jobs/job.go:174`). |
| Watchdog | The goroutine that turns idleness into messages up the tree (note 8, A65). |
| Ping | A short progress line of an agent, by the model or automatic (`[auto]`). |
| Nudge | The harness reminder asking the model to call `report_progress`. |
| Effort | Neutral reasoning level (`low` to `max`) mapped to each provider (A49). |
| Redaction | Replacing secrets with `[REDACTED]` before data is written. |
| Escalation | Sending the idle message one level up when nobody reacted. |
| Team member | A GitHub user with write or admin permission on the repo. |
| `ci-ok` | The required CI status check that gates merges. |
