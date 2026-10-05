# SDR v0.12.0 and later: Daemon, GitLab, MCP entry point, multi-repo

Status: **Draft**. Date: 2026-10-05.
Links: [[Home]] | previous: [[SDR-v0.11.0-Planner-and-Safe-Extension]] | next: [[SDR-v0.13.0-Semi-Auto-Review]]

## 1. Context and goal

Until v0.11.0 every workflow run starts from the TUI chat ("work on #N"). From v0.12.0 on, tyci should also work without a person at the keyboard, and on more than one forge and repo.

After this milestone the user sees:
- `tyci daemon` runs headless and starts `issue-to-merge` by itself for a new `accepted` issue, starts `fix-ci` after a CI failure, and runs cron jobs (A38).
- A repo on GitLab works like a repo on GitHub (A21).
- Another program can drive tyci through an MCP server (A42).
- One session can hold more than one repo (A20).

This is a "and later" milestone: the four items are independent issues. Do them in the order below; each one is shippable alone. Keep each one minimal.

## 2. Scope / out of scope

In scope (the four issues of the plan):
1. `feat(daemon)`: headless daemon with triggers for a new accepted issue, a CI failure and cron (A38).
2. `feat(forge)`: GitLab adapter (A21).
3. `feat(api)`: MCP entry point (A42).
4. `feat`: multi-repo sessions (A20).

Out of scope:
- A web UI, remote (network) access to the daemon. The daemon listens on a unix socket only.
- Webhooks from GitHub/GitLab. Triggers poll; webhooks need a public endpoint.
- Several daemons per machine, or a daemon cluster.
- Semi-auto review, see [[SDR-v0.13.0-Semi-Auto-Review]].
- New workflows. The daemon starts the existing ones (`issue-to-merge`, `fix-ci`, `milestone-close`, ...).

## 3. Background: the code that matters today

Facts below were read in the repo on 2026-10-05. Anything about v0.3.0-v0.11.0 code that does not exist yet is "Planned" and comes from the earlier SDRs and `tyci-plan-v4.md`.

| Where | What it does today |
|---|---|
| `internal/cron/store.go:28` `Job`, `:53` `File`, `:229` `File.Due(now)` | Cron jobs from `cron.json` in the config dirs; `Due` returns jobs whose schedule matched. |
| `internal/cron/run.go:18` `Runner`, `:99` `RunJob`, `:162` `Tick` | Runs a due job once; `claim`/`release` (`:77`, `:90`) stop the same job running twice in one process. `Tick` is the poll step. |
| `internal/cron/lock_unix.go:17` `cron.TryLock(path)` | Non-blocking file lock (`release, ok, err`) so two processes do not run cron at once. The daemon calls it with its own path. |
| `croncmd.go:24/57/66/75` | `tyci cron` subcommands `list`, `run`, `run_now`, `tick`. The daemon wraps the same tick pattern; `croncmd.go` is the pattern for `tyci daemon`. |
| `workflowcmd.go:32`, `:140` | `tyci workflow` has only `run` and `list` today. `status` and `validate` are Planned (v0.6.0). The daemon calls the same function as `run`. |
| `internal/workflow/engine.go:802` `RunWorkflow` | Today runs a Lua script. Planned: v0.3.0 replaced the engine by a JSON state machine; the daemon starts runs through whatever v0.3.0 exposes (`workflow.Start`, Planned). |
| `eventbus/` | Exists today; removed in v0.7.0. Planned: the message bus of `tyci-message-bus.md`; messages are JSON, in one process. |
| `display/tui.go` | The only frontend after v0.6.0 (note 14). Headless is a CLI with `--json`. |
| `tools/` MCP code and `internal/mcp` | MCP **client** only. There is no MCP server today. `internal/mcp/protocol.go` and `stdio.go` exist; the server reuses their JSON-RPC framing. |
| `go.mod` | No GitLab library. Plan: argv-only `glab`, or plain `net/http`. |

Planned (from earlier SDRs, names may differ in code):
- `forge.Forge` interface with `Issues`, `CreateChange`, `Checks`, `Merge`, `Milestones`; adapters `forge/github`, `forge/fake` (A21, plan v0.4.0).
- Shared contract test suite run against every adapter.
- A `Host` struct scoped per instance, not process-wide globals (orchestrator plan, section on the daemon).

## 4. Design

Principle: **the daemon is the same code as the TUI session, minus the TUI**. It owns the `Host`, the bus and the worker pool, and adds a trigger loop and a unix socket.

### 4.1 Daemon

```mermaid
flowchart LR
  T1[poll: new accepted issue] --> Q[trigger queue]
  T2[poll: CI failure on PR] --> Q
  T3[cron Tick] --> Q
  Q --> D[dispatcher]
  D -->|max 3 workers| W[workflow runs]
  CLI[tyci workflow status / MCP] -->|JSON-RPC, unix socket| D
```

