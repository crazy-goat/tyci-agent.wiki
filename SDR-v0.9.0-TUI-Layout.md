# SDR v0.9.0: TUI layout

- Status: Draft
- Date: 2026-10-05
- Home: [[Home]]
- Previous: [[SDR-v0.8.0-Async-Tools-and-Roles]]
- Next: [[SDR-v0.10.0-Milestone-Lifecycle]]

## 1. Context and goal

From v0.4.0 tyci keeps up to 3 workers in flight (3 parallel runs, each with a worker, a reviewer and sometimes a merge agent). Today the TUI shows one conversation and a right sidebar whose "Tasks" tab lists background jobs. A human cannot see at a glance which run is in which state, which agent is alive, or which agent missed its ping (A33b).

Milestone v0.9.0 (goal: "all runs and agents visible at once") adds three things:

1. A **left sidebar** with a tree of runs and agents. Each agent has a ping colour. It replaces the right sidebar "Tasks" tab (A19). Ctrl+B toggles it (A18).
2. **Top tabs**: `Chat` and `Roadmap` (A22). Alt+1..9 switches tabs (A18).
3. A **minimal agent log**: every tool call and every thinking block is exactly one line (note 15).

Exit criterion (from the plan): the left tree shows 3 workers with ping colours, and Ctrl+B and Alt+1..9 work.

What the user sees after the milestone:

```
 ~/work/tyci-agent  main                                          todos 2/5
 [1 Chat] [2 Roadmap]
+-------------------------+--------------------------------------------------+
| RUNS                    | > work on #212                                   |
| v #210 issue-to-merge   | tyci: starting runs for 3 issues (slots 3/3)     |
|   * worker     [green]  | tool  gh(issue view 212)               0.4s      |
|   * review     [green]  | thinking(Need to check the lock order...) 3.1s   |
| v #211 issue-to-merge   | tyci: #211 waits for CI (attempt 1/3)            |
|   * worker     [yellow] |                                                  |
| v #212 issue-to-merge   |                                                  |
|   * worker     [green]  |                                                  |
|   (done) #209  merged   |                                                  |
+-------------------------+--------------------------------------------------+
 opus 4.7 | idle | ctx 12k | $0.84
 > type a message (always goes to the orchestrator)
```

(`[green]` and `[yellow]` stand for coloured dots in the real UI.)

## 2. Scope and out of scope

In scope:

- Left sidebar (new column) with the run/agent tree and ping colours. Ctrl+B toggle, persisted visibility.
- Removal of the right sidebar "Tasks" tab. The right sidebar keeps Tokens and Sessions (A19: "keeps only stats").
- Tab strip (one row under the top bar) driven by a tab registry. Tabs: Chat, Roadmap. Alt+1..9 and mouse click.
- Roadmap tab: read-only list of roadmap items with status, linked issue and run state. No Enter-jump to the tree (optional later).
- One-line agent log (tool call = one line, thinking = one line) in the transcript viewer, plus the display rules.
- One config key for the tree toggle (A18 "configurable"). The tab prefix is hardcoded to Alt.

Out of scope:

- Roadmap editing (reorder, change status, publish, sync). The orchestrator plan sketches those keys; v4 only says "Roadmap view". Not in v0.9.0 (see open question 3).
- Decisions tab (a later milestone in the orchestrator plan; not in the v0.9.0 issue list).
- Planning tabs (v0.11.0), Review tab (last milestone).
- Chat badge for unread messages in other tabs (nice to have; not in the issue list).
- The watchdog, the pings and the bus themselves (v0.5.0, v0.7.0). v0.9.0 only **displays** them.
- Typed text always goes to the orchestrator chat (A22). v0.9.0 adds no per-agent input.
- Right-sidebar redesign. The sidebar is unchanged apart from the removed Tasks tab.

## 3. Background: current code

Package `display/` (Bubble Tea, `TuiModel`). All paths relative to the repo root `tyci-agent/`.

