# SDR v0.6.0: Removals and headless CLI

Status: **Draft**
Date: 2026-10-05
Links: [[Home]] | previous: [[SDR-v0.5.0-Resilient-Loop]] | next: [[SDR-v0.7.0-Message-Bus]]

## 1. Context and goal

By the end of v0.5.0 tyci can take an `accepted` issue to a merged PR on its own, with the JSON workflow runner (v0.3.0), the roadmap and 3 workers (v0.4.0) and a loop that survives restarts (v0.5.0). The old interactive features still sit next to the new ones: three console display modes, a runtime `/model` switch, agent presets, `.tyci/model.json`, and Lua workflows in `.tyci/agents/*.lua`. They are code that tyci has to carry, test and lint, and they compete with the new design (roles in `config.json`, JSON workflows).

Piotr's rule (A32/A34e): break and simplify. No compatibility layers. Each removal is one issue and is listed in `CHANGELOG.md`.

After v0.6.0 the user sees:

- `tyci tui` is the only interactive frontend. `tyci console` is gone.
- No `/model` command and no `--model` / `--agent` switch. Models come from `config.json` (`default_model` and role `model`).
- `tyci workflow run|status|validate --json` is a headless entry point for scripts and tests. It runs the JSON workflows of v0.3.0.
- A smaller codebase: less code in `display/`, `commands.go`, `interactive*.go`, `agent/agents.go`, `internal/workflow/`.

**Exit criterion (from the plan):** no console modes, no `/model`, no presets; build, lint and tests are green; CHANGELOG lists the removals.

## 2. Scope / out of scope

In scope (4 issues, one PR each):

1. `refactor(cli): remove the minimal, normal and interactive console modes`
2. `refactor(cli): remove /model, the --model session switch and agent presets`
3. `refactor(workflow): remove .tyci/agents/*.lua workflows`
4. `feat(cli): tyci workflow run|status|validate --json (A42)`

Out of scope:

- `eventbus/`, the jobs mailbox, the Notifier queue, `SetOnEvent` (v0.7.0).
- Plain blocking tool calls (v0.8.0), right sidebar Tasks tab (v0.9.0), unsandboxed Lua tools (`.tyci/tools/*.lua`, v0.11.0).
- The sandboxed Lua stays as the check runtime (plan, section 4).
- Subagent `model` override in the `subagent` tool and the cron job `model` field. These are tool parameters, not session switches. They stay.
- The provider catalog (`providers.json`, models.dev, `tyci provider ...`, `tyci auth ...`) stays (A23/A48). `~/.tyci/model.json` written by `tyci connect` stays (see issue 2 and open question 2).
- MCP entry point and daemon (v0.12.0+).

Order: issue 3 can go first (smallest, independent). Issues 1 and 2 touch `commands.go` and `main.go`; do them one after the other, never in parallel (one repo, one worktree per issue, but merge strictly in order to avoid conflicts). Issue 4 comes last because it needs the v0.3.0 runner and, preferably, a `commands.go` already cleaned up.

## 3. Background: the code that matters today

All paths are relative to the repo root (`github.com/decodo/tyci`). Line numbers are from `main` at commit `400c5cc`. They WILL drift: find symbols with `grep`, do not trust the numbers blindly.

### 3.1 Console modes

| Mode | Code |
|---|---|
| minimal | `display/minimal.go` (451 lines, `type Minimal`, `NewMinimal` line 62). Used by `tyci run` at `commands.go:497`. |
| normal | `display/terminal.go` (`type Terminal`, `NewTerminal` line 59). Used by `tyci console` at `commands.go:530`. |
| interactive | `interactive.go` (372 lines, `runInteractive` line 32, `interactiveState`, `/model` at line 237, `/jobs` at 241), `interactive_agent.go` (67 lines), `cmd_interactive.go` (462 lines), `jobs_console.go`. `consoleCmd` is `commands.go:516-551`. |
| tui | `display/tui*.go`, `tui_mode.go`. Stays. |

`display/display.go` (31 lines) holds the `Display` interface and `ToolResult`. `agent/sink.go` (see its comments at lines 8-23) names `display.Minimal`/`display.Terminal` as sinks.

Important: `tyci run --prompt` is NOT interactive, but it renders through `display.Minimal`. `croncmd`/`tools/cron.go` shell out to `tyci run` (comment in `commands.go:468`). So deleting `Minimal` needs a replacement for `run`: a plain sink (see 5.2).

### 3.2 `/model`, `--model`, presets