Minimal option: **polling**, one goroutine per trigger kind, one dispatcher. No webhooks, no database. State lives in the existing run JSON files and in the forge.

Types (package `internal/daemon`, Planned):

```go
type Trigger struct {
    Kind     string // "issue" | "ci_failure" | "cron"
    Repo     string // "owner/name"
    Ref      string // issue number, PR number or cron job name
    Workflow string // "issue-to-merge" | "fix-ci" | job's workflow
}

type Daemon struct {
    Host     *Host              // same struct the TUI uses
    Forges   map[string]forge.Forge // by repo
    Workers  int                // the global workers setting, default 3 (A43)
    Interval time.Duration      // poll interval
}
```

Dedup key: `kind:repo:ref`. Dedup uses only the run files and the forge: a trigger starts a run only if no run file (active or finished) exists for the key. For `ci_failure` the key also holds the PR head SHA, and failures are counted per PR head SHA. No separate state file.

Trigger sources:
- `issue`: every `Interval`, list open issues with label `accepted` in the lowest open `vX.Y.Z` milestone and without an active run. Same filter as the chat's "work on #N" path.
- `ci_failure`: for each open PR made by tyci, check status; on failure, start `fix-ci` (A44) unless the run already hit `max_visits` on `ci` (answer 3 of plan section 5). Failures are counted per PR head SHA.
- `cron`: call `cron.Runner.Tick` (`internal/cron/run.go:162`). Cron jobs keep their current meaning (a prompt); a job may name a `workflow` (Planned field).

Single instance: call `cron.TryLock` (`internal/cron/lock_unix.go:17`) with the new path `~/.tyci/daemon.lock`. A second `tyci daemon` exits with "daemon already running (pid N)".

Socket: `~/.tyci/daemon.sock`, mode 0600, JSON-RPC 2.0, newline-delimited. Methods (minimum): `status`, `runs.list`, `runs.get {id}`. `tyci workflow status --json` talks to the socket when it exists, else reads run files directly.

Config keys (`~/.tyci/config.json`, project `.tyci/config.json` overrides):

```json
{
  "daemon": {
    "enabled": true,
    "poll_interval": "60s",
    "workers": 3,
    "triggers": { "issue": true, "ci_failure": true, "cron": true },
    "repos": ["crazy-goat/tyci-agent"]
  }
}
```

Defaults: `poll_interval` 60s, `workers` = the global workers setting (3), all triggers off until `daemon.repos` is set. A daemon with no repos only runs cron.

State diagram of a trigger:

```mermaid
stateDiagram-v2
  [*] --> Seen: poll finds it
  Seen --> Queued: not duplicate
  Seen --> [*]: duplicate
  Queued --> Running: worker free
  Running --> Done: run finished
  Running --> Failed: run failed / max_visits
  Failed --> [*]: issue gets a comment, no retry
  Done --> [*]
```

Sequence for a new issue:

```mermaid
sequenceDiagram
  participant P as issue poller
  participant D as dispatcher
  participant F as Forge
  participant W as workflow run
  P->>F: ListIssues(accepted)
  F-->>P: [#42]
  P->>D: Trigger{issue, repo, 42}
  D->>D: dedup + worker slot
  D->>W: Start(issue-to-merge, 42)
  W-->>D: finished (merged or failed)
  D->>F: comment result on #42 if failed
```

Error handling:
- Forge call fails: log, retry at the next fixed interval, keep running.
- Run fails: leave a comment on the issue; do not restart (no retry loops without a human).
- Daemon killed: on start, read run files, mark runs left `running` as `interrupted`, resume them with the v0.5.0 reattach logic (Planned; the exact API comes from that SDR).

Security notes:
- Socket mode 0600 in a 0700 dir; no TCP.
- Triggers only fire for issues labelled `accepted` by someone with write permission (the issue author, not the labeller, has write access, A69/A70, and the issue has the `accepted` label; same check as the chat path). An issue from an outsider is ignored.
- Daemon uses the same role permission modes as the TUI; it never gets more rights.
- PRs touching `.github/**`, `.tyci/**` or check scripts still stop at `ask` before merge (answer 2). With no human attached, the run waits in state `ask`; the daemon must not auto-answer. Surface it in `runs.list`.

### 4.2 GitLab adapter

Implements `forge.Forge` in `forge/gitlab`. MR = Change, pipeline = check, project milestone = Milestone (orchestrator plan section 3).

Minimal option: **REST via `net/http`**, token from env `TYCI_GITLAB_TOKEN` (or `GITLAB_TOKEN`), base URL from config. `glab` is the fallback if REST turns out harder; decide in the issue (open question 1).