| What | Where | Today |
|---|---|---|
| Frame | `display/tui_view.go:32` `renderFrame` | Picks one overlay (history search, resume picker, todo modal, jobs modal, transcript viewer, subagent modal, btw, model picker) or the normal view. |
| Sidebar branch | `display/tui_view.go:~92` | If `m.sidebarActive`: `mainShadow()` narrows the width, then `lipgloss.JoinHorizontal(Top, mainBlock, sidebarBlock)`. Only one column on the right exists. |
| Main column | `display/tui_view.go:133` `renderMainColumn` | top bar, message region, status bar, jobs panel, queue panel, file-complete, input. Top bar is written at line 143. |
| Height | `display/tui_scroll.go:195` `visibleLines` = `height - input.Height() - 2` (the 2 rows are the top bar and the status bar); `:211` `messageRegionHeight` | A tab strip needs a third fixed row: `visibleLines = height - input.Height() - 3`. |
| Right sidebar | `display/tui_sidebar.go` (1012 lines) | Tabs `sidebarTabTokens/Sessions/Tasks` (`:55-60`). `openSidebar` `:92`, `closeSidebar` `:133`, `toggleSidebar` `:155`. |
| Sidebar width | `display/tui_sidebar_view.go:49` `sidebarColumnWidth` (2/5 of the width, min 36), `:81` `mainColumnWidth`, `:160` `mainShadow`, `:178` `dispatchShadow`, `:185` `sidebarLayout` | Single-sidebar geometry. `widthFinal` (`display/tui.go:~463`) stops double narrowing. |
| Tasks tab | `display/tui_sidebar.go:766` `sidebarTaskRow`, `:776` `sidebarTaskRows`, `:854` `buildSubagentTree`, `display/tui_sidebar_view.go:398` `renderSidebarTasks`, `:448` `formatSubagentRow` | Subagents tree from `jobs.Job.ParentID`, Bash jobs, Lua history. Cost rollup via `internal/ledger`. |
| Keys | `display/tui_keys.go:206` Ctrl+B = `openJobsModal`; `:212` Ctrl+T = `toggleSidebar`; `:204` Ctrl+P model picker; Tab / Shift+Tab switch model (`:16`) | Ctrl+B is **taken** by the jobs modal today (`display/tui_jobsmodal.go:13`). |
| Mouse | `display/tui_mouse.go:15` row 0 click (todos counter), `:30` status bar click opens the sidebar | Row 0 is the top bar. Hit tests assume the main column starts at x=0. |
| Persist | `agent/config.go:42` `SidebarVisible` (`sidebar_visible`), `agent/sidebar_config.go` `GetSidebarVisible/SetSidebarVisible` | One flag for the right sidebar. |
| Jobs | `jobs/job.go:45` `Job` (`ID`, `Kind`, `ParentID`, `Status`, `Question`, `StartedAt`...). Status values `running, done, failed, truncated, waiting_answer` (`jobs/job.go:13-17`) | Source of agents today. |
| Job updates to TUI | `display/tui_jobs_api.go:32` `forwardJobUpdates` | One goroutine reads the job event bus and calls `prog.Send`. After v0.7.0 it reads the new bus. |
| One-line blocks in chat | `display/tui_render_tool.go:13` `renderToolBlock`, `display/tui_render_thinking.go:58` `renderThinkingBlock`, `thinkingSummaryMaxLen = 60` (`:15`) | The main chat already shows each tool and thinking block as one collapsed line. |
| Subagent transcript | `transcript_viewer.go:70` `formatTranscriptLinesWithTodoAgent`, `display/tui_transcript.go:7` `TranscriptProvider`, `display/tui_transcript_view.go:11` | Builds one line per block but also prints `tool_result` lines (up to a cap) and 120-rune thinking lines. Available only for finished jobs ("ok is false when no transcript exists (still running ...)"). |

What does not exist yet (comes from earlier milestones, so v0.9.0 depends on it):

- Runs and run state: `internal/workflow` runner, `~/.tyci/runs/<repo>/<run>/state.json` (v0.3.0).
- Roadmap in memory and the orchestrator (`internal/orchestrator`) (v0.4.0).
- Agent pings (`agent.ping`) and missed pings (`ping.missed`) (v0.5.0), carried by the bus (v0.7.0, `tyci-message-bus.md` kinds table: `run.started/finished/failed`, `job.status`, `agent.ping`, `ping.missed`).
- Agent transcripts under `runs/<run>/agents` (v0.5.0).

Not verified: the exact Go names of the run and roadmap types (they do not exist yet). This SDR uses small interfaces so the TUI does not import those packages directly.

## 4. Design

### 4.1 Principle: the TUI shows, the bus tells

The tree is a **view** over messages. It owns no process logic. It rebuilds a flat `[]treeRow` from three inputs and nothing else:

1. `run.*` messages and the run snapshot (which runs exist, state name, issue number).
2. `job.status` (latest per job) for agent status and parent links.
3. `agent.ping` / `ping.missed` for the colour.

The TUI already receives bus messages through the single forwarding goroutine (`forwardJobUpdates`, `display/tui_jobs_api.go:32`). Keep that one goroutine and add a second message type for runs. Do not add tickers: the tree redraws on messages and on the existing status tick (`armStatusTick`) only.

### 4.2 Layout: two sidebars, tab strip

```
col 0                                                                col 79
+--------------------------------------------------------------------------+ row 0  top bar
| [1 Chat] [2 Roadmap]                                                     | row 1  tab strip (NEW)
+-----------+--------------------------------------+-----------------------+
| RUNS      | > work on #212                       | Tokens | Sessions     | rows 2..H-?
| v #210    | tyci: starting runs...               | (Tasks removed)       |
|  * worker | tool  gh(issue view 212)  0.4s       |                       |
+-----------+--------------------------------------+-----------------------+
| opus 4.7 | idle | ctx 12k                                                | status bar
| > type a message                                                         | input (shared)
+--------------------------------------------------------------------------+
```

Message region height: `visibleLines = height - input.Height() - 3` (top bar, tab strip, status bar).

Decisions:

- The tab strip and the sidebars sit **inside** the same frame. The tab strip is one full-width row. The left tree sits to the left of the main column, the right sidebar stays to the right.
- Left tree width: fixed, `clamp(width/5, 24, 36)` columns plus a 1-column right border. Config key `tui.left_sidebar_width` is not added (keep it simple).
- Narrow terminals: minimum main width stays 20. If both sidebars do not fit, **the right sidebar collapses first**, then the left one (orchestrator plan, section 5).
- The input is shared. In the Roadmap tab, typing still goes to the orchestrator chat (A22).
- Hardware scroll stays off while any sidebar or non-chat tab is active (`paintScrollBottom`, `tui_view.go:25`).
- Narrow terminal threshold: one constant `narrowCols = 40`. Below it both sidebars are hidden. Tests and acceptance criteria use this constant.