- Flags: `commands.go:62-63` define persistent `--model` and `--agent`. `initCommon` reads them at `commands.go:247-252` and errors with "no model specified. Use --model, --agent, ..." at lines 254-255. `--agent` also selects the fallback list (`agent.GetFallbackModels`, line 287).
- `agent/agents.go` (530 lines) is the preset store: `LoadAgents`, `SetAgent`, `GetAgent`, `GetAgentEntry`, `GetFallbackModels`, `SetFallback`, `DeleteAgent`, `ListAgents`, `AllAgents`, `ResolveModel`, `DisplayAgents`, `SetLocal`, `DeleteLocal`, `ConfigPath`, `IsLocalConfig`, the markdown agent loader (`LoadMarkdownAgents`, `GetMarkdownAgent`, `ListMarkdownAgents`, `MarkdownAgent*`) and files `~/.tyci/agents.json` and `.tyci.json`.
- CLI: `tyci agent list|get|set|delete|set-fallback|sync` (`commands.go:820-990`, `agentCmd` and friends; `agentSetFallbackValidArgs` line 1096).
- Runtime switch: `interactive.go:237-358` (`handleModelCommand`, `switchModel`), `tui_mode.go:169-232` (`updateModel`, `drainModelChanges`, resume path), `display/tui_keys.go:117,204` (`openModelPicker`), `display/tui_picker*.go`, `display.TUI.ModelChanges()` (`display/tui_api_methods.go:12`), `conductor.Conductor.SwitchModel` and `ModelResolver`/`ErrNoResolver` (`conductor/conductor.go:43-60,285-300`), `catalog_resolver.go` (`catalogResolver`, errors `modelNotFoundError`, `providerNotConfiguredError`; `newConductor` at line 64 takes a resolver).
- TUI startup args: `commands.go:567-627` builds `allModels`, `allProviderModels`, favorites (`agent.GetFavoriteModels`, `AddFavoriteModel`, `RemoveFavoriteModel`) and default model (`agent.GetDefaultModel`, `SetDefaultModel`) just for the picker. `display.NewTUI` takes these as arguments.
- Completion: `completions.go` (`completeProviderModels`, `completeAgents`), registered at `commands.go:508-509`.
- `.tyci/model.json`: `localModelJSONPath` (`commands.go:101-109`), `registerProviders` (`commands.go:93`) calling `providers.RegisterProvidersFromConfigMerged`, and `providers.MergeModelEntries` (`providers/config.go:92-145`).

### 3.3 Lua workflows

- `workflowcmd.go` (277 lines): `workflowCmd`, `workflowRunCmd` ("Run a Lua workflow script"), `workflowListCmd`, `warnWorkflowUntrusted`, `warnProjectUntrusted`, `printWorkflowLedgerSummary`, `workflowExplicitPath`, `workflowTrustedDirs`.
- `internal/workflow/discover.go` (107 lines): `ResolveScript`, `ResolveScriptIn`, `ListScripts`, `ListScriptsIn`. Discovery of `<dir>/.tyci/agents/*.lua` and `~/.tyci/agents/*.lua`.
- `internal/workflow/engine.go` (805 lines): the Lua engine with `tyci.run_tool`, `tyci.new_session`, `tyci.resume_session`, `tyci.subagent`, `tyci.wait`, `tyci.models`, `tyci.agents` (`registerTyciAPI`, line 108).
- Tests: `workflowcmd_test.go`, `workflowcmd_ledger_test.go`, `workflowcmd_mcp_test.go`, `internal/workflow/engine_*_test.go`.
- `internal/agentdefs/` (markdown agent definitions `~/.tyci/agents/*.md`) is a different thing. It is also used by `tools/subagent.go` and `tools/agents.go`. It is NOT removed in this milestone (see open question 3).

Note the name clash: `.tyci/agents/` holds both `*.md` agent definitions and the `*.lua` workflows. Only the `.lua` part goes in issue 3.

### 3.4 What v0.3.0 gives us (needed for issue 4)

The v0.3.0 plan creates a JSON state-machine runner with `check`, `agent` and `end` states, `state.json` per transition under `~/.tyci/runs/<repo>/<run>/`, `workflow_start|status|resume` chat tools, and the embedded `issue-to-merge.json`. v0.3.0 also has an `ask` state kind (the run waits for the user). The Go package name and API of that runner are not fixed on this page: issue 4 reads them from the code, reuses them and must not write a second runner.

## 4. Design

### 4.1 Target shape of the CLI

```
tyci tui                     # only interactive frontend
tyci run --prompt "..."      # one-shot, plain output (cron uses it)
tyci workflow run <name-or-path> [--json] [--repo-dir D]
tyci workflow status <run-id> [--json]
tyci workflow validate <name-or-path> [--json]
tyci provider ... | tyci auth ... | tyci session ... | tyci cron ... | tyci completion ...
```

Removed commands: `tyci console`, `tyci agent ...`, and the old Lua `tyci workflow run|list`.
Removed flags: `--model`, `--agent` (persistent flags).
Removed TUI input: `/model`, the model picker keys, Tab-cycle of favorite models.

### 4.2 Removal rules (apply to all four issues)

