# SDR v0.3.0: One issue, start to merge, on tyci itself

Status: **Draft** | Date: 2026-10-05 | [[Home]] | Previous: none (first SDR) | Next: SDR-v0.4.0-Roadmap-and-Workers (not written yet)

Sources: `tyci-plan-v4.md` (roadmap, section 5 answers win), `tyci-orchestrator-plan.md` (decisions A1..A78, notes 1-15; note 10 replaces the old DAG format), and the code in `tyci-agent` as of `main` at commit 400c5cc. Line numbers below were checked on that commit. Re-check them before relying on them.

---

## 1. Context and goal

tyci-agent is a Go CLI (`github.com/decodo/tyci`, binary `tyci`) that runs LLM agents. Today the process around an issue (pick, code, review, push, CI, merge, findings) is done by a human and by hand-started agents, following `docs/workflow.md`.

v0.3.0 is the smallest thing that lets tyci work on its own GitHub issues (dogfooding). Everything after v0.3.0 is a normal `accepted` issue on tyci-agent, built by tyci through this loop. So v0.3.0 contains only what one issue needs to travel from `accepted` to a squash-merged PR. It rewrites nothing and removes nothing.

What the user sees after v0.3.0:

1. They install the `tyci` binary by hand (`make install`) and start the TUI in a clone of tyci-agent.
2. They label an issue `accepted` and type `work on #N` in the chat.
3. The chat model calls the tool `workflow_start`. A plain Go state machine takes over: gate check, worker agent in a fresh worktree, review agent (separate session), push, wait for CI, squash merge, findings step, end.
4. `workflow_status` shows the current state. A completion notice arrives in the chat through `JobNotices`. A run that needs a human pauses in `ask`; the user answers and `workflow_resume` continues it.
5. `~/.tyci/runs/<repo>/<run>/state.json` shows every transition.

Exit criterion (from the plan): one real `accepted` issue is merged by tyci, with worker and reviewer as separate sessions, and `state.json` shows every transition. An unlabelled issue and an issue from a non-member stop at `check_done` with no agent started. A red CI run that is forced 3 times ends in `ask`, not in a merge.

This SDR also defines, in depth, the **workflow JSON format** and the **check-script contract**, because every later SDR (v0.4.0 roadmap, v0.5.0 resume, v0.10.0 lifecycle workflows, v0.13.0 semi-auto mode) builds on them.

## 2. Scope and out of scope

In scope (the 19 issues of milestone v0.3.0, see section 6):

- Minimal config loader (`models`, `default_model`, `roles`).
- Worktree creation under `~/.tyci/worktrees/<repo>/issue-N` from `origin/<default>`.
- State-machine runner: `check`, `agent`, `end` states, named transitions, `max_visits`, `ask` pause, start-time validation.
- Check scripts (bash, sandboxed Lua) with exit-code or printed-key transitions.
- Agent states through the existing subagent code.
- `state.json` per transition.
- Builtin checks: `issue_done.sh`, `push.sh`, `ci_wait.sh`, `merge.sh`, `rebase.sh`.
- Roles `worker`, `review`, `merge_decision` and the `findings_to_issues` task.
- Builtin `issue-to-merge.json`, embedded in the binary.
- Chat tools `workflow_start`, `workflow_status`, `workflow_resume`.
- Runner tests with stub scripts, and the dogfooding runbook.

Out of scope (do NOT build; each is a later issue):

| Not in v0.3.0 | When |
|---|---|
| Roadmap, orchestrator picking issues and its prompt, 3 parallel workers, greeting, `Forge` Go interface | v0.4.0 |
| Resume after restart, watchdog, pings, redacted transcripts, effort per role, PR comments by review | v0.5.0 |
| Removing console modes, `/model`, presets, `.tyci/agents/*.lua` workflows | v0.6.0 |
| Message bus, async tools | v0.7.0, v0.8.0 |
| TUI layout, semi-auto human review, release/rebalance workflows, planner, memory | later |
| Role fallbacks, permission modes, network/limits per role, global limits | v0.8.0 |

One run at a time, started from the chat (answer 5). `tyci workflow run <json>` for JSON files is NOT part of v0.3.0 (it comes with the headless CLI in v0.6.0); the existing `tyci workflow run <name>.lua` command stays untouched.

## 3. Background: the current code that matters

| Where | What it does today | What v0.3.0 does with it |
|---|---|---|
| `internal/worktree/worktree.go:49-72` `Add(ctx, repo, label)` | Creates a worktree in `os.MkdirTemp("", "tyci-worktree-")`, branch `tyci/<label>` from `HEAD`. `Remove` (`:105`-ish) deletes it. | Not changed. Add a new function (`AddIssue`) next to it for the fixed location and base. |
| `tools/subagent.go:261` `subagentTask`; `:1416-1431` | `Isolation == "worktree"` makes the child create its own temp worktree via `worktree.Add`. | The runner must NOT use `isolation`. See 6.5. |
| `tools/subagent.go:1546-1551` + `tools/workdir.go:25-37` | `WithWorkdir(ctx, dir)` makes every tool resolve relative paths against `dir`. Applied only when the child made its own worktree (`wt != nil`). | v0.3.0 puts the run worktree into the ctx with `WithWorkdir` before calling the subagent. Whether the child inherits the parent ctx value: Not verified (see 8). |
| `internal/workflow/engine.go` (805 lines), `discover.go` | Lua orchestration engine. `NewEngine` builds a gopher-lua state, calls `tools.RestrictLuaStdlib(L)` (`tools/lua_eval.go:250`), `L.SetContext(ctx)`. `tyci.run_tool`, `tyci.new_session`, `tyci.subagent`, `tyci.wait`. Scripts come from `~/.tyci/agents` and `.tyci/agents`. | Reused only as the Lua check runtime. The new runner is a separate package so the old engine can be deleted in v0.6.0 without touching it. |
| `workflowcmd.go` | Cobra command `tyci workflow run <name-or-path>`, trust gate (`internal/trust`, `trust.Decide` at `internal/trust/trust.go:181`) for project-local content. | Unchanged. The same trust rule applies to `.tyci/` content read by v0.3.0 (section 5.9). |
| `interactive.go:103-122`, `tui_mode.go:309-328` | Global `JobNotices` (a `jobs.Notifier`): `Signal()` wakes the chat, `Drain()` returns notice strings that are fed to the model as next messages. | The run-finished notice is pushed with the same mechanism. |
| `completions.go:15` `tyciHomeDir()` | `$HOME/.tyci`. | Reuse for `~/.tyci/...` paths (move to an exported helper if needed). |
| `commands.go:87-108`, `completions.go:22` | Provider catalogs, `model.json` (legacy/custom), `.tyci/model.json`. | Left alone. v0.3.0 config is a NEW file `config.json`; `model.json` is removed in v0.6.0. |
| `internal/agentdefs` | Markdown agent definitions (`~/.tyci/agents/*.md`, embedded builtins). | NOT used for v0.3.0 roles (notes 2 and 5: no throwaway work). |
| `AGENTS.md` | `go build ./...`, `go test ./... -count=1`, `go test -race`, `bin/lint.sh`. Commit scopes: `agent, api, connector, providers, tools, display, session, jobs, mcp, cron, cli, docs, ci`. | Follow these. The plan's `feat(workflow)` / `feat(checks)` titles use scopes not in that list; open question Q4. |

## 4. Design overview

```mermaid
flowchart LR
  U[User in TUI chat] -->|"work on #N"| C[chat tool workflow_start]
  C --> R[Runner - plain Go, no model]
  R -->|check state| S[bash or Lua script]
  R -->|agent state| A[subagent in run worktree]
  R -->|after every transition| J[(state.json)]
  R -->|finished or ask| N[JobNotices]
  N --> U
```

The runner is deterministic Go code. It never calls a model itself. Models run only inside `agent` states.

Proposed package layout (names are suggestions; a junior dev may adjust, but keep "new package, do not grow `internal/workflow`"):

```
internal/flow/            runner, types, validation, state.json   (new)
internal/flow/checks/     embedded builtin check scripts (*.sh)   (new, go:embed)
internal/flow/builtin/    embedded issue-to-merge.json            (new, go:embed)
internal/flowconfig/      ~/.tyci/config.json + .tyci/config.json (new)
internal/worktree/        + AddIssue                              (changed)
tools/                    + workflow_start/status/resume tools    (new file tools/flow_tools.go)
```

## 5. Design

#### 5.1 Workflow JSON format (`tyci.workflow/v1`-lite)

A workflow is a JSON state machine: states and named transitions, nothing more (note 10). No DAG, no expression language, no `${...}`, no foreach, no `shell` step.