### 4.3 Geometry: one struct instead of copies

Today geometry is split between `sidebarColumnWidth`, `mainColumnWidth`, `sidebarLayout` and the mouse code. Add one small value computed once per frame:

```go
// display/tui_layout.go (new)
type frameLayout struct {
    leftW, mainW, rightW int // widths including borders; 0 = hidden
    mainX                int // screen x of the main column = leftW
    tabRow               int // always 1
    topRows              int // top bar + tab strip = 2
}

func (m TuiModel) frameLayout() frameLayout
```

Rules in `frameLayout()`:

1. `rightW = sidebarColumnWidth()` if the right sidebar is open, else 0 (existing function, `tui_sidebar_view.go:49`).
2. `leftW = leftColumnWidth()` if the left tree is open, else 0.
3. `mainW = width - leftW - rightW`. If `mainW < 20`: set `rightW = 0` and recompute. If still `< 20`: set `leftW = 0`.
4. `mainX = leftW`.

`mainColumnWidth()` becomes `frameLayout().mainW`. Everything that uses `msg.X` for the main column subtracts `mainX` (mouse, selection). Keep `mainShadow()` and `widthFinal` as they are; only the width value changes.

### 4.4 Left column in renderFrame

`renderFrame` (`display/tui_view.go:32`) gets the left column by extending its existing sidebar branch: `lipgloss.JoinHorizontal(lipgloss.Top, left, main, right)` using `frameLayout()`. The overlay list is not touched.

### 4.5 Tab registry

```go
// display/tui_tabs.go (new)
type tabProvider interface {
    Title() string                       // "Chat", "Roadmap"
    Render(m TuiModel, w, h int) string  // content for the main column
    Update(m TuiModel, msg tea.Msg) (TuiModel, tea.Cmd, bool) // handled?
}

var tabRegistry = []tabProvider{chatTab{}, roadmapTab{}}
```

`m.activeTab int` (index into `tabRegistry`). `chatTab.Render` calls the existing message-region code. A new tab is added by appending one provider. No iota switch.

Tab strip rendering: `[1 Chat] [2 Roadmap]` where the active tab is highlighted. Mouse click on the strip (row 1) selects a tab: compute x ranges from the rendered labels (store them in the model like `sidebarTabAtX`, `tui_sidebar.go:622`).

### 4.6 Left tree data

```go
// display/tui_tree.go (new)
type pingState int

const (
    pingNone    pingState = iota // no ping expected (run node, finished agent)
    pingOK                       // green: last ping within the interval
    pingMissed                   // yellow: ping.missed, parent not yet reacted (A33b step 1)
    pingStuck                    // red: job status failed
    pingDone                     // grey: finished
)

type treeRow struct {
    Depth    int       // 0 = run, 1 = agent, 2 = child agent
    Kind     string    // "run" | "agent"
    ID       string    // run id or job id
    Label    string    // "#210 issue-to-merge" or "worker"
    State    string    // workflow state name for runs ("code", "ci"); job status for agents
    Ping     pingState
}

// RunSource is implemented in main; display never imports internal/workflow.
type RunSource interface {
    Runs() []RunInfo // snapshot, newest first, finished runs capped to the last 5
}
type RunInfo struct {
    ID, IssueTitle string
    Issue          int
    State          string // "code", "review", "ci", "ask", "done", ...
    Finished       bool
    Outcome        string // "merged", "failed", "stopped"
}
```

`buildTree()` (new, replaces the Subagents part of `sidebarTaskRows`):

1. For each `RunInfo`, add a depth-0 row.
2. Agents are `jobs.Job` with `Kind == jobs.KindSubagent`. Their run is found by a run id carried in the job record (see issue 1, step 2: add `RunID string` to `jobs.Job`, set from the agent state at spawn). Group agents under their run, then nest children by `ParentID` using the existing walk in `buildSubagentTree` (`tui_sidebar.go:854`). Keep its orphan handling (an agent without a run goes under a synthetic "ad-hoc" run row).
3. Compute `pingState` per agent:
   - job status done/truncated -> `pingDone`; failed -> `pingStuck`.
   - `ping.missed` outstanding for the agent -> `pingMissed`.
   - no outstanding `ping.missed` -> `pingOK` (the watchdog decides; the TUI never invents a miss).
4. Drop rows older than the cap: finished runs keep the last 5; their agents are collapsed (not shown).

Colours (lipgloss 256-colour codes, same palette as `jobStatusIcon`): ok green `42`, missed yellow `220`, stuck red `196`, done grey `245`, none default.

Row text: `<indent><dot> <label>  <state>`, truncated to the column width by `truncateToWidth`. A waiting-answer agent shows `asks: <question>` like `formatSubagentRow` does today (`tui_sidebar_view.go:448`) so it never reads as history.

Selection and keys when the tree is focused:

| Key | Action |
|---|---|
| Up / Down | move cursor over `treeRow`s |
| Enter on an agent | open the agent log (section 4.8) |
| Enter on a run | fold or unfold its agents |
| Esc or Ctrl+Left | return focus to the input |