1. Delete, do not deprecate. No "this command was removed" stub. An unknown command gives the cobra default error.
2. Delete dead code the removal leaves behind. `unused` lint is on (AGENTS.md); lint will tell you what is left.
3. Delete the tests of deleted code. Do not weaken tests of kept code.
4. Add one `CHANGELOG.md` entry per issue under `## [Unreleased]` in a new `### Removed` section (Keep a Changelog). Name the command/flag/file and the replacement.
5. Update `README.md` (public interface, AGENTS.md says read it) and `AGENTS.md` layout table when a directory or mode disappears.
6. Search by grep for every symbol before and after (commands in the issue sections). Grep scope: `--include='*.go' README.md AGENTS.md docs/`. The "after" grep must return nothing except `CHANGELOG.md`.

### 4.3 Config keys

No new config keys in issues 1-3. Config keys that become dead and must be dropped from the loader and README: `agents.json` entries and `.tyci.json` agent config (issue 2); favorite models list and the TUI model picker state in `~/.tyci/config.json` (issue 2; check `agent.GetFavoriteModels`, `GetDefaultModel` in `agent/` first: `default_model` (`agent/config.go:24`, `GetDefaultModel` :143) exists today and stays).

Issue 4 adds no config key either.

### 4.4 `tyci workflow ... --json` contract (issue 4)

Output goes to stdout as ONE JSON object per invocation. Progress and warnings go to stderr. This keeps scripts simple (A42).

`workflow run`:

```json
{
  "run_id": "20261005-153012-issue-42",
  "workflow": "issue-to-merge",
  "state": "code",
  "status": "running",
  "visits": {"code": 2, "ci": 1},
  "state_file": "/home/u/.tyci/runs/tyci-agent/20261005-153012-issue-42/state.json",
  "error": ""
}
```

`status` is one of `running`, `done`, `failed`. `state` is the current or last state name.

`workflow status <run-id>` prints the same object, read from `state.json`.

`workflow validate`:

```json
{"ok": false, "workflow": "my-flow", "errors": ["state \"ci\": unknown target \"mrge\"", "role \"reviwer\" is not defined"]}
```

Exit codes: `0` ok / run finished `done`; `1` run `failed`, validation errors or bad args (cobra default). Without `--json` the same data is printed as short human text.

`workflow run` is blocking (runs to a terminal state) and has no TUI. Resume from the CLI is out of scope (the chat tool `workflow_resume` stays).

Security: the command reuses the v0.3.0 gate. `check_done` still checks the `accepted` label and author permission. The command does not read an issue body itself. Untrusted-project handling (`internal/trust`): project-local `.tyci/workflows` are loaded only for a trusted project; the non-interactive posture of the old `workflowTrustedDirs` (unknown project = untrusted, never prompt) is kept.

### 4.5 Sequence for `tyci workflow run --json`

```mermaid
sequenceDiagram
    participant S as Script / test
    participant C as cobra command (workflowcmd.go)
    participant R as v0.3.0 workflow runner
    participant F as state.json
    S->>C: tyci workflow run issue-to-merge --json
    C->>C: resolve name (embedded, then .tyci/workflows, ~/.tyci/workflows)
    C->>R: Validate(def)
    alt invalid
        C-->>S: {"ok":false,...} exit 1
    else valid
        C->>R: Start(def, params)
        loop each transition
            R->>F: write state.json
        end
        R-->>C: final state
        C-->>S: one JSON object on stdout, exit 0 / 1
    end
```

### 4.6 State of the codebase per issue

```mermaid
flowchart LR
    A[v0.5.0 main] --> B[#3 Lua workflows removed]
    B --> C[#1 console modes removed]
    C --> D[#2 /model, --model, presets removed]
    D --> E[#4 workflow --json CLI]
```

### 4.7 Error handling

- A user who still has `tyci console` in a script gets cobra's `unknown command "console"` with exit 1. This is intended (no compatibility layer).
- `--model` and `--agent` removed: cobra reports `unknown flag`. If no default model is configured, `initCommon` must say: `no model configured. Set "default_model" in ~/.tyci/config.json`. (Replace the old message at `commands.go:254-255`.)
- Existing `~/.tyci/agents.json` and `.tyci.json` files are ignored, not deleted, not migrated. CHANGELOG says so.

## 5. Implementation plan

Branch and commit names follow the repo convention: `refactor(cli): ... (#N)`. Commit scopes allowed: `cli`, `display`, `tools`, `agent`, `docs` (see AGENTS.md). The `workflow` scope is missing in the AGENTS.md list (line 67); issue 3 adds it.

For every issue run before and after:

```bash
go build ./... && go vet ./...
go test ./... -count=1
go test -tags "noanthropic,nogemini" ./... -count=1
bin/lint.sh
```

### 5.1 Issue 3 (do first): refactor(workflow): remove .tyci/agents/*.lua workflows