```json
{ "repos": { "group/project": { "forge": "gitlab", "url": "https://gitlab.example.com" } } }
```

Rules: no shell strings, argv only if `glab` is used; the token never goes to logs or the transcript (reuse the redactor of v0.5.0, package `internal/redact`). Must pass the shared contract suite unchanged. If GitHub terms leak into the interface, fix the interface, not the adapter.

### 4.3 MCP entry point

`tyci mcp serve` (stdio) exposes a few tools that call the daemon socket (or run in-process if no daemon): `tyci_runs_list` and `tyci_run_status`. Read-only; no write tools. No new business logic, only translation to the JSON-RPC methods of 4.1.

### 4.4 Multi-repo sessions

Today a session has one working dir. Minimal option: the session keeps a list `repos []RepoRef` (`path`, `forge`, `default_branch`). Every run, worktree and forge call takes the repo from the run record, not from the process cwd. The limit of 3 workers stays global. The chat says "work on crazy-goat/foo#12" to pick a repo; a bare `#12` is allowed only when exactly one repo is open.

## 5. Implementation plan

### Issue 1: feat(daemon): headless daemon with triggers (A38)

Files: create `internal/daemon/daemon.go`, `trigger.go`, `rpc.go`, `daemoncmd.go` (root, cobra, pattern of `croncmd.go`); change config loading (`internal/tyciconfig`) to add the `daemon` block; docs in `README.md`.

Tasks:
1. Config: add `daemon` struct with defaults from 4.1; validate (`workers >= 0`, 0 = unlimited; `poll_interval >= 5s`).
2. Lock: call `cron.TryLock` with `~/.tyci/daemon.lock`.
3. `trigger.go`: three pollers behind `type Poller interface{ Poll(ctx) ([]Trigger, error) }`. Cron poller wraps `Runner.Tick`.
4. `daemon.go`: dispatcher with a buffered channel and a semaphore of `Workers`; `Run(ctx)` returns on ctx cancel after waiting for runs to stop (timeout 30s).
5. `rpc.go`: unix socket server, methods from 4.1 (`status`, `runs.list`, `runs.get`).
6. `daemoncmd.go`: `tyci daemon`.
7. `tyci workflow status --json` (Planned, v0.6.0) uses the socket when present.

Tests (use `forge/fake`, a fake clock and `t.TempDir()` for `~/.tyci`):
- `TestDaemonIssueTriggerStartsRunOnce`: fake forge has `#42 accepted`; two poll rounds start exactly one run.
- `TestDaemonIgnoresIssueWithoutAcceptedLabel`.
- `TestDaemonIgnoresIssueFromNonTeamAuthor`: issue author has no write access, no run.
- `TestDaemonCIFailureStartsFixCI`; `TestDaemonCIFailureSameSHANotRepeated`.
- `TestDaemonCronTickRunsDueJob`.
- `TestDaemonRespectsWorkerLimit`: 5 triggers, never more than 3 running.
- `TestDaemonSecondInstanceRefused`: lock held, second `Run` returns the error.
- `TestDaemonSocketPermissions`: socket mode 0600.
- `TestDaemonRPCStatusAndRunsList`.
- `TestDaemonDedupSurvivesRestart`: dedup from run files.
- `TestDaemonForgeErrorRetriesNextInterval`.
Run with `go test -race ./internal/daemon/... -count=1`.

Acceptance:
- [ ] `tyci daemon` starts, refuses a second instance, stops cleanly on SIGINT/SIGTERM.
- [ ] A new `accepted` issue starts `issue-to-merge` once.
- [ ] A CI failure on a tyci PR starts `fix-ci`, bounded by `max_visits`.
- [ ] Cron jobs still run as `tyci cron` ran them.
- [ ] No TCP listener; socket is 0600.
- [ ] `go test -race` and `bin/lint.sh` pass.

### Issue 2: feat(forge): GitLab adapter (A21)

Files: create `forge/gitlab/gitlab.go`, `gitlab_test.go`, `client.go`; change forge factory (where adapters are chosen by config, Planned in v0.4.0) and `README.md`.

Tasks:
1. `client.go`: small REST client (`GET/POST/PUT` with `PRIVATE-TOKEN` header, pagination via `X-Next-Page`, 30s timeout, no retry).
2. Implement every method of `forge.Forge`; map MR states `opened/merged/closed`, pipeline `success/failed/running`.
3. Merge: "merge when pipeline succeeds" is not used; call merge only on green, passing `sha` so a moved head fails (same safety as `--match-head-commit`).
4. Register in the forge factory by `forge: "gitlab"`.
5. Token read from env; error text never contains it.