Focus model: copy the existing `sidebarFocused` pattern (`tui_sidebar.go` header comment). New fields `leftActive`, `leftFocused`, `leftCursor`, `leftScroll`. Ctrl+Left from the main column walks into the left tree (mirror of Ctrl+Right into the right sidebar). Opening the tree defaults focus to the input.

### 4.7 Roadmap tab

```go
// RoadmapSource is implemented in main over the in-memory roadmap of internal/orchestrator.
type RoadmapSource interface {
    Items() []RoadmapItem // ordered
}
type RoadmapItem struct {
    Issue    int
    Title    string
    Status   string // "queued" | "running" | "blocked" | "done"
    Run      string // run id if running
    RunState string
}
```

Render as a table: `#issue  title  status  run-state`. Read-only in v0.9.0. Up/Down scroll. The tab redraws on `run.*` messages and roadmap events; no ticker.

### 4.8 One-line agent log (note 15)

Display rule for the agent log (the transcript viewer content of a subagent):

- A tool call is **one line**: `tool <name>(<short args>)  <duration>  ok|err`.
- A thinking block is **one line**: `thinking: <first 100 runes, whitespace collapsed>`.
- The short args summary in a tool line is capped at 100 runes.
- The model's own short note to the operator (the 1-2 sentence text before tools, put into the role prompts in v0.3.0) is shown as a normal text line.
- Tool **results** are not shown in the log by default (the result body is in the transcript file; a later key can expand it). The tool line already carries `ok` or `err`.

Implementation: a new `formatAgentLogLines(msgs []connector.Message) []string` next to `formatTranscriptLinesWithTodoAgent` (`transcript_viewer.go:70`), reusing `stripAnsiTranscript`. The existing function stays for other callers. Live view: the viewer today works only for finished jobs. For v0.9.0 the live log is read from the transcript file `runs/<run>/agents/<agent>.jsonl` (v0.5.0) and tailed on the status tick (250 ms) while the viewer is open. If the file is not there yet, the viewer shows `(no log yet)`. There is no in-memory fallback.

The system prompt part of note 15 (the 1-2 sentence note) belongs to the role prompts delivered in v0.3.0. Nothing to add here except a test that the formatter shows that note as one line.

### 4.9 State diagram: ping colour of one agent

```mermaid
stateDiagram-v2
    [*] --> ok: agent.started
    ok --> ok: agent.ping
    ok --> missed: ping.missed
    missed --> ok: agent.ping
    ok --> done: job done
    missed --> done: job done
    ok --> stuck: job failed
    missed --> stuck: job failed
    stuck --> [*]
    done --> [*]
```

### 4.10 Sequence diagram: a ping reaches the tree

```mermaid
sequenceDiagram
    participant W as worker agent
    participant B as bus
    participant F as TUI forwarder goroutine
    participant M as TuiModel (Update)
    participant V as View
    W->>B: Publish(agent.ping, key ping:worker-1)
    B-->>F: Ready()
    F->>B: Drain()
    F->>M: prog.Send(busMsg)
    M->>M: update treeState (last ping, ping state)
    M->>V: next frame
    V->>V: buildTree() -> row dot green
    Note over B,M: watchdog later publishes ping.missed -> row dot yellow
```

### 4.11 Config keys

Stored in `~/.tyci/config.json` (global) and `.tyci/config.json` (project override), same merge as `agent/config.go:101`.

```json
{
  "sidebar_visible": false,
  "left_sidebar_visible": true,
  "tui": {
    "keys": {
      "tree_toggle": "ctrl+b"
    }
  }
}
```

| Key | Default | Meaning |
|---|---|---|
| `left_sidebar_visible` | `true` when the orchestrator is on, else `false` | Persisted like `sidebar_visible`. Set on every toggle. |
| `tui.keys.tree_toggle` | `ctrl+b` | Toggle key for the left tree. Accepts `ctrl+<letter>` or `f1`..`f12`. Invalid value -> log a warning, use default. |

Tab keys are hardcoded to Alt+1..9 (Ctrl+digit is not reliably sent by terminals). No other keys. If a user needs another toggle key, `tree_toggle` covers it.

### 4.12 Error handling

- No run source set (tyci used without the orchestrator): the tree shows only ad-hoc subagents, same as the old Tasks tab. No error.
- No roadmap source: the Roadmap tab shows `Roadmap is not available in this session.`
- Unknown job in `agent.ping` (message for a job the tree has not seen): store the ping in a map; apply it when the job appears. Cap the map at 256 entries (drop oldest).
- Terminal narrower than `narrowCols` (40): both sidebars hidden, tab strip truncated to `1 2`. No panic; test it.
- `Alt+N` for a tab index that does not exist: ignore.
- Transcript file unreadable: viewer shows `(log unavailable: <err>)`.

### 4.13 Security notes

- The tree and the log show text from agents and from issues. Strip control characters and ANSI with the existing `display/tui_sanitize.go` before rendering (the same as chat blocks). The one-line formatter must call `stripAnsiTranscript` on every field.
- Secrets: transcripts are redacted when written (v0.5.0 A12/A56). The viewer must read only that redacted file, never the live in-memory messages (no fallback).
- The TUI never sends commands to agents from the tree. No kill or restart key in v0.9.0 (A16/A17 spirit: the TUI only shows; the orchestrator acts).

## 5. Removed in this milestone