Files to delete:

- `internal/workflow/discover.go` and its tests (`ResolveScript`, `ResolveScriptIn`, `ListScripts`, `ListScriptsIn`).
- `workflowcmd.go` pieces: `workflowRunCmd`, `workflowListCmd`, `workflowExplicitPath`, `workflowTrustedDirs`, `printWorkflowLedgerSummary`, flags `--prompt`/`--dir`, `workflowDir`, `workflowPrompt`.
- Tests: `workflowcmd_test.go`, `workflowcmd_ledger_test.go`, `workflowcmd_mcp_test.go` (check each: keep a test only if it covers a kept helper such as `setupProjectLocalEnv` in `commands.go`; move it to a `commands_*_test.go`).
- `internal/workflow/engine.go` and `engine_*_test.go`: the Lua orchestration API (`tyci.new_session`, `resume_session`, `subagent`, `wait`, `agents`, `models`, session methods, `RunWorkflow`).

Careful: the sandboxed Lua stays as the check runtime. Before deleting anything in `internal/workflow/engine.go`, run `grep -rn "internal/workflow" --include='*.go' .`. If the v0.3.0 runner imports a piece of it (sandbox setup, `luaCwd`, `luaRunTool`, `convertLuaValueToGo`), move that shared code to a check-runtime package before deleting the rest. If there are no hits, delete the whole Lua session engine.

Also change:

- `warnProjectUntrusted(discoveredByName bool)` in `workflowcmd.go:177`: drop the bool and the `.tyci/agents/*.lua` clause. Keep the function (used by `commands.go:290`-area untrusted warning; `warnWorkflowUntrusted` goes). Update `commands_untrusted_warning_test.go` (it pins the message).
- `agentdefs.Dirs(wd)` and `agentdefs.GlobalDir()` stay: they serve `*.md` definitions.
- `tools/lua_eval.go:243` comment mentions the `.tyci/agents/*.lua` script; fix the comment.
- `README.md`: remove the workflow-script section. `docs/`: grep for `.tyci/agents` + `lua`.
- Issue 3 deletes `workflowCmd` and its `rootCmd.AddCommand(workflowCmd)`. Issue 4 recreates both.

Tasks:

1. `grep -rn "ResolveScript\|ListScripts\|workflowRunCmd\|RunWorkflow\|NewEngine" --include='*.go' .` and note all hits.
2. Check the v0.3.0 runner's imports of `internal/workflow` (see above).
3. Delete files and symbols; run `go build ./...` until clean; run `bin/lint.sh` and remove what `unused` reports.
4. Add the CHANGELOG entry.

Tests to write: none new. Tests to keep green: `commands_untrusted_warning_test.go` (update the expected message: it must no longer mention `.tyci/agents/*.lua`).

Add one regression test `TestUntrustedWarningDoesNotMentionLuaWorkflows` in `commands_untrusted_warning_test.go`: calls `warnProjectUntrusted` with stderr captured; asserts the text contains `hooks`, `Lua tools`, `cron`, `mcp.json` and does not contain `.tyci/agents`.

Acceptance:

- [ ] `grep -rniE "tyci/agents/\*\.lua|ResolveScript|ListScripts|workflowRunCmd" --include='*.go' --include='*.md' .` returns only `CHANGELOG.md`.
- [ ] `workflowCmd` and its `AddCommand` are gone, so `tyci workflow` is not a command (until issue 4 recreates it).
- [ ] The check runtime used by the v0.3.0 runner still passes its tests.
- [ ] Build, `go test ./... -count=1`, tagged tests and `bin/lint.sh` are green.
- [ ] CHANGELOG `### Removed`: ".tyci/agents/*.lua workflows and `tyci workflow run|list` (Lua). Use JSON workflows (v0.3.0) instead".

### 5.2 Issue 1: refactor(cli): remove the minimal, normal and interactive console modes

Files to delete:

- `display/terminal.go` (`Terminal`, `NewTerminal`), plus its tests in `display/display_test.go` (keep tests of shared helpers such as `format.go`).
- `interactive.go`, `interactive_agent.go`, `cmd_interactive.go`, `jobs_console.go`, `jobs_console_test.go`, `main_pty_test.go` (only if it tests console; read first), tests of `runInteractive`/`interactiveState` (`grep -l "runInteractive\|interactiveState" *_test.go`).
- `consoleCmd` in `commands.go:516-551` and its `rootCmd.AddCommand`.
- `display/minimal.go` and its test: replace by a tiny `plainSink` for `tyci run` (see below) and delete `Minimal`.

Check what `cmd_interactive.go` contains before deleting. It may hold helpers used by `tui_mode.go` (for example `/resume` helpers, `handleBareResumeCommand` lives in `tui_mode.go`, but others may be in the deleted files). Rule: `go build` will show them; move the used helper to `tui_mode.go` or a small new file, do not keep the old file.