```json
{
  "name": "issue-to-merge",
  "start": "check_done",
  "defaults": {"max_visits": 0},
  "states": {
    "check_done": {"check": "checks/issue_done.sh", "on": {"skip": "end", "go": "code", "default": "ask"}},
    "code":       {"agent": "worker", "max_visits": 3, "on": {"done": "review"}},
    "review":     {"agent": "review", "on": {"ACCEPT": "push", "CHANGES": "code"}},
    "push":       {"check": "checks/push.sh", "on": {"ok": "ci", "fail": "ask"}},
    "ci":         {"check": "checks/ci_wait.sh", "max_visits": 3, "timeout_sec": 5400, "on": {"green": "merge", "red": "code", "timeout": "ask", "fail": "ask"}},
    "merge":      {"check": "checks/merge.sh", "on": {"merged": "findings", "behind": "rebase", "protected": "ask", "fail": "merge_decision"}},
    "rebase":     {"check": "checks/rebase.sh", "on": {"ok": "ci", "conflict": "code", "fail": "merge_decision"}},
    "merge_decision": {"agent": "worker", "task": "merge_decision", "on": {"retry": "merge", "code": "code", "ask": "ask"}},
    "findings":   {"agent": "review", "task": "findings_to_issues", "on": {"done": "end", "default": "end"}},
    "ask":        {"ask": "The run needs a human decision.", "on": {"retry": "code", "stop": "end"}},
    "end":        {"end": true}
  }
}
```

**Status of this example (v0.5.0).** This example is the v0.3.0 design. The builtin workflow in `internal/flow/builtin/issue-to-merge.json` differs in two points:

1. The v0.5.0 release removes the role `merge_decision` and its state (#369). A failed `merge` or `rebase` goes to the `fixer` role. The `oracle` role then answers `goto:<state>`, `stop` or `ask`.
2. The `default` routes changed. Most check states send `default` to `fixer`, not to `ask`. The agent states `code`, `review` and `oracle` send `default` to `ask`.

The builtin file has more states than this example, for example `open_pr`, `lock`, `update`, `post_review`, `comments` and `fixer`. The builtin file is the current workflow.

Notes on this example:

- The plan sketch (orchestrator plan, note 10) shows `"end": {}`, `"human"` and exit codes `"0"`/`"1"` for `check_done`. v0.3.0 uses an explicit `"end": true`, a state kind `ask`, and named keys (`skip`/`go`) so reading the file does not need the script. This is a naming detail; the plan's push step is added (plan v4 review notes: "added push.sh"); `max_visits: 3` on `code` and `ci` is explicit (answer 3).
- The `check_done` gate: `skip` means "label missing or author not in team"; the script itself prints `skip` or `go`.

**Top-level fields**

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes | Workflow name. `[a-z0-9-]+`. |
| `start` | string | yes | Name of the first state. Must exist. |
| `defaults.max_visits` | int | no | Default visit limit for states without their own. Default `0` = unlimited (A1). |
| `states` | object | yes | State name to state. |

**State kinds** (exactly one of `check`, `agent`, `ask`, `end` must be present):

| Kind | Fields | Behaviour |
|---|---|---|
| `check` | `check` (script path), optional `timeout_sec`, `on` | Run the script. Key picks the transition (5.3). |
| `agent` | `agent` (role name), optional `task` (task template name), `on` | Run the role through the subagent code in the run worktree. The result key picks the transition (5.4). |
| `ask` | `ask` (message), optional `on` | Pause the run. On `workflow_resume` with answer text A: if `on` has key `A` go there, otherwise stay paused unless `on` has `"*"`. With no `on`, resume ends the run as `done`. In the builtin, `retry` from `ask` returns to `code` and resets all visit counters; `stop` goes to `end`. See 5.6. |
| `end` | `end: true` | Terminal. Run status `done`. |

Common optional field on every non-`end` state: `max_visits` (int, `0` = unlimited). Visits are counted when the runner ENTERS the state. When entering would make the count exceed the limit, the runner goes to the state named `ask` instead (the workflow MUST define a state called `ask` of kind `ask` if any `max_visits` is set; validation checks this) and records `reason: "max_visits:<state>"`. Consequence for the exit criterion: `code` has limit 3, `ci` has limit 3. Red CI forced 3 times means `ci` was entered 3 times; the third red goes `ci -> code`, and entering `code` a 4th time, or `ci` a 4th time, hits the limit and goes to `ask`. The acceptance test must pin this exact count (see 6.7).

**Transition keys.** `on` maps a key (string) to a target state name. Key matching is case-sensitive (`ACCEPT`, `CHANGES`). Reserved key `"default"` is the fallback when the produced key has no entry. If there is no entry and no `default`, the run fails with `error: unknown transition key "<k>" in state "<s>"` (status `failed`).

**Validation at run start** (all errors reported together, run is not created):

1. `name`, `start`, `states` present; `start` exists.
2. Every `on` target exists in `states`.
3. Each state has exactly one kind field.
4. Every `agent` role exists in the loaded config (A30: undefined role is an error, no silent fallback).
5. Every `check` script resolves (5.2) and exists.
6. If any `max_visits` is set, a state named `ask` of kind `ask` exists.
7. At least one `end` state exists. Unreachable states produce a warning only.
8. Worker and review resolving to the same model: warning only (A31).

#### 5.2 Where workflows and checks come from

Lookup order, first hit wins (A4, answer 4):

1. `<repo>/.tyci/workflows/<name>.json` (project; only if the project is trusted, see 5.9).
2. `~/.tyci/workflows/<name>.json`.
3. Builtin, embedded in the binary (`issue-to-merge`).

Check script paths in a workflow are relative: `checks/push.sh` resolves to `<repo>/.tyci/checks/push.sh` first (checks live in the repo as code, answer 4), then `~/.tyci/checks/push.sh`, then the embedded copy with the same relative path. An absolute path is rejected. `..` segments are rejected.

For the dogfooding run, tyci-agent itself commits its own `.tyci/checks/*.sh` and `.tyci/workflows/` only if the team wants to override the builtins; with no files present the embedded defaults are used. Unknown: whether tyci-agent should commit copies in v0.3.0 (open question Q2).

#### 5.3 Check-script contract (the part later SDRs rely on)

A check is an executable decision: "given the world, which named exit do we take?". It is not allowed to ask a model.

**Languages.** `.sh` (run as `bash <script>`; never relies on the executable bit) and `.lua` (sandboxed, see 5.3.7).

**Invocation**

- Working directory: the run worktree (`~/.tyci/worktrees/<repo>/issue-N`). `check_done` runs before the worktree exists in the plan sketch; to keep things simple the runner creates the worktree BEFORE the first state (section 6.3). A run that ends with `check_done` -> `end` has the worktree removed by the runner (cheap), so "no agent started" holds and nothing stays on disk.
- Arguments: none. All input goes through environment variables.
- Stdin: `/dev/null`.
- Environment (the runner sets these on top of a minimal inherited env: `PATH`, `HOME`, `GH_TOKEN`/`GITHUB_TOKEN` if present, `LANG`):

| Variable | Example | Meaning |
|---|---|---|
| `TYCI_REPO` | `crazy-goat/tyci-agent` | `owner/name` of the origin remote |
| `TYCI_ISSUE` | `160` | issue number |
| `TYCI_BRANCH` | `issue-160` | the issue branch |
| `TYCI_DEFAULT_BRANCH` | `main` | default branch of the repo |
| `TYCI_WORKTREE` | `/Users/x/.tyci/worktrees/tyci-agent/issue-160` | same as cwd |
| `TYCI_RUN_DIR` | `/Users/x/.tyci/runs/tyci-agent/20261005-1203-160` | run directory (scripts may write files here) |
| `TYCI_STATE` | `ci` | name of the current state |
| `TYCI_VISIT` | `2` | how many times this state was entered, including now |
| `TYCI_PR` | `171` | PR number; empty until `push.sh` has created/found it |

- Timeout: `timeout_sec` on the state, else config key `check_timeout_sec` (default 1800). On timeout the runner kills the process group (SIGTERM, then SIGKILL after 5 s) and the key is `timeout`.

**Output and key resolution.** stdout is captured (cap 64 KiB; the tail is kept), stderr is captured separately and stored in `state.json`. The transition key is:

1. the last non-empty line of stdout, trimmed, if it is non-empty AND the exit code is 0; otherwise
2. the exit code as a decimal string (`"0"`, `"1"`, ...); a signal/kill/timeout gives `"timeout"` or `"killed"`.

So a script can be written in either style: exit codes only (`on: {"0": "end", "1": "code"}`) or printed keys (`echo green`). Printed keys are preferred for readability. A script that wants the "fail" path prints `fail` and exits 0; a script that crashes (exit non-zero without a key) gives `"1"` etc., which usually has no `on` entry, so the `default` key should route crashes: always add `"default": "ask"` or a `fail` target for scripts that touch the network.

```mermaid
flowchart TD
  X[script finished] --> T{timed out or killed?}
  T -- yes --> K1["key = timeout / killed"]
  T -- no --> E{exit code 0 and last stdout line not empty?}
  E -- yes --> K2["key = last stdout line"]
  E -- no --> K3["key = exit code as string"]
  K1 --> M
  K2 --> M
  K3 --> M{key in on?}
  M -- yes --> G[go to target]
  M -- no --> D{default in on?}
  D -- yes --> G
  D -- no --> F[run failed - unknown key]
```

**Side effects.** Allowed (push, merge are scripts). Scripts must be idempotent where possible because v0.5.0 will re-run the current state after a restart. Document this in each builtin script header.

**Security rules for scripts** (also in 5.9): never print or echo tokens; use `gh`/`git` only; `set -euo pipefail`; quote every variable.

**5.3.7 Lua checks.** A `.lua` check runs in a gopher-lua state built the way `workflow.NewEngine` does (`lua.NewState()`, `tools.RestrictLuaStdlib(L)`, `L.SetContext(ctx)`; no `io`, `os.execute`, `require`). The same environment values are exposed as a global table `env` (`env.TYCI_ISSUE`, ...). The script returns a string (the key) or a number (treated like an exit code). Side effects go only through `tyci.run_tool("bash", {...})`, which applies the tool gate. Minimal v0.3.0 rule: the runner calls `Engine.Run`-like code but does not use sessions. Whether the existing engine can run a standalone check script without changes is **Not verified** (plan v4 review notes); the issue "run check scripts (bash, sandboxed Lua)" has a spike step for it. All v0.3.0 builtin checks are bash, so a Lua failure does not block the milestone (the fallback is: ship bash only and move Lua to an issue in v0.4.0).

#### 5.4 Agent states

An `agent` state runs `agent` (a role from config) with a task.

- Task text: the `task` field names a builtin task template (`merge_decision`, `findings_to_issues`); no `task` means the role's own prompt is the task (`worker`: implement the issue; `review`: review the diff). Templates are plain Go `text/template` strings with fields `.Repo`, `.Issue`, `.Branch`, `.DefaultBranch`, `.Worktree`, `.RunDir`, `.PR`, `.Visit`, `.Reason`. Only these fields; no functions.
- Execution: the runner calls the existing `SubagentTool` code (`tools/subagent.go`) with `ctx = tools.WithWorkdir(ctx, worktreeDir)` and `Isolation` empty, `Model` from the role, system prompt = role `prompt`. See 6.5 for the exact change.
- Issue text and gate: the issue title/body/comments are put in the worker's task by the runner, AFTER `check_done` passed. Comments from authors without write access are filtered out (5.9).
- The agent produces the transition key as follows:

| State | Key rule |
|---|---|
| `code` (worker) | Key is always `done` when the subagent finished without error. Agent error gives key `error`; if `on` has no `error`, falls to `default`, else the run fails. |
| `review` | Reviewer writes `review.md` in the run dir (`$TYCI_RUN_DIR/review.md`, NOT in the worktree, so it is never committed). The runner reads the FIRST LINE, trims it, and the key is `ACCEPT` or `CHANGES`. Anything else (missing file, other text) counts as `CHANGES` with a warning in `state.json`; this is the safe side. The path of the diff to review is in the task. |
| `merge_decision` | The agent's final answer must be exactly one word: `retry`, `code` or `ask`. Parse: trim, lowercase, first word. Anything else gives `ask`. |
| `findings` | Key `done` on success. Failure gives `error` and the run goes `default` (set to `end` in the builtin so a failing findings step never blocks a merged PR). |

- The reviewer is a fresh session: new subagent call, no inherited history (`inherit_history` false). The review prompt forbids edits (it may write only `review.md`, in the run dir). After the review state the runner checks `git status --porcelain` in the worktree; if it changed, the verdict is forced to `CHANGES` with a warning.
- Coder and reviewer must be different sessions. The runner stores both session ids in `state.json`.
- Each agent prompt contains the "1-2 sentence note before tool use" rule (note 15).

#### 5.5 Config: `~/.tyci/config.json` and `.tyci/config.json`

Minimal. Project file wins per key; role entries are merged by role name (project role replaces the global role completely, no deep merge).

```json
{
  "models": {
    "sonnet": "anthropic://claude-sonnet-5@$ANTHROPIC_API_KEY@api.anthropic.com",
    "opus":   "anthropic://claude-opus-5@$ANTHROPIC_API_KEY@api.anthropic.com"
  },
  "default_model": "sonnet",
  "roles": {
    "worker":         {"model": "sonnet", "prompt": "You implement one GitHub issue ..."},
    "review":         {"model": "opus",   "prompt": "You review a diff ..."},
    "merge_decision": {"model": "sonnet", "prompt": "..."}
  },
  "check_timeout_sec": 1800
}
```

(The URI format is the existing `tyciconfig.ProviderURI` from `internal/tyciconfig/uri.go`; example model names are illustrative.)

Go sketch:

```go
package flowconfig

type Config struct {
    Models          map[string]string `json:"models"`          // alias -> provider URI
    DefaultModel    string            `json:"default_model"`   // alias; used when a role has no model
    Roles           map[string]Role   `json:"roles"`
    CheckTimeoutSec int               `json:"check_timeout_sec"` // 0 -> 1800
}

type Role struct {
    Model  string `json:"model"`  // alias from Models; empty -> DefaultModel
    Prompt string `json:"prompt"` // system prompt; may be "@file.md" relative to the config file
}

func Load(home, projectDir string, trusted bool) (*Config, error)
func (c *Config) Role(name string) (Role, error)       // error if undefined (A30)
func (c *Config) ResolveModel(r Role) (string, error)  // URI for the subagent
```

Rules: every unknown JSON key is an error (typos must not pass silently); there are no comment keys. A role whose `model` is not in `models` is an error. No `effort`, no fallbacks, no permissions (v0.5.0/v0.8.0). The three default prompts live in `internal/flowconfig/prompts/*.md` and are embedded with `go:embed`, so that a fresh install with only `models` works; `config.json` roles override them.

#### 5.6 Run lifecycle and state diagram

Run states: `running`, `paused` (in an `ask` state, waiting for the user), `done`, `failed`.

```mermaid
stateDiagram-v2
  [*] --> running: workflow_start (validated, worktree created)
  running --> running: transition
  running --> paused: enter ask state or max_visits exceeded
  paused --> running: workflow_resume
  running --> done: enter end state
  running --> failed: script error / unknown key / agent crash / cancelled
  done --> [*]
  failed --> [*]
```

Workflow graph of the builtin `issue-to-merge`:

```mermaid
stateDiagram-v2
  [*] --> check_done
  check_done --> end: skip
  check_done --> code: go
  check_done --> ask: default
  code --> review: done
  review --> code: CHANGES
  review --> push: ACCEPT
  push --> ci: ok
  push --> ask: fail
  ci --> merge: green
  ci --> code: red
  ci --> ask: timeout or fail
  merge --> findings: merged
  merge --> rebase: behind
  merge --> ask: protected
  merge --> merge_decision: fail
  rebase --> ci: ok
  rebase --> code: conflict
  rebase --> merge_decision: fail
  merge_decision --> merge: retry
  merge_decision --> code: code
  merge_decision --> ask: ask
  findings --> end: done or default
  ask --> code: retry
  ask --> end: stop
  end --> [*]
```

Sequence of one happy-path run:

```mermaid
sequenceDiagram
  participant U as User
  participant Chat as Chat model
  participant R as Runner
  participant S as Scripts
  participant W as worker subagent
  participant V as review subagent
  U->>Chat: work on #160
  Chat->>R: workflow_start(issue=160)
  R->>R: load config, validate, create worktree + run dir
  R->>S: check_done (issue_done.sh)
  S-->>R: go
  R->>W: code
  W-->>R: done
  R->>V: review (fresh session)
  V-->>R: review.md first line ACCEPT
  R->>S: push.sh
  S-->>R: ok
  R->>S: ci_wait.sh
  S-->>R: green
  R->>S: merge.sh
  S-->>R: merged
  R->>W: findings_to_issues (review role)
  R-->>Chat: JobNotices: run done, PR url
  Chat-->>U: summary
```

The runner is a goroutine started by `workflow_start`; the tool returns immediately with the run id (the tool result is NOT the run result). It uses a context that is cancelled by `SIGINT`/TUI quit; on cancel the run is written as `failed` with `reason: cancelled`. (Resume of such a run is v0.5.0.)

#### 5.7 `state.json`

Path: `~/.tyci/runs/<repo>/<run>/state.json` (`<repo>` = repo name, `<run>` = `YYYYMMDD-HHMMSS-<issue>`). Written after EVERY transition by writing a temp file in the same directory and `os.Rename` (atomic). File mode 0600, dir 0700.

```json
{
  "version": 1,
  "run": "20261005-120301-160",
  "workflow": "issue-to-merge",
  "repo": "crazy-goat/tyci-agent",
  "issue": 160,
  "branch": "issue-160",
  "worktree": "/Users/x/.tyci/worktrees/tyci-agent/issue-160",
  "status": "paused",
  "current": "ask",
  "ask": {"message": "ci was red 3 times", "reason": "max_visits:ci"},
  "pr": 171,
  "started_at": "2026-10-05T12:03:01Z",
  "updated_at": "2026-10-05T12:41:09Z",
  "visits": {"check_done": 1, "code": 3, "review": 3, "push": 1, "ci": 3},
  "history": [
    {"seq": 1, "state": "check_done", "kind": "check", "key": "go",
     "to": "code", "started_at": "...", "ended_at": "...", "exit": 0},
    {"seq": 2, "state": "code", "kind": "agent", "role": "worker", "session": "s-abc",
     "key": "done", "to": "review", "started_at": "...", "ended_at": "..."},
    {"seq": 6, "state": "ci", "kind": "check", "key": "red", "to": "code",
     "exit": 0, "stderr_tail": "...", "warnings": []}
  ]
}
```

Go sketch:

```go
type RunState struct {
    Version   int            `json:"version"`
    Run       string         `json:"run"`
    Workflow  string         `json:"workflow"`
    Repo      string         `json:"repo"`
    Issue     int            `json:"issue"`
    Branch    string         `json:"branch"`
    Worktree  string         `json:"worktree"`
    Status    string         `json:"status"`  // running|paused|done|failed
    Current   string         `json:"current"`
    Ask       *Ask           `json:"ask,omitempty"`
    PR        int            `json:"pr,omitempty"`
    StartedAt time.Time      `json:"started_at"`
    UpdatedAt time.Time      `json:"updated_at"`
    Visits    map[string]int `json:"visits"`
    History   []Step         `json:"history"`
}
type Step struct {
    Seq        int       `json:"seq"`
    State      string    `json:"state"`
    Kind       string    `json:"kind"` // check|agent|ask|end
    Role       string    `json:"role,omitempty"`
    Session    string    `json:"session,omitempty"`
    Key        string    `json:"key"`
    To         string    `json:"to"`
    Exit       *int      `json:"exit,omitempty"`
    StderrTail string    `json:"stderr_tail,omitempty"` // 2 KiB cap, secrets-looking tokens masked
    Warnings   []string  `json:"warnings,omitempty"`
    StartedAt  time.Time `json:"started_at"`
    EndedAt    time.Time `json:"ended_at"`
}
```

Write order per transition: (1) append `Step`, update `visits`, `current`; (2) write the file; (3) only then start the next state. A state entry (before the state ran) is also written once with `status: running` and `current` set, so a crash leaves the file showing where it died. The `version` field is there so v0.5.0 resume can evolve the format. `PR` is filled by `push.sh` output: `push.sh` writes `$TYCI_RUN_DIR/pr` (a file with the number); the runner reads it after every check state if the file exists (simple, no extra protocol).

#### 5.8 Error handling

| Situation | Behaviour |
|---|---|
| Invalid workflow / undefined role / missing script | `workflow_start` returns an error listing all problems; no run dir, no worktree. |
| Worktree exists already for the issue | Error; do not reuse (stale state). User removes it (runbook). One run per issue: a second `workflow_start` for the same issue while a run is `running`/`paused` is refused. |
| Script cannot start (no bash) | Key `127`-like exit; goes through normal key rules. |
| Unknown transition key | Run `failed`, reason in `state.json`. |
| Agent state error (provider error, subagent error) | Key `error` (see 5.4). |
| `max_visits` exceeded | Go to `ask` with reason. |
| tyci process dies | Run stays `running` in `state.json`; no resume in v0.3.0 (v0.5.0). Runbook tells how to clean up. |
| Panic in a runner goroutine | Recover, mark `failed`, notify chat. |

#### 5.9 Security notes

- **Gate is in the script, not in a prompt.** `issue_done.sh` prints `skip` unless the issue has label `accepted` AND its author has `write` or `admin` permission (`gh api repos/{o}/{r}/collaborators/{user}/permission --jq .permission`). Agents never see the text of an issue that fails the gate; the runner fetches issue text only after `go`.
- Comments given to agents come only from users with write/admin permission; the filter is done by a Go helper in the runner (`gh api` per distinct commenter, cached per run).
- **Push and merge only via scripts**: `git push origin refs/heads/$TYCI_BRANCH:refs/heads/$TYCI_BRANCH`, abort if `$TYCI_BRANCH` equals the default branch. Merge: `gh pr merge N --squash --delete-branch --match-head-commit <local HEAD>` only when `ci-ok` is green.
- **Self-modification stop (answer 2):** `merge.sh` checks `git diff --name-only origin/$TYCI_DEFAULT_BRANCH...HEAD`. If any path is under `.github/**`, `.tyci/**` or is a check script, it prints `protected` and exits 0 without merging; the builtin maps `protected` to `ask`.
- Project-local `.tyci/workflows`, `.tyci/checks`, `.tyci/config.json` run code on the user's machine, so they are read only if the project is trusted (`internal/trust.Decide`, the same gate `.tyci/tools` uses). For an untrusted project only global and embedded content is used.
- Check env is minimal (5.3). Agent subprocess env is whatever the existing subagent uses.
- `state.json` stderr tails are capped, and strings matching `ghp_`, `github_pat_`, `sk-`, `Bearer ` are masked. Full redaction/retention is v0.5.0.
- The loop runs from an installed binary, never from a worktree that the binary is editing (answer 1).

#### 5.10 Config keys and defaults (summary)

| Key / flag | Default | Where |
|---|---|---|
| `default_model` | none (error if a role has no model either) | config.json |
| `roles.<name>.model`, `.prompt` | embedded prompts for `worker`, `review`, `merge_decision` | config.json |
| `check_timeout_sec` | 1800 | config.json |
| `state.timeout_sec` | inherits `check_timeout_sec` | workflow JSON |
| `state.max_visits` | 0 (unlimited); builtin sets 3 on `code` and `ci` | workflow JSON |
| accept label | `accepted` (A66; env `TYCI_ACCEPT_LABEL` read by `issue_done.sh`) | script |
| worktree root | `~/.tyci/worktrees/<repo>/issue-N` | fixed |
| run root | `~/.tyci/runs/<repo>/<run>/` | fixed |

## 6. Implementation plan

Order: 6.1, 6.2, 6.3 can go in parallel; 6.4 needs 6.3; 6.5-6.7 need 6.3 (6.5 also needs 6.1-6.2); 6.8 needs 6.3; checks 6.9-6.13 are independent of Go code; 6.14 and 6.15 need 6.5; 6.16 needs 6.9-6.15; 6.17 needs 6.16; 6.18 needs all; 6.19 last. Every issue: one PR, tests included, `bin/lint.sh` and `go test ./... -count=1` green.

Test naming: `TestXxx_Yyy` in the package of the code. Tests that need `git` create a temp repo with `git init` and a bare "origin" in `t.TempDir()`. Tests that need `gh` use a stub `gh` script on `PATH` (see 7).

### 6.1 feat(config): load models, default_model and roles (model, prompt) from ~/.tyci/config.json and .tyci/config.json

Files: create `internal/flowconfig/config.go`, `config_test.go`.

Tasks:
1. Define `Config`, `Role` (5.5).
2. `Load(home, projectDir, trusted)` reads `<home>/.tyci/config.json`, then `<projectDir>/.tyci/config.json` only if `trusted`. Missing file is not an error. Use `json.Decoder` with `DisallowUnknownFields`; no comment keys, every unknown key is an error.
3. Merge: project scalar wins when non-zero; `models` merged per key; `roles` replaced per role name.
4. `Role(name)` returns `fmt.Errorf("role %q is not defined", name)`; `ResolveModel` falls back to `DefaultModel`, errors on unknown alias.
5. Embedded default prompts for the three roles: `internal/flowconfig/prompts/*.md` via `go:embed` (the files are written in 6.14).

Tests:
- `TestLoad_MissingFilesIsEmptyConfig`
- `TestLoad_ProjectRoleReplacesGlobalRole`
- `TestLoad_UntrustedIgnoresProjectFile`
- `TestLoad_UnknownKeyIsError`
- `TestRole_Undefined` asserts the error text contains the role name.
- `TestResolveModel_FallsBackToDefault` and `TestResolveModel_UnknownAlias`.

Acceptance:
- [ ] Global and project files merge as described.
- [ ] Undefined role and unknown model alias are errors.
- [ ] Untrusted project file is not read.
- [ ] No change to `model.json` handling.

### 6.2 feat(worktree): create issue worktrees under ~/.tyci/worktrees/<repo>/issue-N from origin/<default>

Files: change `internal/worktree/worktree.go` (add function), `internal/worktree/worktree_test.go` (create; there is no test file today).

Sketch:

```go
// AddIssue creates ~/.tyci/worktrees/<repoName>/issue-<n> on branch issue-<n>
// from origin/<defaultBranch>. It fails if the directory or the branch exists.
func AddIssue(ctx context.Context, repo string, issue int, defaultBranch string) (*Worktree, error)
```

Tasks:
1. `root := Root(ctx, repo)`; `git fetch origin <defaultBranch>` (timeout `gitTimeout`).
2. Target `filepath.Join(home, ".tyci", "worktrees", filepath.Base(root), fmt.Sprintf("issue-%d", n))`; `os.MkdirAll` the PARENT only (git creates the leaf).
3. `git worktree add -b issue-N <target> origin/<default>`; set `BaseCommit` from `rev-parse origin/<default>`.
4. The `home` comes from a parameter (default `os.UserHomeDir()`), so tests can pass `t.TempDir()`.
5. `Remove` already works (`worktree remove --force` + `branch -D`). Its last line removes `filepath.Dir(w.Dir)`; that would delete the shared `<repo>` directory under `~/.tyci/worktrees`. Add a field `keepParent bool` (set by `AddIssue`) so it removes only the leaf.

Tests:
- `TestAddIssue_BranchesFromOrigin`: origin has commit X, local HEAD is a different commit Y; worktree HEAD equals X.
- `TestAddIssue_LocationUnderHome`: path equals `<home>/.tyci/worktrees/<repo>/issue-7`.
- `TestAddIssue_ExistingDirFails`.
- `TestRemove_IssueWorktreeKeepsParent`.

Acceptance:
- [ ] Worktree is at the fixed path, branch `issue-N`, based on `origin/<default>` (not HEAD).
- [ ] Second call for the same issue fails with a clear message.
- [ ] `Remove` does not delete sibling worktrees.
- [ ] Existing `Add` behaviour and callers unchanged.

### 6.3 feat(workflow): JSON state-machine runner with check, agent and end states and named transitions

Files: create `internal/flow/types.go` (workflow + state types), `internal/flow/load.go` (parse, lookup, embed), `internal/flow/validate.go`, `internal/flow/runner.go`, `internal/flow/runner_test.go`, `validate_test.go`.

Types:

```go
type Workflow struct {
    Name     string           `json:"name"`
    Start    string           `json:"start"`
    Defaults Defaults         `json:"defaults"`
    States   map[string]State `json:"states"`
}
type Defaults struct{ MaxVisits int `json:"max_visits"` }
type State struct {
    Check      string            `json:"check,omitempty"`
    Agent      string            `json:"agent,omitempty"`
    Task       string            `json:"task,omitempty"`
    Ask        string            `json:"ask,omitempty"`
    End        bool              `json:"end,omitempty"`
    On         map[string]string `json:"on,omitempty"`
    MaxVisits  int               `json:"max_visits,omitempty"`
    TimeoutSec int               `json:"timeout_sec,omitempty"`
}
```

Runner skeleton (dependencies are interfaces so tests use fakes):

```go
type CheckRunner interface{ Run(ctx context.Context, s State, env []string, dir string) (key string, res CheckResult, err error) }
type AgentRunner interface{ Run(ctx context.Context, role, task string, rc RunContext) (key string, sessionID string, err error) }

type Runner struct {
    WF     *Workflow
    Checks CheckRunner
    Agents AgentRunner
    Store  *Store     // state.json writer
    Notify func(string)
}

func (r *Runner) Run(ctx context.Context, st *RunState) error {
    for {
        s := r.WF.States[st.Current]
        switch {
        case s.End:        return r.finish(st, "done")
        case s.Ask != "":  return r.pause(st, s.Ask, "")
        }
        if r.exceeds(st, st.Current, s) { st.Current = "ask"; /* pause with reason */ ... }
        st.Visits[st.Current]++
        // run check or agent, get key
        // next := s.On[key] or s.On["default"] or fail
        // append Step, set st.Current = next, r.Store.Save(st)
    }
}
```

Tasks:
1. Types and `Parse([]byte) (*Workflow, error)` using `DisallowUnknownFields`.
2. `Validate(wf, cfg, resolveCheck func(string) (string, error)) []error` implementing the 8 rules of 5.1 (rules 4 and 5 also covered by 6.8, put the code there; here only structural rules 1, 2, 3, 6, 7).
3. Runner loop above; counters; transitions; `default` key; unknown key fails the run.
4. `max_visits` accounting as in 5.1 (visits incremented on entry; check `>` limit; effective limit = state value, else `defaults.max_visits`, 0 unlimited).
5. `pause` stores `Ask` and returns `ErrPaused`; `Resume(ctx, st, answer)` re-enters the loop (see 6.7).
6. When a run ends in `end` and its history ends with `check_done` -> `end`, the runner removes the worktree (one rule; no agent was started).

Tests:
- `TestParse_UnknownFieldIsError`
- `TestValidate_MissingStart`, `_UnknownTarget`, `_TwoKindsInOneState`, `_NoEndState`, `_MaxVisitsNeedsAskState`
- `TestRunner_HappyPath_VisitsEveryStateInOrder` (fake checks and agents return scripted keys; asserts the order of `history`).
- `TestRunner_DefaultKeyFallback`, `TestRunner_UnknownKeyFailsRun`.
- `TestRunner_ReviewChangesLoopsToCode`.

Acceptance:
- [ ] The builtin workflow (6.16) runs to `end` with fakes.
- [ ] No model call anywhere in `internal/flow` except through `AgentRunner`.
- [ ] Unknown keys and unknown targets are errors, never silent.

### 6.4 feat(workflow): run check scripts (bash, sandboxed Lua) with exit-code or printed-key transitions

Files: create `internal/flow/check.go`, `check_lua.go`, `check_test.go`.

Tasks:
1. `ExecChecker` implementing `CheckRunner`: resolve path (5.2), build `exec.CommandContext(ctx, "bash", path)`, `cmd.Dir = worktree`, minimal env (5.3), `Setpgid: true` (unix only; the project is unix-only), `cmd.Cancel` kills the group; `cmd.WaitDelay = 5*time.Second`.
2. Capture stdout through a tail buffer (64 KiB) and stderr (2 KiB tail kept for `state.json`).
3. Key rules exactly as the diagram in 5.3.
4. Timeout: `context.WithTimeout`. Timeout gives key `timeout`.
5. Lua: spike first (30 minutes of the issue): build a state like `workflow.NewEngine` does, expose `env`, `DoFile`, read the return value. If `tyci.run_tool` needs a registered tool runner not available outside the CLI, stop and document in the PR; keep `.lua` rejected by validation with a clear error "lua checks are not supported yet" (open question Q1). Do not copy the 800-line engine.

Tests (scripts written to `t.TempDir()` in the test):
- `TestExecChecker_PrintedKey`: script `echo "green"` gives key `green`.
- `TestExecChecker_LastNonEmptyLine`: `echo a; echo b; echo` gives `b`.
- `TestExecChecker_ExitCodeKey`: `exit 3` gives `"3"`.
- `TestExecChecker_NonZeroExitIgnoresPrintedKey`: `echo green; exit 1` gives `"1"`.
- `TestExecChecker_Timeout`: `sleep 30` with `timeout_sec: 1` gives `timeout` within 8 s and no leftover process (check with `kill -0` on a pid the script wrote).
- `TestExecChecker_EnvAndCwd`: script prints `$TYCI_ISSUE` and `$PWD`.
- `TestExecChecker_EnvIsMinimal`: a variable set in the test process (`SECRET_X`) is not visible.
- `TestResolveCheck_RejectsAbsoluteAndDotDot`.
- Lua (only if the spike succeeds): `TestLuaChecker_ReturnsKey`, `TestLuaChecker_NoIoOrExecute`.

Acceptance:
- [ ] The contract in 5.3 holds, each bullet has a test.
- [ ] Timeout kills the whole process group.
- [ ] Lua either works sandboxed with tests or is explicitly rejected at validation with a documented reason.

### 6.5 feat(workflow): agent state runs a role through the existing subagent code in the run worktree

Files: create `internal/flow/agent.go`, `agent_test.go`; possibly change `tools/subagent.go`.

Tasks:
1. `SubagentRunner` implementing `AgentRunner`. Build the ctx with `tools.WithWorkdir(ctx, st.Worktree)`.
2. Find the smallest entry into the existing code: `SubagentTool.Run` takes JSON args (`task`, `agent`, `model`, `max_iterations`, ...). Call it with `{"task": <text>, "model": <resolved URI>}` and system prompt from the role. The system prompt path today is `agent` (md definition) via `def.SystemPrompt`, passed to `SubAgentRunner.RunTaskWithSystem` (interface at `tools/tool.go:118`, call at `tools/subagent.go:1559`). Smallest change: add an unexported-from-JSON option, set only by Go callers, `systemPrompt string` on `subagentTask` (like `toolsOverride`, which is "never populated from JSON", `:293`), and an exported constructor `tools.RunSubagentTask(ctx, TaskSpec)` that fills it. Do NOT add any JSON-visible field: models must not be able to point a subagent at an arbitrary directory or prompt.
3. Confirm with a test that a child run with `WithWorkdir` on the parent ctx and no `Isolation` resolves relative paths in that dir (this is the "Not verified" point).
4. Map the result to a key (5.4). Review key reading lives in 6.14's role code or here: `readVerdict(runDir)`.
5. Return the session id for `state.json`.
6. `fetchIssueContext(ctx, repo, issue)`: after `check_done` passed, fetch title, body and comments with `gh`, drop comments from users without write/admin permission (`gh api` per distinct commenter, cached per run), and return the text put in the worker task (5.9).

Note: if the PR for this issue grows too big, split the `tools` change (run a subagent task in a given directory from Go) into its own issue `feat(tools): run a subagent task in a given directory from Go` and make 6.5 depend on it. Today `subagent` builds its own worktree only when `isolation=worktree` (`tools/subagent.go:1418`) and sets `WithWorkdir` (`:1550`) only then.

Tests:
- `TestSubagentRunner_UsesRunWorktree`: fake runner (the existing `SubAgentRunner` interface, defined at `tools/tool.go:118`) records `Workdir(ctx)`; asserts it equals the worktree dir and that no new worktree was created.
- `TestSubagentRunner_ErrorGivesErrorKey`.
- `TestFetchIssueContext_DropsCommentsFromNonWriteUsers`: stub `gh` returns comments from a write user and a read user; only the write user's comment is in the result.
- `TestSubagentRunner_NoJSONFieldForWorkdir`: unmarshal `{"workdir":"/etc"}` into `subagentTask`; asserts the field does not exist (reflect on struct tags).
- `TestVerdict_AcceptChangesAndGarbage`: `ACCEPT\n...`, `CHANGES`, empty file, missing file, `accept` lowercase (decide: case-sensitive, so lowercase gives CHANGES with warning).

Acceptance:
- [ ] Worker and review run in the run worktree, not in a temp worktree.
- [ ] Review is a fresh session with a different session id than the worker.
- [ ] No new model-visible parameter.

### 6.6 feat(workflow): write state.json per transition under ~/.tyci/runs/<repo>/<run>

Files: create `internal/flow/store.go`, `store_test.go`.

Tasks: `Store{Dir string}`; `Save(st *RunState) error` atomic temp+rename, mode 0600/0700; `NewRunID(issue int, now time.Time)`; `Load(dir)` (used by status; resume is v0.5.0). `UpdatedAt` set in `Save`. Mask token-looking strings in `StderrTail` before saving.

Tests:
- `TestStore_SaveIsAtomic`: write, then read file, valid JSON; no `.tmp` left.
- `TestStore_PermissionBits` (0600 file).
- `TestStore_MasksTokens`: `ghp_aaaa...` becomes `***`.
- `TestRunner_WritesStateAfterEveryTransition`: fake store counts saves = transitions + 1 (entry write).

Acceptance:
- [ ] After each transition the file on disk shows the new `current` and the appended step.
- [ ] A reader never sees a partial file.

### 6.7 feat(workflow): max_visits per state and an ask state that pauses the run

Files: change `internal/flow/runner.go`; tests in `runner_test.go`.

Tasks:
1. Limit logic (5.1). The effective limit is `state.MaxVisits` or `defaults.max_visits`.
2. `ask` state: status `paused`, `Ask.Message`, `Ask.Reason`; runner returns; the goroutine ends; a `Notify("run X paused: message")` call.
3. `Resume(ctx, st, answer)`: only valid when `paused`. Behaviour per 5.1: look up `on[answer]`, then `on["*"]`. For the `ask` state generated by a limit, the builtin has `"ask": {"ask": "...", "on": {"retry": "code", "stop": "end"}}`: `retry` goes to `code` and resets all visit counters; `stop` ends. `Ask.Reason` keeps the name of the state that hit the limit. The answer is also stored in `history`.
4. Free text answers that match no key leave the run paused and return an error that lists the allowed keys.

Tests:
- `TestRunner_MaxVisitsGoesToAsk`: state `code` limit 2, fake review always CHANGES; assert run paused, reason `max_visits:code`, `visits.code == 2`.
- `TestRunner_RedCIThreeTimesEndsInAsk` (the exit criterion): fake `ci_wait` always `red`, builtin workflow; assert `status == paused`, `reason == "max_visits:code"`, `visits.ci == 3`, `visits.code == 3`, no `merge` state in history, merge checker fake never called. The limit of `code` is shared by the CHANGES loop and the red-CI loop.
- `TestResume_UnknownAnswerKeepsPaused`, `TestResume_RetryResetsCounter`, `TestResume_NotPausedIsError`.

Acceptance:
- [ ] Red CI forced 3 times ends in `ask`, never in a merge (test above).
- [ ] Resume continues from state.json-consistent state.

### 6.8 feat(workflow): fail run start on an undefined role or an unknown target state

Files: change `internal/flow/validate.go`; tests in `validate_test.go`.

Tasks: rules 4, 5, 8 of 5.1 using `flowconfig.Config` and `resolveCheck`. Return all errors joined (`errors.Join`). Warning (rule 8) goes into the returned `[]string` warnings, printed by `workflow_start`.

Tests:
- `TestValidate_UndefinedRole` (error text names role and state).
- `TestValidate_UnknownTargetState`.
- `TestValidate_MissingCheckScript`.
- `TestValidate_SameModelWarnsOnly`.
- `TestStart_InvalidWorkflowCreatesNothing`: no run dir, no worktree.

Acceptance:
- [ ] All problems are listed in one error.
- [ ] Nothing is created on disk when validation fails.

### 6.9 feat(checks): issue_done.sh with accepted-label and author write-permission gate

Files: create `internal/flow/checks/issue_done.sh` (+ test `checks_test.go` shared by all check scripts).

Behaviour: reads `TYCI_REPO`, `TYCI_ISSUE`. Steps:
1. `gh issue view "$TYCI_ISSUE" -R "$TYCI_REPO" --json state,labels,author` (author login).
2. Not open, or label `${TYCI_ACCEPT_LABEL:-accepted}` missing: print `skip`.
3. `gh api "repos/$TYCI_REPO/collaborators/$author/permission" --jq .permission`; `admin` or `write`: print `go`; anything else (including API error 404): print `skip`.
4. A real `gh` failure (network/auth) exits non-zero without a key, so the builtin `default` route sends the run to `ask`. Do not print `skip` on API errors other than 404, because a wrong skip silently drops work.

Tests (stub `gh` on PATH, driven by env vars the stub reads):
- `TestIssueDone_NoLabelSkips`, `TestIssueDone_ReadPermissionSkips`, `TestIssueDone_WriteAndLabelGoes`, `TestIssueDone_AdminGoes`, `TestIssueDone_ClosedSkips`, `TestIssueDone_GhFailureExitsNonZero`.
- Assert the stub log shows the permission API was never called when the label is missing.

Acceptance:
- [ ] Unlabelled issue and non-member author both give `skip`.
- [ ] Script is shellcheck-clean (`bin/lint.sh` runs shellcheck; confirm it covers the new directory, else extend its file list).

### 6.10 feat(checks): push.sh pushes only the issue branch with an explicit ref

Behaviour: refuse if `$TYCI_BRANCH` is empty or equals `$TYCI_DEFAULT_BRANCH` (print `fail`, stderr message). `git push origin "refs/heads/$TYCI_BRANCH:refs/heads/$TYCI_BRANCH"` (no `--force`; a rejected push prints `fail`). Then create the PR if none exists: `gh pr list --head "$TYCI_BRANCH" --json number --jq '.[0].number'`; else `gh pr create --fill --base "$TYCI_DEFAULT_BRANCH" --head "$TYCI_BRANCH"` (title from the first commit; body `Closes #N`). Write the number to `$TYCI_RUN_DIR/pr`. Print `ok`. Idempotent: pushing twice is fine.

Tests: temp repo with a bare origin: `TestPush_PushesExplicitRef` (origin has the branch), `TestPush_RefusesDefaultBranch` (prints `fail`, origin untouched), `TestPush_NeverForce` (script text contains no `--force`/`+refs`; plus behavior test with a diverged remote branch prints `fail`), `TestPush_WritesPRFile` (stub `gh`).

Acceptance:
- [ ] Only `refs/heads/<b>:refs/heads/<b>` is pushed; default branch is impossible.
- [ ] PR number is in `$TYCI_RUN_DIR/pr`.

### 6.11 feat(checks): ci_wait.sh waits for ci-ok and prints green or red

Behaviour: poll `gh pr checks "$TYCI_PR" --json name,state,bucket` (or `gh api` check-runs of the head SHA) every 20 s (env `TYCI_CI_POLL_SEC`, tests set 0) until the check named `ci-ok` is conclusive: `pass` gives `green`; `fail`/`cancel` gives `red`. Pending forever is bounded by the state timeout (then key `timeout`, mapped to `ask` in the builtin). If `ci-ok` does not appear within `TYCI_CI_APPEAR_SEC` (default 300), print `fail` (a check that never appeared is not a code problem). Builtin maps `fail` to `ask`.

Tests with a stub `gh` returning a scripted sequence: `TestCIWait_PendingThenPass`, `TestCIWait_Fail`, `TestCIWait_Cancelled`, `TestCIWait_CheckNeverAppears` (poll 0, appear-timeout env 1 s).

Acceptance:
- [ ] Prints exactly `green` or `red` as the last line on success paths.
- [ ] Only the `ci-ok` check decides (other failing non-required checks do not).

### 6.12 feat(checks): merge.sh squash merge with match-head-commit, prints merged, behind or fail

Behaviour: first the protected-path check (5.9): changed files under `.github/`, `.tyci/` or the checks directory print `protected` and exit 0. Then `gh pr merge "$TYCI_PR" --squash --delete-branch --match-head-commit "$(git rev-parse HEAD)"`. Success: `merged`. If the PR is "not up to date" (strict ruleset; detect via `gh pr view --json mergeStateStatus` equal `BEHIND`, checked BEFORE merging): `behind`. Any other failure: `fail`. Never merges unless `gh pr checks` shows `ci-ok` pass (re-check, belt and braces).

Tests (stub gh): `TestMerge_Merged` (stub log contains `--squash --delete-branch --match-head-commit <sha>`), `TestMerge_BehindPrintsBehindWithoutMerging`, `TestMerge_CiNotGreenFails`, `TestMerge_ProtectedPath` (one test per prefix), `TestMerge_HeadMismatchFails`.

Acceptance:
- [ ] The three flags are always present.
- [ ] Never merges on non-green `ci-ok`.
- [ ] Protected paths stop before merge (answer 2).

### 6.13 feat(checks): rebase.sh merges origin/<default> into the branch, prints ok, conflict or fail

Behaviour (named rebase but it MERGES, because history is squash-merged and `gh pr update-branch` fails for workflow PRs; see CLAUDE.md gotchas): `git fetch origin "$TYCI_DEFAULT_BRANCH"`, `git merge --no-edit "origin/$TYCI_DEFAULT_BRANCH"`. Clean: run `push.sh` logic (call `push.sh`, do not duplicate) and print `ok`. Conflict: `git merge --abort`, print `conflict`. Other error: `fail`.

Tests (temp repos): `TestRebase_CleanMergePushes`, `TestRebase_ConflictAborts` (worktree is clean afterwards, no merge in progress), `TestRebase_FetchFailureFails`.

Acceptance:
- [ ] A conflict leaves the worktree clean.
- [ ] A clean merge is pushed through `push.sh`'s rules (explicit ref).

### 6.14 feat(roles): worker, review (verdict in review.md) and merge_decision prompts, with the 1-2 sentence note before tool use

Files: `internal/flowconfig/prompts/worker.md`, `review.md`, `merge_decision.md` (embedded), tests in `flowconfig`.

Prompt contents (short, imperative):
- worker: implement exactly the issue; read `AGENTS.md` and `docs/workflow.md` first; commit on the current branch, do NOT push; write `findings.md` (gitignored; check `.gitignore`, add the entry if missing) with problems seen outside scope; before tool use write 1-2 sentences (note 15).
- review: read-only; review `git diff origin/<default>...HEAD`; write `review.md` into `$TYCI_RUN_DIR`; first line exactly `ACCEPT` or `CHANGES`; then findings list.
- merge_decision: given the failed merge/rebase output, answer one word: `retry` (transient), `code` (needs code change), `ask` (human).

Tests: `TestPrompts_Embedded` (non-empty), `TestPrompts_ReviewMentionsVerdictFormat` (contains `ACCEPT` and `CHANGES`), `TestPrompts_WorkerForbidsPush` (contains "do not push"), `TestPrompts_AllRequireProgressNote`.

Acceptance:
- [ ] Three prompts embedded; config can override each.
- [ ] Verdict format matches what `readVerdict` (6.5) parses.

### 6.15 feat(workflow): findings_to_issues task: duplicate search, comment or new issue without milestone

Files: `internal/flow/tasks/findings_to_issues.md` (embedded task template).

The task (run by role `review` in state `findings`): read `findings.md` from the worktree and `review.md`; for each finding: `gh issue list -R <repo> --search "<keywords>" --state all`; if a similar issue exists, `gh issue comment` on it; otherwise `gh issue create` (English title/body) WITHOUT milestone and WITHOUT the `accepted` label (A15). No findings: say so and finish. Output one line `done`. Findings never get `accepted`.

Tests: template renders with all fields (`TestTasks_Render`); a prompt-content test that the text forbids `--milestone` and `--label accepted` (`TestFindingsTask_ForbidsMilestoneAndAccepted`). Behaviour with a real model is manual (section 7).

Acceptance:
- [ ] Task text covers duplicate search, comment-vs-create, no milestone, no `accepted`.

### 6.16 feat(workflow): builtin issue-to-merge.json embedded in the binary

Files: `internal/flow/builtin/issue-to-merge.json` (the JSON from 5.1), `builtin.go` with `//go:embed`, tests.

Tasks: `go:embed builtin/*.json checks/*.sh tasks/*.md`; `Lookup(name)` implements 5.2 order; `bin/lint.sh` shellcheck must see the embedded scripts. A script's file mode in embed is irrelevant (run via `bash path`); when an embedded check is used, write it to `$TYCI_RUN_DIR/checks/` first and run from there.

Tests: `TestBuiltin_ParsesAndValidates` (with a test config defining the 3 roles), `TestBuiltin_MaxVisitsOnCodeAndCI` (both 3), `TestLookup_ProjectBeatsGlobalBeatsBuiltin`, `TestLookup_UntrustedProjectIgnored`.

Acceptance:
- [ ] The default install has `issue-to-merge` without any file on disk.
- [ ] Project and global files override it.

### 6.17 feat(chat): workflow_start, workflow_status and workflow_resume tools with a completion notice through JobNotices

Files: create `tools/flow_tools.go` (tool definitions), wiring in `main.go`/`tui_mode.go` where other tools are registered (look at how `subagent`/`wait` register; Not verified which function), tests.

Tools:

| Tool | Args | Result |
|---|---|---|
| `workflow_start` | `workflow` (default `issue-to-merge`), `issue` (int) | `{"run": "...", "status": "running"}` or validation errors |
| `workflow_status` | `run` (optional; default newest) | current state, status, visits, last 5 history entries, PR number |
| `workflow_resume` | `run`, `answer` (string) | new status, or error listing allowed answers |

Tasks:
1. A small `flow.Manager` holds the active runs (map run id to cancel func), enforces one run at a time in v0.3.0 (second start returns "run X is active").
2. `workflow_start`: detect repo from cwd (`git remote get-url origin` to `owner/name`), get the default branch via `git symbolic-ref --short refs/remotes/origin/HEAD` (strip `origin/`; error if unset), load config (trust-aware), load/validate workflow, `AddIssue`, create `RunState`, start goroutine, return.
3. On finish or pause, call `JobNotices.Notify(text string)` (`func (n *Notifier) Notify(text string)`, `jobs/notify.go:86`) with a one-line text including PR URL when known. The chat model then tells the user.
4. The chat system prompt addition (one paragraph in the existing system prompt builder): "For process work (issues, PRs) use workflow tools; do not run git/gh by hand." The full orchestrator prompt is v0.4.0.
5. After `merged` the worktree stays until the user runs the runbook cleanup (v0.4.0 automates). Removal on skip is a runner rule (6.3).

Tests:
- `TestWorkflowStart_RefusesSecondActiveRun`.
- `TestWorkflowStart_ReturnsImmediately` (fake runner blocks; tool returns < 1 s).
- `TestWorkflowStatus_ReportsCurrentState`.
- `TestWorkflowResume_PassesAnswer`.
- `TestFinishedRun_PushesNotice` (use a fresh `jobs.NewNotifier()`; follow `btw_test.go:345` style of swapping `JobNotices`).

Acceptance:
- [ ] "work on #N" in the TUI starts a run and returns control to the chat.
- [ ] A completion or pause notice reaches the chat.
- [ ] Tools are visible to the chat model but not to subagents (do not add them to subagent tool sets; check the allow-list functions in `tools/`).

### 6.18 test(workflow): runner tests with stub scripts for the gate, red CI, behind and the limit-to-ask path

Files: `internal/flow/e2e_test.go`. These tests use the REAL `ExecChecker` and the REAL builtin check scripts, a stub `gh` on `PATH`, a temp git repo + bare origin, and a FAKE `AgentRunner` (scripted keys; the worker fake makes a commit so push has something to push).

Scenarios (each a test):
- `TestE2E_Gate_NoLabel_NoAgentStarted`: gh stub says no label; assert history is `check_done -> end`, `FakeAgents.calls == 0`, worktree removed.
- `TestE2E_Gate_NonMember_NoAgentStarted`.
- `TestE2E_HappyPath_Merges`: assert stub-gh log has the merge command with `--match-head-commit`, history order matches the diagram, status done.
- `TestE2E_RedCIThreeTimes_EndsInAsk`: no `gh pr merge` call in the log.
- `TestE2E_Behind_RebasesThenCIThenMerge`: merge returns `behind` once, then `rebase -> ok -> ci -> merge -> merged`.
- `TestE2E_RebaseConflict_GoesToCode`.
- `TestE2E_MergeFail_MergeDecisionRetry` and `_Ask`.
- `TestE2E_ProtectedPath_StopsBeforeMerge`.
- `TestE2E_StateJsonHasEveryTransition`: history length equals the number of transitions, seq strictly increasing.

Acceptance:
- [ ] All scenarios from the plan's exit criterion pass without network, real `gh`, or a model.
- [ ] Tests pass with `-race` and finish in under 30 s total.

### 6.19 docs: dogfooding runbook (install the binary, label an issue, start, stop)

Files: `docs/dogfooding.md` (new), links from `README.md` (a short section naming the new tools and on-disk paths) and a `CHANGELOG.md` entry (new on-disk formats under `~/.tyci/` are a public interface per AGENTS.md).

Content: the manual runbook of section 7.3, plus cleanup commands, how to read `state.json`, and the protected-path stop.

Acceptance:
- [ ] A person who never saw the project can run one issue by following the page.
- [ ] CHANGELOG lists `config.json`, `~/.tyci/worktrees`, `~/.tyci/runs`, `.tyci/workflows`, `.tyci/checks`.

Note: the milestone lists 19 issues; this SDR numbers sections 6.1-6.19. Real issue titles are exactly the plan's titles; the section numbers are for navigation only.

## 7. Testing strategy

### 7.1 Unit tests

Per issue above. Rules: no network, no real `gh`, no model in unit tests; `t.TempDir()` for every directory; set `HOME` with `t.Setenv` so nothing touches the real `~/.tyci`; use `exec.LookPath("git")` skip guard only if git is missing (CI has it).

### 7.2 Integration tests (6.18)

Helpers to write once in `internal/flow/testutil_test.go`:

- `newRepo(t)` returns a work clone and a bare origin with a commit on `main`, `origin/HEAD` set.
- `stubGH(t, script string)` writes an executable `gh` shell script to a temp dir prepended to `PATH`; the stub appends every invocation to `$GH_LOG` and returns canned output chosen by `case "$*"`.
- `FakeAgents{Script map[string][]string}` returns keys in order per role/state and optionally runs a callback (to commit a file).

Run: `go test ./internal/flow/... -count=1 -race`.

### 7.3 Manual runbook (the exit criterion, by a human)

```bash
# 1. build and install the binary from a clean main (never from the worktree being edited)
cd ~/work/crazy-goat/tyci-agent && git switch main && git pull
make install                       # copies tyci to ~/local/bin
tyci --version || which tyci

# 2. config (once). Roles may be left out to use the embedded prompts.
mkdir -p ~/.tyci && $EDITOR ~/.tyci/config.json     # models + default_model (see 5.5)

# 3. pick a small real issue, check author and label
gh issue view 160 -R crazy-goat/tyci-agent --json author,labels
gh issue edit 160 -R crazy-goat/tyci-agent --add-label accepted

# 4. start the TUI in a clone of the repo and type:
cd ~/work/crazy-goat/tyci-agent && tyci tui
#    > work on #160

# 5. watch
cat ~/.tyci/runs/tyci-agent/*/state.json | jq '.status, .current, (.history[] | [.seq,.state,.key,.to])'
ls ~/.tyci/worktrees/tyci-agent/

# 6. negative checks
#    a. an issue WITHOUT the label: expect check_done -> end, `ls ~/.tyci/worktrees/tyci-agent` shows no issue dir.
#    b. an issue opened by a user without write access (labelled by a maintainer): expect skip.
#    c. force CI red: push a failing test on a scratch issue branch three times; expect state "ask" and NO merge.

# 7. stop / clean up a stuck run
pkill -f 'tyci tui'                                   # run stays "running" in state.json (no resume in v0.3.0)
git -C ~/work/crazy-goat/tyci-agent worktree remove --force ~/.tyci/worktrees/tyci-agent/issue-160
git -C ~/work/crazy-goat/tyci-agent branch -D issue-160
```

Pass criteria are the three sentences of the exit criterion. Record the PR URL and `state.json` in the milestone-closing comment.

## 8. Risks and open questions

Real risks:

1. **Self-hosting danger**: tyci edits its own check scripts and workflow. Mitigations: installed binary only (answer 1), protected-path stop (answer 2). Residual: a broken installed binary needs a manual rebuild. Keep the previous binary as `tyci.prev` in the runbook (suggestion, not a plan decision).
2. **Subagent workdir inheritance** is **Not verified**: whether a child started with `Isolation` empty uses `Workdir(ctx)` of its parent for all tools. Test in 6.5 decides.
3. **Lua check runtime** is **Not verified** (plan v4): the engine may not run standalone scripts without session setup.
4. **`ask_parent` in workflow sessions** is **Not verified** (plan v4): agents blocked on questions could hang a run with no watchdog until v0.5.0. Mitigation in v0.3.0: role prompts say "do not ask questions; write them to findings.md and stop"; the worker has no `ask_parent` instruction.
5. **Hung run without watchdog**: an agent stuck forever blocks the single active run. Mitigation: the user can cancel; the runbook shows how. Per-state timeout for agents is cut from v0.3.0 (plan v4 review notes).
6. **Strict up-to-date branches** (CLAUDE.md gotcha): merge may return `behind` repeatedly if main moves fast. The `ci` `max_visits: 3` bounds this loop.
7. **CI duration**: `ci_wait.sh` can run very long. `timeout_sec` for the `ci` state should be set in the builtin (suggest 5400) and results in key `timeout` then `ask`.

Open questions (undecided in the plan):

- Q1. Do Lua checks really ship in v0.3.0, or move to v0.4.0 if the spike fails? (The plan's issue says bash and Lua.)
- Q2. Does tyci-agent commit its own `.tyci/checks/` and `.tyci/workflows/` in v0.3.0 (answer 4 says checks live in the repo), or use the embedded defaults first?
- Q3. How exactly is the reviewer made read-only (tool profile vs prompt plus post-check)? This SDR proposes prompt plus the runner's `git status` check; a real tool profile would be stronger.
- Q4. Commit scopes `workflow`, `checks`, `roles`, `config`, `chat`, `worktree` are not in the AGENTS.md list (`cli`, `tools`, ...). Add them to AGENTS.md or reuse existing ones?
- Q5. Semi-auto Decline behaviour (plan, open) is NOT part of v0.3.0 but the `ask`/`on` design here should not block it.

## 9. Glossary

| Term | Meaning |
|---|---|
| SDR | Software design record: this kind of page. |
| Workflow | A JSON state machine describing a procedure. Not a DAG. |
| State | A node in the workflow: `check`, `agent`, `ask` or `end`. |
| Transition / key | A named edge. The key is produced by the state (script output, exit code, agent verdict) and looked up in `on`. |
| Runner | Deterministic Go code that walks the state machine. Contains no model. |
| Check | A bash (or sandboxed Lua) script whose exit code or last printed line is the key. |
| Agent state | A state that runs a role (an LLM) through the subagent code. |
| Role | Named agent setup: `model` + `prompt` (in v0.3.0). `worker`, `review`, `merge_decision`. |
| Run | One execution of a workflow for one issue. Has a `state.json`. |
| `max_visits` | Limit on how many times a state may be entered; exceeding it goes to `ask`. |
| `ask` | A state that pauses the run until the user answers via `workflow_resume`. |
| Gate | The `check_done` rule: label `accepted` and author with write/admin permission. |
| `ci-ok` | The single required CI check of the repo ruleset. |
| Strict up-to-date | Ruleset option: the PR branch must contain the latest default branch before merge. |
| Worktree | A git working directory on its own branch, here `~/.tyci/worktrees/<repo>/issue-N`. |
| `JobNotices` | Global notifier that delivers background-job messages into the chat. |
| Dogfooding | tyci developing tyci through its own workflow. |
| Protected path | `.github/**`, `.tyci/**` or check scripts; PRs touching them stop at `ask` before merge. |