- Right sidebar "Tasks" tab (A19): `sidebarTabTasks`, `sidebarTaskRows`, `sidebarTaskJobRows`, `renderSidebarTasks`, `sidebarResumeSubagentRow` use, the Bash and Lua groups. Lua run history in the Tasks tab goes away with it (open question 2). CHANGELOG lists the removal (A32).

## 6. Implementation plan

Three issues, in this order (issue 2 depends on the geometry work done in issue 1; issue 3 depends on issue 1 for step 4 only (Enter on an agent row) and is otherwise independent).

Suggested internal order for the whole milestone: (a) `frameLayout`, (b) left tree, (c) tab strip, (d) roadmap, (e) agent log.

### 6.1 Issue: `feat(tui): left tree of runs and agents with ping colours (A33b), replacing the Tasks tab (A19)`

Files:

- Create `display/tui_layout.go`, `display/tui_tree.go`, `display/tui_tree_view.go`.
- Change `display/tui_view.go`, `display/tui_sidebar.go`, `display/tui_sidebar_view.go`, `display/tui_keys.go`, `display/tui_mouse.go`, `display/tui_update.go`, `display/tui.go`, `display/tui_jobs_api.go`, `display/tui_jobsmodal.go`, `jobs/job.go`, `agent/config.go`, `agent/sidebar_config.go`, `CHANGELOG.md`, `README.md`.
- Delete the Tasks code listed in section 5 and its tests that only cover Tasks.

Steps:

1. **Geometry.** Add `frameLayout()` (section 4.3). Make `mainColumnWidth()` return `frameLayout().mainW`. Keep `sidebarColumnWidth()`. Add `leftColumnWidth()`:
   ```go
   func (m TuiModel) leftColumnWidth() int {
       w := m.width / 5
       if w < 24 { w = 24 }
       if w > 36 { w = 36 }
       return w + 1 // right border
   }
   ```
2. **Run id on jobs.** Add `RunID string` to `jobs.Job` (`jobs/job.go:45`), set once at Start from the spawn context (same way `ParentID` is set from `tools.JobIDCtxKey`). In v0.3.0 the agent state already creates the subagent for a run; pass the run id through the context key `tools.RunIDCtxKey` (new, next to `JobIDCtxKey`). Empty for ad-hoc subagents.
3. **Tree builder.** Create `tui_tree.go` with `treeRow`, `pingState`, `RunSource`, `buildTree()`. Reuse the walk from `buildSubagentTree` by moving it (do not copy it): `buildSubagentTree` is then called by `buildTree` per run. Keep `rollupJobCost` for the cost shown on a run row (`$0.42`).
4. **Ping state storage.** Add to the model a pointer-held struct (it survives Bubble Tea value copies, like `messageRegionCache`):
   ```go
   type treeState struct {
       mu     sync.Mutex
       pings  map[string]time.Time // job id -> last agent.ping
       missed map[string]bool      // job id -> ping.missed outstanding
   }
   ```
   Add `type busPingMsg struct{ Agent string; At time.Time }` and `busPingMissedMsg{ Agent string }`. In `tui_jobs_api.go` extend the forwarder so that `agent.ping` and `ping.missed` messages become these Bubble Tea messages. Until v0.7.0/v0.5.0 land these messages simply never arrive (all agents show green while running). Handle both in `Update` (`tui_update.go`).
5. **Rendering.** `tui_tree_view.go`: `renderLeftColumn()` using the same lipgloss box style as the right sidebar (border on the right side, `Padding(0,1)`), a header `RUNS`, rows from `buildTree()`, selected row highlighted with `rowStyle` (`tui_sidebar_view.go:391`). Update `renderFrame` (`tui_view.go:32`) to `lipgloss.JoinHorizontal(lipgloss.Top, left, main, right)` using `frameLayout()`.
6. **Keys.** In `tui_keys.go`: replace the Ctrl+B case (`:206`) with `toggleLeftSidebar()`, using the hardcoded default `ctrl+b` (the config key comes in issue 2). Add Ctrl+Left to walk into the tree. The jobs modal (old Ctrl+B) becomes reachable only through the local slash command `/jobs` added in `handleLocalSlashCommand` (`tui_keys.go:~110`) (open question 1).
7. **Persist.** Add `LeftSidebarVisible bool` (`left_sidebar_visible`) to `agent/config.go` next to `SidebarVisible` (`:42`) with merge logic like `:101`, and `Get/SetLeftSidebarVisible` in `agent/sidebar_config.go`.
8. **Remove Tasks.** Delete `sidebarTabTasks` and its helpers; `sidebarTabCount` becomes 2. Fix `sidebarSwitchTab`, `sidebarActivateRow`, `sidebarSelectable`, `sidebarRowCount`. Update docs: `README.md` key table, `CHANGELOG.md` "Removed: right sidebar Tasks tab".
9. **Mouse.** In `tui_mouse.go`, subtract `frameLayout().mainX` from `msg.X` for main-column hits (selection, tool-block click). A click inside the left column selects the row under it.

Code sketch for the dot:

```go
func pingDot(p pingState) string {
    switch p {
    case pingOK:     return lipgloss.NewStyle().Foreground(lipgloss.Color("42")).Render("●")
    case pingMissed: return lipgloss.NewStyle().Foreground(lipgloss.Color("220")).Render("●")
    case pingStuck:  return lipgloss.NewStyle().Foreground(lipgloss.Color("196")).Render("●")
    case pingDone:   return lipgloss.NewStyle().Foreground(lipgloss.Color("245")).Render("○")
    }
    return " "
}
```