The `plainSink` for `tyci run` :

```go
// prompt_sink.go
// plainSink implements display.Display for `tyci run`: final assistant text on
// stdout, errors on stderr, nothing else.
type plainSink struct{ out, err io.Writer }

func (p *plainSink) Text(s string)  { _, _ = io.WriteString(p.out, s) }
func (p *plainSink) Error(e error)  { fmt.Fprintln(p.err, "error:", e) }
func (p *plainSink) End()           { _, _ = io.WriteString(p.out, "\n") }
// all other Display methods: no-op
```

Check the real `Display` interface (`agent/sink.go`, `display/display.go`) for the full method list; copy the no-op style used by `responseCollector` in `internal/workflow/engine.go:709-735` (that file is deleted in issue 3, so copy the idea, not the import).

Other changes:

- `commands.go`: `consoleCmd`, `runCmd` display wiring (`display.NewMinimal()` line 497 -> `&plainSink{...}`), the `interactive` bool of `initCommon(cmd, connectMCP, interactive)`: keep (TUI passes true, run passes false), only remove the console call site.
- `tools.StartCronTicker` and background bash setup in `consoleCmd` disappear with it; the TUI path already has its own.
- `README.md`: line 17 ("Display modes"), line ~148 command table (`console`), line ~371 "minimal - Plain text output", lines 117-120 examples, line ~343 "console or TUI". Rewrite to "TUI".
- `AGENTS.md` layout row: `display/ | TUI, console and minimal frontends` -> `TUI`.
- `docs/`: `grep -rn "console\|minimal" docs/ README.md` and fix. `docs/tui-architecture.md` may say "Terminal".
- `Makefile` target `minimal` is a build-tag build (`noanthropic,nogemini`), NOT the display mode. Keep it; consider renaming in a separate issue (out of scope).
- Comments in `agent/sink.go`, `agent/run_once.go`, `display/display.go`, `display/format.go`, `display/terminal.go`, `tools/wait.go:319` name `Minimal`/`Terminal`; reword.

Tasks:

1. `grep -rnE "NewMinimal|NewTerminal|display\.(Minimal|Terminal)|runInteractive|interactiveState|consoleCmd" --include='*.go' .`
2. Delete the console command and files; build; move helpers that the TUI still needs.
3. Implement `plainSink`, swap into `runCmd`.
4. Fix docs and comments; add CHANGELOG.

Tests to write:

- `TestPlainSinkWritesTextToStdoutOnly` (`prompt_sink_test.go`): feed `Text("hi")`, `ToolCallStart("bash")`, `End()`; assert stdout is `"hi\n"` and stderr empty.
- `TestPlainSinkErrorGoesToStderr`: `Error(errors.New("x"))`; stdout empty, stderr contains `x`.
- `TestConsoleCommandRemoved` (`commands_test.go` or existing `main_test.go`): `rootCmd.Find([]string{"console"})` returns the root command (cobra falls back to root when not found) or an error; assert no command named `console` among `rootCmd.Commands()`.
- Keep `prompt_finish_test.go` green (it covers `runPrompt` with a sink).

Acceptance:

- [ ] `grep -rnE "NewMinimal|NewTerminal|runInteractive|consoleCmd" --include='*.go' .` is empty.
- [ ] `tyci --help` lists no `console`.
- [ ] `tyci run --prompt "say hi"` prints only the answer on stdout (manual runbook 7.3).
- [ ] `tyci tui` starts and answers a prompt.
- [ ] README, AGENTS.md, docs have no mention of console/minimal/normal modes.
- [ ] CHANGELOG `### Removed` entry.
- [ ] Build, tests, tagged tests, lint green.

### 5.3 Issue 2: refactor(cli): remove /model, the --model session switch and agent presets

Files and symbols to delete:

- `/model` in the console: gone with issue 1 (`interactive.go:237-358`). Check it is really gone.
- TUI: `updateModel`, `drainModelChanges` in `tui_mode.go:169-232` (and their call sites), the `/model` resume restore at `tui_mode.go:228` (`cond.SwitchModel(summary.Provider+"/"+summary.Model)`: delete it; a resumed session runs on `default_model` and the recorded model is ignored), `display/tui_keys.go:117,204` (`openModelPicker`), `display/tui_picker*.go` model parts (the picker is also used for `/resume`: delete only the model picker; check `tui_picker_view.go`), `TUI.ModelChanges()` (`display/tui_api_methods.go`, `tui_api.go:261`), favorites/default-model callbacks in `display.NewTUI` signature (`commands.go:603-622`), tests `display/tui_picker_test.go` model cases, `display/tui_sidebar_test.go` and `display_test.go` that build `NewTUI` with these args (signature change: fix call sites).
- `conductor`: `SwitchModel`, `ModelResolver`, `ErrNoResolver`, `Options.Resolver`, field `resolver` (`conductor/conductor.go`), related tests in `conductor/conductor_test.go`. `catalog_resolver.go` and `catalog_resolver_test.go` entire files. `newConductor` loses its `resolver` parameter.
- Flags: `--model`, `--agent` in `commands.go:62-63`; reading in `initCommon` (lines 247-252, 287) and `tuiCmd` (594-597); completions `completeProviderModels`, `completeAgents`, `RegisterFlagCompletionFunc` lines 508-509 (check if `completions.go` still has users; `modelJSONPath()` may be used elsewhere).
- Presets: `agentCmd` and subcommands (`commands.go:820-990`, `agentSetFallbackValidArgs`), `agent/agents.go` preset parts (`LoadAgents`, `SetAgent`, `GetAgent*`, `SetFallback`, `GetFallbackModels`, `DeleteAgent`, `ListAgents`, `AllAgents`, `ResolveModel`, `DisplayAgents`, `SetLocal`, `DeleteLocal`, `ConfigPath`, `IsLocalConfig`, `AgentEntry`, `Agents`, `localConfigPath`, `globalConfigPath`), `agent/agents_test.go` matching tests. KEEP in `agent/`: whatever v0.3.0 config loading and the kept getters use (`GetMaxTokens`, `GetAutoCompactPercent`, `GetSidebarVisible`, `SetSidebarVisible`, `GetDefaultModel`). Do a `grep` per symbol; move kept ones to `agent/config.go` if `agents.go` becomes empty.
- `agent sync` (`agentSyncCmd`): the whole `agent` command group is deleted, including `sync`. Keep `internal/agentdefs` and `internal/agentdefs/builtin/*.md` untouched (the `subagent` tool still uses them).
- `.tyci/model.json`: delete `localModelJSONPath` (`commands.go:101-109`), switch `registerProviders` to `providers.RegisterProvidersFromConfig(connect.ModelJSONPath())`, delete `providers.RegisterProvidersFromConfigMerged` and `providers.MergeModelEntries` (`providers/config.go`) and their tests (`providers/provider_test.go`, `providers_test.go`). `~/.tyci/model.json` (global, written by `tyci connect` and `provider add`) stays.
- `initCommon` model choice (`commands.go:244-262`): replace with

```go
model := agent.GetDefaultModel() // "default_model" from ~/.tyci/config.json (agent/config.go:24, :143)
if model == "" {
    return ..., fmt.Errorf("no model configured. Set \"default_model\" in ~/.tyci/config.json")
}
```

  Fallbacks: the preset fallback list is gone, so `cfg.Fallbacks` stays unset for now. Role fallbacks come in v0.8.0 (async tools and roles in full); keep any role fallbacks that already exist. Check `main_fallback_test.go`, `commands_fallback_test.go`: delete tests of preset fallback resolution; keep `resolveFallbacksQuiet` only if the subagent path (`tools/subagent.go`) still uses it.
- README: sections about `--model`, `--agent`, `agents.json` (lines ~114-131, 157-163), `tyci agent` section, `.tyci/model.json` mentions.

Tasks:

1. Symbol greps: `grep -rnE "SwitchModel|ModelResolver|catalogResolver|ModelChanges|openModelPicker|LoadAgents|ResolveModel|GetFallbackModels|MergeModelEntries|localModelJSONPath|completeAgents|\"agent\"\\)" --include='*.go' .`
2. Remove runtime switch (TUI, conductor) first; build.
3. Remove flags and `initCommon` logic; replace with the `default_model` snippet; build.
4. Remove `agent` command group and preset code; build.
5. Remove `.tyci/model.json` merge; build.
6. Tests and docs; CHANGELOG with 3 bullets (one per removed thing) plus a note: "Existing `agents.json` and `.tyci/model.json` files are ignored."

Tests to write:

- `TestInitCommonNoDefaultModel` (`commands_model_test.go`): temp `HOME` with empty config; run `initCommon` on a cobra cmd; assert error text contains `default_model`.
- `TestInitCommonUsesDefaultModel`: temp `HOME` with `config.json` `{"default_model":"<registered test provider>/<model>"}`; assert returned `modelName`.
- `TestRootHasNoModelOrAgentFlag`: `rootCmd.PersistentFlags().Lookup("model") == nil` and same for `agent`.
- `TestAgentCommandRemoved`: no `agent` command among `rootCmd.Commands()`.
- `TestLocalModelJSONIgnored` (`providers` or `commands_*_test.go`): write `<tmp>/.tyci/model.json` with a custom model, `chdir` there, call `registerProviders()`; assert `providers.FindModel` does not find it.
- Keep: `conductor` tests for everything except `SwitchModel`.

Acceptance:

- [ ] Greps from task 1 return nothing (except CHANGELOG).
- [ ] `tyci --model x tui` fails with `unknown flag: --model`.
- [ ] `tyci tui` starts using `default_model`; Tab and model picker keys do nothing / are unbound; typing `/model` is sent as plain text or rejected like any unknown slash command (match existing unknown-command behaviour).
- [ ] `tyci run --prompt hi` works with `default_model`.
- [ ] A resumed session starts without a model switch.
- [ ] README/docs have no `--model`, `--agent`, `agents.json`, `.tyci/model.json`.
- [ ] Build, tests, tagged tests, lint green.

### 5.4 Issue 4: feat(cli): tyci workflow run|status|validate --json (A42)

Files to create:

- `workflowcmd.go` (new content, replaces what issue 3 deleted). Keep it thin: parse flags, call the runner, print JSON.
- `workflowcmd_test.go`.

Do NOT create a second runner. Use the v0.3.0 package (read its name from the code; expected something under `internal/workflow/` or `internal/runner/`). Needed API (if v0.3.0 names differ, adapt; if a function is missing, add it to the runner package in this issue, not in the CLI):

```go
// resolves embedded, .tyci/workflows, ~/.tyci/workflows (A4)
func Load(name string, dirs []string) (*Def, error)
func Validate(d *Def, roles RoleSet) []error   // unknown target state, undefined role (A30)
func Start(ctx context.Context, d *Def, p StartParams) (RunInfo, error)
func Status(runID string) (RunInfo, error)     // reads state.json
```

CLI sketch:

```go
type workflowResult struct {
    RunID     string         `json:"run_id,omitempty"`
    Workflow  string         `json:"workflow"`
    State     string         `json:"state,omitempty"`
    Status    string         `json:"status,omitempty"` // running|done|failed
    Visits    map[string]int `json:"visits,omitempty"`
    StateFile string         `json:"state_file,omitempty"`
    OK        *bool          `json:"ok,omitempty"`     // validate only
    Errors    []string       `json:"errors,omitempty"`
    Error     string         `json:"error,omitempty"`
}

func printResult(w io.Writer, jsonOut bool, r workflowResult) {
    if jsonOut {
        _ = json.NewEncoder(w).Encode(r)
        return
    }
    // short human text
}
```

Exit code 1 comes from returning an error from `RunE` (cobra default); do not call `os.Exit` inside `RunE` (breaks tests).

Flags: `--json` (bool), generic run parameters as the v0.3.0 runner takes them (no special `--issue` flag), `--dir` (project dir, default cwd; replaces the old `--dir`).

Tasks:

1. Read the v0.3.0 runner API and `state.json` schema. Write the three subcommands.
2. Trust: reuse `trust.Decide(projectRoot, false, nil)` as the old `workflowTrustedDirs` did (see `git show 400c5cc:workflowcmd.go`). An unknown project is untrusted; project-local `.tyci/workflows` is skipped with the warning from `warnProjectUntrusted(false)`.
3. README: add a "Headless CLI" section with the three commands, the JSON example and the exit-code table. Add docs to `docs/` only if v0.3.0 runbook exists.

Tests to write (use stub scripts and the v0.3.0 fake `Forge`/stub checks; no network):

- `TestWorkflowValidateOK`: valid def file; `--json`; output decodes, `ok == true`, exit 0.
- `TestWorkflowValidateUnknownTarget`: def with a transition to a missing state; `ok == false`, `errors` has one entry naming the state, exit code 1.
- `TestWorkflowValidateUndefinedRole`: agent state with an unknown role; error mentions the role, exit 1.
- `TestWorkflowRunDone`: workflow of one `check` state (stub script exits 0) -> `end`; `status == "done"`, `state_file` exists, exit 0.
- `TestWorkflowRunFailed`: stub check prints `fail` -> a failing end; `status == "failed"`, exit 1.
- `TestWorkflowStatusReadsStateFile`: write a `state.json`; `status <run-id> --json` returns it.
- `TestWorkflowJSONIsOneObject`: stdout has exactly one JSON value and warnings only on stderr.
- `TestWorkflowUntrustedProjectSkipsLocalWorkflows`: a project-local workflow with the same name as a builtin is not used in an untrusted project.

Acceptance:

- [ ] The three subcommands exist, `--json` output matches section 4.4.
- [ ] Exit codes 0 and 1 behave as in 4.4 (tests above).
- [ ] No second state machine in the code; `grep -rn "func.*Transition" workflowcmd.go` is empty.
- [ ] `go test -race ./... -count=1` green for the touched packages.
- [ ] README documents the commands.
- [ ] CHANGELOG `### Added` entry.

## 6. Testing strategy

Unit:

- Removal issues: the compiler and `unused` lint are the main tests. Add only the small regression tests named above (command/flag absent, new error text, `plainSink`).
- Issue 4: table-driven CLI tests that call `rootCmd.SetArgs(...)`, capture stdout/stderr buffers and decode the JSON. Use `t.TempDir()` for `HOME`; set `TYCI_*`/`HOME` env with `t.Setenv`.