Tests:
- Contract suite runs against the adapter with an `httptest.Server` fake: `TestGitLabContract`.
- `TestGitLabPagination`, `TestGitLabMergeRejectsMovedHead`, `TestGitLabTokenNotInError`.

Acceptance:
- [ ] Shared contract suite passes unchanged.
- [ ] No GitHub-only term added to the `forge` interface.
- [ ] Manual run on a throwaway GitLab project reaches a merged MR (runbook 7.3).

### Issue 3: feat(api): MCP entry point (A42)

Files: create `internal/mcpserver/server.go`, `tools.go`, `mcpservercmd.go`; reuse JSON-RPC framing from `internal/mcp` (`protocol.go`, `stdio.go`).

Tasks:
1. stdio JSON-RPC: `initialize`, `tools/list`, `tools/call`.
2. Two read-only tools from 4.3, each calling a `Backend` interface (`Daemon` socket client, or `InProcess`).
3. `tyci mcp serve` command.

Tests: `TestMCPServerToolsList`, `TestMCPRunStatusJSON`, `TestMCPUnknownToolError`, `TestMCPNoOutputOnStdoutExceptProtocol` (logs go to stderr).

Acceptance:
- [ ] Claude Code can add it with `claude mcp add tyci -- tyci mcp serve` and list runs.
- [ ] The server exposes no write tools.

### Issue 4: feat: multi-repo sessions (A20)

Files: change session/run record (add `repo` field), worktree creation (`internal/worktree` or the v0.3.0 equivalent), the chat command parser for `owner/name#N`, `forge` lookup by repo; docs.

Tasks:
1. Add `Repo` to the run JSON; old runs without it use the cwd repo.
2. Replace every "repo from cwd" lookup in workflow start with the run's repo (grep for `os.Getwd` and `gitinfo` calls in workflow code).
3. Repo registry in config (`repos` map, shown in 4.2).
4. Chat parser: `owner/name#N`, bare `#N` only if one repo.
5. Worktrees stay under `~/.tyci/worktrees/<repo>/`.

Tests: `TestRunRecordRepoRoundTrip`, `TestOldRunRecordDefaultsToCwdRepo`, `TestChatParsesQualifiedIssueRef`, `TestBareIssueRefAmbiguousWithTwoRepos`, `TestTwoReposTwoWorktreesNoCollision`.

Acceptance:
- [ ] Two repos run in one session, each in its own worktree, sharing the 3-worker limit.
- [ ] Old run files still load.

## 6. Testing strategy

- Unit: all above with `forge/fake`, `httptest`, fake clock. No network, no fixed ports (AGENTS.md rule); the socket lives in `t.TempDir()`.
- Integration: a headless end-to-end test: fake forge + daemon poll round in-process + stub agent ends with a merged fake change.
- Always: `go build ./...`, `go test ./... -count=1`, `go test -race ./...`, `bin/lint.sh`.

### Manual runbook

Daemon:
```bash
make build
export HOME=$(mktemp -d)                # config dir is ~/.tyci (croncmd.go:105)
./tyci daemon &
./tyci workflow status --json
./tyci daemon                           # must fail: already running
kill %1
```
Label a test issue `accepted` in a sandbox repo; within one poll interval `runs.list` shows it.

MCP: `claude mcp add tyci -- ./tyci mcp serve`, then ask Claude to list tyci runs.

GitLab: throwaway project, `TYCI_GITLAB_TOKEN=... ./tyci workflow run issue-to-merge --repo group/project --issue 1 --json`.

## 7. Risks and open questions

1. GitLab: REST or `glab`? Proposed REST; decide in issue 2.
2. Runs that stop at `ask` with nobody attached, and whether the TUI can attach to a running daemon: wait forever, or time out and comment on the issue? Not decided.
3. Precondition: process-wide globals (scout semaphore of 6 per process) throttle parallel runs and block multi-repo; the Host refactor must land first, before v0.12.0 starts. Not verified how much remains after v0.7.0-v0.11.0.
4. Polling rate limits on GitHub with many repos. Not verified; conditional requests (ETag) are the fix if needed.

## 8. Glossary

- **A-numbers**: decision ids in `tyci-orchestrator-plan.md`.
- **Daemon**: headless `tyci` process with triggers and a socket.
- **Trigger**: an event (issue, CI failure, cron tick) that starts a workflow run.
- **Forge**: the host of issues and PRs/MRs (GitHub, GitLab).
- **Change**: a PR (GitHub) or MR (GitLab).
- **Contract suite**: tests every forge adapter must pass.
- **MCP**: Model Context Protocol, JSON-RPC between an AI client and tools.
- **Run**: one execution of a workflow, stored as JSON.
- **max_visits**: limit of entries into one state (default 3 on `code` and `ci`).