Tests (file `display/tui_tree_test.go`, `display/tui_layout_test.go`):

- `TestFrameLayout_BothSidebars`: width 160 -> `leftW+mainW+rightW == 160`, `mainX == leftW`.
- `TestFrameLayout_NarrowCollapsesRightFirst`: width 70 with both open -> `rightW == 0`, `leftW > 0`, `mainW >= 20`.
- `TestFrameLayout_VeryNarrow`: width below `narrowCols` (40) -> both 0, no panic.
- `TestBuildTree_ThreeWorkersThreeRuns`: three `RunInfo` + three jobs with `RunID` -> 3 run rows, each with 1 agent child at depth 1.
- `TestBuildTree_OrphanAgentGoesToAdHoc`: job with empty `RunID` -> synthetic ad-hoc row.
- `TestBuildTree_PingColours`: job ok -> `pingOK`; after `busPingMissedMsg` -> `pingMissed`; after `busPingMsg` -> `pingOK`; failed job -> `pingStuck`; done -> `pingDone`.
- `TestBuildTree_FinishedRunsCapped`: 8 finished runs -> only the last 5 shown.
- `TestBuildTree_WaitingAnswerShowsQuestion`: row text starts with `asks:`.
- `TestRenderLeftColumn_Width`: every rendered line has display width equal to `leftW` (use `lipgloss.Width`).
- `TestCtrlB_TogglesLeftTree`: key sequence toggles `leftActive` and persists via a stubbed setter; transcript cache invalidated (`invalidateAllBlockLineCounts` called, check wrap width changes).
- `TestSidebarTabs_NoTasks`: `sidebarTabCount == 2`; no tab named "Tasks".
- `TestMouse_ClickMainColumnWithLeftOpen`: a click at `x = mainX + 3` hits the same block as `x = 3` with the tree closed.
- `TestTreeState_PingBeforeJob`: ping for an unknown job is applied when the job appears; map capped at 256.

Acceptance criteria:

- [ ] With 3 runs and 3 workers (fake `RunSource` plus fake jobs) the left tree shows all 3 with the right ping colours.
- [ ] Ctrl+B toggles the tree; visibility survives a restart (`left_sidebar_visible`).
- [ ] The right sidebar has Tokens and Sessions only; the Tasks tab code is gone (`grep -rn sidebarTabTasks display/` is empty).
- [ ] Chat text wraps correctly after each toggle (no stale wrap).
- [ ] Narrow terminal: right sidebar collapses first; no panic below `narrowCols` (40).
- [ ] `go build ./...`, `bin/lint.sh`, `go test -race ./... -count=1` are green.
- [ ] CHANGELOG lists the removed Tasks tab and the Ctrl+B change; README key table updated.

### 6.2 Issue: `feat(tui): top tabs with Chat and the Roadmap view (A22), Ctrl+B and Alt+1..9 (A18)`

Files:

- Create `display/tui_tabs.go`, `display/tui_tab_roadmap.go`.
- Change `display/tui_view.go`, `display/tui_scroll.go`, `display/tui_keys.go`, `display/tui_mouse.go`, `display/tui_update.go`, `display/tui.go`, `agent/config.go`, `README.md`, `CHANGELOG.md`, and the tests that count rows.

Steps:

1. **Tab registry** (section 4.5). Add `activeTab int` to `TuiModel`. `chatTab.Render` wraps the existing `buildMessageRegionCached`.
2. **Tab strip row.** In `renderMainColumn` (`tui_view.go:133`) write the strip right after the top bar (`:143`). In `visibleLines()` (`tui_scroll.go:195`) change `input.Height() - 2` to `input.Height() - 3`. Update `statusBarY()` and the mouse row constants (row 0 top bar, row 1 tab strip, content starts at row 2).
3. **Switch keys.** In `handleGlobalKey` (`tui_keys.go:~190`) add:
   ```go
   if msg.Type == tea.KeyRunes && msg.Alt && len(msg.Runes) == 1 {
       if r := msg.Runes[0]; r >= '1' && r <= '9' {
           return true, m.switchTab(int(r-'1')), nil
       }
   }
   ```
   `switchTab` ignores an index beyond `len(tabRegistry)`.
4. **Key config.** Read `tui.keys.tree_toggle` once at start into the model (`agent/config.go`, add a small `TUIConfig` struct). Unknown value -> warning in the log and the default. Issue 1 hardcodes `ctrl+b`; this step adds the config. The tab prefix is hardcoded to Alt.
5. **Roadmap tab.** `roadmapTab.Render` draws the table from `RoadmapSource.Items()`; width-aware truncation with `truncateToWidth`; sanitize titles. `Update` handles Up/Down. Add `TUI.SetRoadmapSource(RoadmapSource)` next to `SetSessionLister`; wire it in `main` when the orchestrator exists (v0.4.0). Without a source, show the fallback text.
6. **Input stays shared.** In any tab the textarea keeps focus and Enter submits to the orchestrator chat. Tab-specific keys (Up/Down in Roadmap) apply only when the input is empty, otherwise they go to the textarea (history). Test this.
7. **Mouse.** Click on row 1 selects the tab by x range.
8. **Update row-count tests.** Every test that hard-codes `height-2` for the viewport (see `display/tui_viewport_height_test.go`, `tui_topbar_test.go`, `tui_follow_bottom_test.go`) moves to `height-3`. The plan's name `TestRenderFrame_MsgHeightReducedByOne` does not exist in the code now (Not verified); add a test with a clear name instead (below).