Integration:

- Existing `main_*_test.go` and `wiring_*_test.go` must stay green. Some of them build conductors through `newConductor(..., resolver)` or `SwitchModel`: update call sites, delete only the tests whose subject was removed.
- `go test -race ./... -count=1` before opening each PR (concurrent code in `display/` and `conductor/` is touched).

Manual runbook (after the last issue, on a built binary):

```bash
make build
./tyci --help | grep -E "console|agent"            # expect no output
./tyci console;            echo $?                 # expect: unknown command, exit 1
./tyci --model x/y tui;    echo $?                 # expect: unknown flag: --model
./tyci run --prompt "say hi" 2>/dev/null           # expect: only the answer on stdout
./tyci workflow validate issue-to-merge --json     # expect: {"ok":true,...}
./tyci workflow validate /tmp/bad.json --json; echo $?   # expect: ok:false, exit 1
./tyci tui                                         # type a prompt, check the answer, check /model is not offered
grep -rnE "NewMinimal|NewTerminal|SwitchModel|LoadAgents|ResolveScript|MergeModelEntries" --include='*.go' .   # expect: nothing
```

Final check for the milestone: `bin/lint.sh && go build ./... && go test ./... -count=1 && go test -tags "noanthropic,nogemini" ./... -count=1`, and read the `### Removed` list in `CHANGELOG.md`: it must name every removed command, flag, file format and mode.

## 7. Risks and open questions

Risks:

- `tyci run` and cron. Cron jobs shell out to `tyci run` (`tools/cron.go:351` area). Removing `Minimal` carelessly breaks scheduled jobs. Covered by `plainSink` + `TestPlainSinkWritesTextToStdoutOnly`.
- Hidden helpers in `cmd_interactive.go`, `interactive.go` or `agent/agents.go` that the TUI and the tools still use. Mitigation: delete, build, move what the compiler asks for; never keep a whole old file.
- Lua engine vs check runtime (issue 3). If the v0.3.0 check runtime imports the engine, deleting it breaks the runner. Mitigation: the import check in 5.1.
- Merge conflicts between issues 1 and 2 in `commands.go`/`tui_mode.go`. Mitigation: strict order.

Open questions (for Piotr):

1. **`tyci run`.** Default: keep `tyci run --prompt` (cron uses it) and replace `display.Minimal` with a ~30-line plain sink (stdout text only). Confirm.
2. **`model.json` scope.** The plan removes `.tyci/model.json` (project-local). Proposal here: keep the global `~/.tyci/model.json` (written by `tyci connect` and `provider add`) because the provider catalog stays (A23/A48). Confirm.
3. **Agent presets vs markdown agent definitions.** "Agent presets" means `agents.json`/`.tyci.json` and the `tyci agent` group, all deleted. Default: keep the markdown definitions `~/.tyci/agents/*.md` (`internal/agentdefs`, the `subagent` `agent=` parameter, the `agents` tool) and decide about them later. Confirm.
4. **`--model` flag and resume.** Default: the `--model` startup flag goes (the plan says "the `--model` session switch"), and a resumed session uses `default_model` (the recorded model is ignored). Confirm.

## 8. Glossary

- **SDR**: software design record, this kind of page.
- **Console modes**: `minimal`, `normal`, `interactive`: the non-TUI ways to run tyci (`display.Minimal`, `display.Terminal`, `runInteractive`).
- **TUI**: the Bubble Tea terminal UI (`tyci tui`, `display/tui*.go`).
- **Preset / agent preset**: a named model entry in `~/.tyci/agents.json` or `.tyci.json`, selected with `--agent`, managed with `tyci agent ...`.
- **Role**: a v0.3.0 entry in `config.json` with `model` and `prompt`. Replaces presets for workflows.
- **Markdown agent definition**: `~/.tyci/agents/<name>.md`, used by the `subagent` tool (`internal/agentdefs`).
- **Lua workflow**: `.tyci/agents/<name>.lua` script run by `tyci workflow run` (removed in issue 3).
- **JSON workflow**: the v0.3.0 state machine (`check`, `agent`, `end` states, named transitions).
- **Check runtime**: sandboxed Lua (or bash) used by `check` states; it stays.
- **Conductor**: `conductor.Conductor`, the object that owns one conversation for a frontend.
- **Sink / Display**: the interface the agent loop writes events to (`agent/sink.go`, `display/display.go`).
- **`ci-ok`**: the required aggregate CI check on this repo.
- **A32 / A34e / A42**: decisions in the orchestrator plan: break and simplify with no compatibility layers; headless `tyci workflow run|status|validate --json`.
- **Note 14**: Piotr's note "TUI only": remove the console display modes.