Tests (`display/tui_tabs_test.go`):

- `TestTabStrip_RendersTitles`: row 1 contains `1 Chat` and `2 Roadmap`; the active one has the highlight style.
- `TestMessageRegionHeight_IncludesTabRow`: `messageRegionHeight()` is one less than before for the same terminal height.
- `TestAltDigit_SwitchesTab`: Alt+2 -> `activeTab == 1`; Alt+1 -> 0; Alt+7 (no such tab) -> unchanged.
- `TestTabClick_SwitchesTab`: click at the x of `2 Roadmap` on row 1 selects it.
- `TestRoadmapTab_RendersItems`: fake source with 3 items -> output has 3 issue numbers and their statuses.
- `TestRoadmapTab_NoSource`: shows the fallback text.
- `TestInputStaysShared_InRoadmapTab`: typing `hello` + Enter in the Roadmap tab submits `hello` to the chat path, not to the tab.
- `TestRoadmapTab_UpDownOnlyWhenInputEmpty`.
- `TestTreeToggleKey_ConfigInvalid`: bad `tree_toggle` -> default and a logged warning.
- `TestStatusBarY_WithTabStrip` and `TestMouse_TopBarRowStillOpensTodos` (row 0 unchanged).

Acceptance criteria:

- [ ] A tab strip row sits under the top bar; Chat is the default tab.
- [ ] Alt+1 and Alt+2 switch tabs; Alt+3..9 do nothing; clicking a tab switches it.
- [ ] The Roadmap tab shows items with status, issue, run state; it redraws when roadmap or run messages arrive.
- [ ] Typed text always goes to the orchestrator chat, in every tab (A22).
- [ ] Viewport height tests updated and green; no layout overflow at heights 10, 24, 50.
- [ ] The tree toggle key is read from config.
- [ ] Lint, tests and `-race` green.

### 6.3 Issue: `feat(tui): one-line-per-tool and one-line-per-thinking subagent log (note 15)`

Files:

- Change `transcript_viewer.go` (add `formatAgentLogLines`), `display/tui_transcript.go` (live tail), `display/tui_tree.go` (Enter on an agent row opens the log), `display/tui_transcript_view.go` (title).
- Create `transcript_viewer_oneline_test.go`.

Steps:

1. **Formatter.**
   ```go
   // formatAgentLogLines returns one line per tool call and one line per
   // thinking block. Tool results are shown only as ok/err on the call line.
   func formatAgentLogLines(msgs []connector.Message) []string
   ```
   Build a map `toolCallID -> result status` first (scan `toolResult` blocks), then emit:
   - `thinking`: `thinking: ` + whitespace-collapsed text cut to 100 runes with `…`.
   - `toolCall`: `tool ` + `formatToolSummary(name, args)` + ` ok|err|…` (`…` while there is no result yet). The args summary is capped at 100 runes. Reuse the argument summarising logic of `formatToolCall` (`display/tui_render_tool.go:51`); if it is not importable from `main`, move it to a small shared function in `display` and call it from here (do not copy).
   - `text`: the model's note, newlines replaced by spaces, cut to 200 runes.
   - Everything passes through `stripAnsiTranscript`.
2. **Source.** `TranscriptProvider` (`display/tui_transcript.go:7`) keeps its signature. A new provider function reads `~/.tyci/runs/<repo>/<run>/agents/<agent>.jsonl` (path from v0.5.0), parses messages and calls `formatAgentLogLines`. No in-memory fallback.
3. **Live tail.** While the viewer is open for a running agent, on every status tick re-run the provider and replace `transcriptViewerLines` if the line count changed; keep the user's scroll offset (it is counted from the bottom, `tui_transcript_view.go`: `visibleStart = total - contentHeight - scroll`, so following the bottom is the default and works unchanged).
4. **Open from the tree.** Enter on an agent row calls the provider with the job id and `openTranscriptViewer(title, lines)` (`tui_transcript.go:26`). Title: `<run> / <agent>`.
5. **Chat blocks.** The main chat already shows tool and thinking blocks as collapsed single lines (`tui_render_tool.go:13`, `tui_render_thinking.go:58`); do not change them. Note in the PR that note 15 applies to subagent logs.

Tests (`transcript_viewer_oneline_test.go`):

- `TestFormatAgentLogLines_ToolCallOneLine`: a toolCall with a multi-line `bash` command -> exactly one line, no `\n`.
- `TestFormatAgentLogLines_ThinkingOneLine`: thinking with 5 lines and 400 chars -> one line, at most 100 runes + `…`.
- `TestFormatAgentLogLines_ResultStatus`: result without error -> line ends with `ok`; with `IsError` -> `err`; missing result -> `…`.
- `TestFormatAgentLogLines_NoResultBodies`: the output never contains the result text.
- `TestFormatAgentLogLines_StripsANSI`: input with `\x1b[31m` -> no escape bytes in output.
- `TestFormatAgentLogLines_OperatorNote`: a text block of 2 sentences -> one line.
- `TestFormatAgentLogLines_LongArgsTruncated`: 10 KB argument -> args summary is at most 100 runes.
- Display side: `TestTranscriptViewer_LiveTailKeepsScroll` (lines grow from 10 to 12; with scroll offset 0 the view shows the new last line; with offset 3 the same lines stay visible).
- `TestTree_EnterOnAgentOpensViewer`.

Acceptance criteria:

- [ ] In the agent log every tool call and every thinking block is exactly one line.
- [ ] A running agent's log updates while the viewer is open.
- [ ] Enter on an agent row in the left tree opens its log.
- [ ] No ANSI or control characters reach the terminal from agent output.
- [ ] Lint, tests and `-race` green.

## 7. Testing strategy

Unit (no terminal needed; the display tests build a `TuiModel` and call `Update` / `renderFrame`, see `display/tui_test.go`):

- Layout maths: widths, collapse order, mouse offsets.
- Tree building from fake `RunSource` and fake jobs; ping transitions.
- Tab switching and shared input.
- Formatter for the agent log.

Integration:

- `display` test that feeds a recorded sequence of messages (run.started, three job.status, agent.ping, ping.missed) into `Update` and asserts the final `renderFrame()` text contains three run rows and one yellow dot (compare with ANSI stripped plus a separate colour check of the style code `220`).
- A render-width invariant test: for widths `narrowCols`..200 and every combination of (left, right) open, every line of `renderFrame()` has `lipgloss.Width <= width`.

Commands:

```bash
go build ./...
go test ./display/... -count=1
go test -race ./... -count=1
go test -tags "noanthropic,nogemini" ./... -count=1
bin/lint.sh
```

Manual runbook (needs v0.4.0 runs, or a stub):

1. `make build && ./tyci` in a test repo with 3 `accepted` issues (needs v0.4.0 runs; otherwise rely on the integration test).
2. Press Ctrl+B. The left tree opens; press it again. It closes. Restart tyci: it keeps the last state.
3. Press Alt+2 (Roadmap), Alt+1 (Chat). Type a message in the Roadmap tab and check it appears in the Chat tab.
4. Resize the terminal from 160 to 60 columns: the right sidebar closes first (`Ctrl+T` open state is restored when you widen again).
5. Stop one worker's pings (kill its process group) and wait for `ping.missed` (2 missed ping intervals, about 10 min with the default 5 min): its dot turns yellow. This is separate from the 3-min watchdog.
6. Select an agent row, press Enter: the log shows one line per tool and per thinking block and grows live.
7. Try `TYCI_TUI_MOUSE=0` and check the keyboard works without the mouse.

macOS check: Alt+digit may send special characters unless the terminal is set to "Use Option as Meta". Test in Terminal.app, iTerm2 and one Linux terminal. Document the setting in README.

## 8. Risks and open questions

1. **Ctrl+B conflict.** Ctrl+B opens the jobs modal today (`tui_keys.go:206`). The plan (A18) gives it to the left tree. Decision in this SDR: Ctrl+B toggles the left tree and the jobs modal moves to `/jobs` (kept as default). Confirmation question for Piotr.
2. **Lua run history and Bash jobs** disappear with the Tasks tab (the plan says "replacing the Tasks tab"). Proposal: Bash jobs are reachable under `/jobs`; Lua history is dropped. Confirm.
3. **Roadmap tab depth.** The orchestrator plan lists edit keys (reorder, publish, sync, start run). v4 says "Roadmap view". This SDR makes it read-only. Confirm; editing would be a later issue.
4. **Ping colour set.** Plan: "missed -> yellow". Red and grey are added here for failed and finished. Red means job status failed only.
5. **Alt+digit on macOS** depends on terminal settings. Not verified. Tabs have mouse click as a second path.
6. **Dependency on unbuilt code.** `RunSource`, ping messages and agent transcript paths come from v0.3.0, v0.5.0 and v0.7.0. Their exact types are Not verified. If a name differs, only the adapter in `main` changes (the interfaces in `display` stay).
7. **Test name in plan.** `TestRenderFrame_MsgHeightReducedByOne` is cited in `tyci-orchestrator-plan.md` but was not found in the code. Not verified; new test written instead.
8. **Live log source.** Reading the redacted transcript file means the log lags by one write. Acceptable; confirm.

## 9. Glossary

- **A18, A19, A22, A33b, note 15**: decision and note ids in `tyci-orchestrator-plan.md` and `tyci-plan-v4.md`.
- **Agent**: a model session with a role (worker, review, ...), run as a subagent job in a worktree.
- **Run**: one execution of a workflow (for example issue-to-merge) for one issue. Has `state.json`.
- **Bus**: the typed message bus (`package bus`) from v0.7.0.
- **Ping**: a small automatic heartbeat built from tool calls (A33). **Missed ping**: `ping.missed` arrives after 2 missed intervals (default interval 5 min, so about 10 min); shown yellow.
- **Left tree**: the new left sidebar. **Right sidebar**: the existing Tokens/Sessions column (Ctrl+T).
- **Tab strip**: the row under the top bar with Chat and Roadmap.
- **Roadmap**: the ordered list of issues from the lowest open milestone, kept in memory by the orchestrator (A14).
- **Shadow model (`mainShadow`)**: a copy of `TuiModel` with a narrowed width used to render the main column next to a sidebar.
- **Orchestrator**: the top-level chat agent that starts workflows and talks to the user.
