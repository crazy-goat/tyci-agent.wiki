# SDR v0.13.0: Semi-auto mode (human review)

Status: **Draft**. Date: 2026-10-05.
Links: [[Home]] | previous: [[SDR-v0.12.0-Daemon-and-Later]] | next: none (last milestone)

## 1. Context and goal

In auto mode the LLM `review` agent is the only reviewer before CI and merge. Piotr wants an optional human gate (plan v0.13.0, 2026-10-05).

After this milestone the user sees:
- With `mode: semi`, after `review` ACCEPT the run stops in a new state `human_review`.
- A review tab in the TUI shows the changed files on the left and the diff in the centre.
- The user puts comments on lines, optionally writes a general request in a prompt box, and presses "fix comments". The worker fixes it live and the diff refreshes.
- Accept moves the run on to `ci`. Decline needs a reason.

Exit criterion (plan): a human comments on lines, presses "fix comments", the LLM fixes them live, and accept or decline (with a reason) moves the workflow.

## 2. Scope / out of scope

In scope: `mode: auto | semi` config; `human_review` state; review tab (file tree, unified and side-by-side diff, line comments, prompt box); fix-comments action; Accept; Decline with reason.

Out of scope:
- Posting the comments to the GitHub PR (the PR does not exist yet at this point; the state sits before `push`/`ci`, see open question 2).
- Several human reviewers, comment threads or replies.
- Syntax highlighting (plain +/- colours only).
- Editing code by hand in the tab.
- Semi mode for roles other than the workflow state `human_review`. (Plan says "per workflow or role"; this SDR implements per workflow only. Per-role is open question 3.)

## 3. Background: current code

| Where | What |
|---|---|
| `display/tui.go`, `display/tui_view.go`, `tui_update.go`, `tui_keys.go` | Bubble Tea (`go.mod`: bubbletea v1.3.10) TUI: one model, view and key handling. |
| `display/tui_modal.go`, `tui_modal_view.go` | Modal viewer with its own keys; the nearest pattern for a full-screen sub-view. |
| `display/tui_sidebar.go`, `tui_sidebar_view.go` | Right sidebar with a Tasks tab (planned removal in v0.9.0). |
| `display/tui_input.go`, `tui_input_wrap.go` | The prompt input box; reuse it for the bottom box. |
| `tui_mode.go:129` `runTUI` | Wires the conductor and the TUI. |
| `internal/workflow/engine.go` | Today a Lua engine. The v0.3.0 JSON runner (state machine, `max_visits`) replaces it; Issue 1 adds `mode` and `human_review` to that runner. |

Planned (earlier SDRs, may differ in code):
- v0.3.0: JSON state machine, states `check_done -> code -> review -> push -> ci -> merge`, each with `max_visits`. Worker runs in a worktree under `~/.tyci/worktrees`.
- v0.9.0: top tabs (Chat, Roadmap) and a left tree of runs. The review tab is one more top tab, opened for a run in `human_review`.
- Bus (v0.7.0): the run publishes "run entered human_review"; the TUI subscribes. Run state is also JSON on disk, so a restart can show the tab again.

## 4. Design

### 4.1 Config and state

```json
{
  "workflows": {
    "issue-to-merge": { "mode": "semi" }
  }
}
```

`mode` default is `auto` (no change in behaviour). In `semi`, the engine inserts the state after `review` ACCEPT:

```mermaid
stateDiagram-v2
  review --> human_review: ACCEPT (mode semi)
  review --> push: ACCEPT (mode auto)
  human_review --> code: fix comments
  code --> human_review: worker done (no LLM review)
  human_review --> push: Accept
  human_review --> code: Decline + reason (proposed)
```

After "fix comments" the worker changes the code and the run returns straight to `human_review`, **without** the LLM review: the human is the reviewer and sees the fix at once ("live"). The loop counts as a visit of `code` against `max_visits` (default 3).

Accept goes to `push` (decision): `push` must come before `ci`, so the plan's "next state (ci)" means push, then ci.

### 4.2 Data

Stored in the run directory as `human_review.json`:

```go
type Comment struct {
    ID   int    `json:"id"`
    File string `json:"file"`          // path relative to repo root
    Line int    `json:"line"`          // line number in the NEW file
    Side string `json:"side"`          // "new" (default) or "old" for deleted lines
    Text string `json:"text"`
    Done bool   `json:"done"`          // set after a fix round
}

type HumanReview struct {
    Round    int       `json:"round"`
    Comments []Comment `json:"comments"`
    Prompt   string    `json:"prompt"`   // general request, may be empty
    Decision string    `json:"decision"` // "", "accept", "decline"
    Reason   string    `json:"reason"`
}
```

```json
{ "round": 1,
  "comments": [ { "id": 1, "file": "internal/x/x.go", "line": 42, "side": "new", "text": "handle the nil case", "done": false } ],
  "prompt": "also add a test", "decision": "", "reason": "" }
```

Diff source: `git diff <default-branch>...HEAD` in the run's worktree (argv only: `exec.Command("git", "-C", wt, "diff", "--no-color", "-U3", base+"...HEAD")`). Parse into:

```go
type FileDiff struct { Path string; Status string; Hunks []Hunk } // Status A/M/D/R
type Hunk struct { OldStart, NewStart int; Lines []DiffLine }
type DiffLine struct { Kind byte; Old, New int; Text string } // ' ', '+', '-'
```

Package: `internal/diffview` (parser, pure, no TUI). Binary files: shown as "binary file, not reviewable".

Fix prompt sent to the worker (built in Go, one function `BuildFixPrompt(HumanReview) string`):

```
A human reviewed your change. Fix these comments. Do not change anything else.
General request: <prompt>
- internal/x/x.go:42 (new): handle the nil case
```

After the worker commits, mark comments `Done`, `Round++`, recompute the diff, post a `diff_changed` message to the tab.

### 4.3 Sequence

```mermaid
sequenceDiagram
  participant E as engine
  participant T as review tab
  participant W as worker
  E->>T: run X entered human_review
  T->>T: load diff (git diff), show tree
  loop until decision
    T->>T: Insert adds comments, user types prompt
    T->>E: FixComments{comments, prompt}
    E->>W: BuildFixPrompt in the same worktree
    W-->>E: done (commit)
    E->>T: diff_changed (refresh)
  end
  T->>E: Accept
  E->>E: next state (push)
  Note over T,E: or Decline{reason} -> code
```

### 4.4 Review tab mockups (ASCII)

Unified view (default):

```
 Chat | Roadmap | Review #42                                         round 1
+-- Files (3) --------+-- internal/x/x.go ----------------------- unified [u|s] -+
| M internal/x/x.go 2*| @@ -38,6 +38,9 @@ func Load()                              |
|   internal/x/x_te.. |  38   38   cfg, err := read(path)                        |
| A docs/x.md         |  39   39   if err != nil {                               |
|                     |  40        -    return nil                               |
|                     |       40   +    return nil, err                          |
|                     |  41   41   }                                             |
|                     |>      42   +   v := cfg.Value        <- active line       |
|                     |   [c1] handle the nil case                               |
|                     |       43   +   return v, nil                             |
+---------------------+----------------------------------------------------------+
| Comments: x.go:42 handle the nil case                       (1 open)           |
+--------------------------------------------------------------------------------+
| > also add a test for the nil case_                                            |
+--------------------------------------------------------------------------------+
 [Tab] pane  [j/k] line  [Insert] comment  [s] side-by-side  [F] fix comments
 [A] Accept  [D] Decline (reason)  [Esc] back to chat
```
`*` after a file name = number of comments in that file.

Side-by-side view:

```
+-- Files (3) --------+-- internal/x/x.go ---------------------- side-by-side ---+
| M internal/x/x.go 2*|  old                         |  new                      |
|   internal/x/x_te.. |  38 cfg, err := read(path)   |  38 cfg, err := read(path)|
| A docs/x.md         |  40 return nil          [-]  |  40 return nil, err  [+]  |
|                     |                              |> 42 v := cfg.Value        |
+---------------------+------------------------------+---------------------------+
```

Comment input (Insert opens a one-line box under the active line; Enter saves, Esc cancels):

```
|>      42   +   v := cfg.Value                                                   |
|  comment> handle the nil case_                                                 |
```

Decline dialog (a modal, reason required; Enter on empty text is refused):

```
+---------------- Decline change #42 ----------------+
| Reason (required):                                 |
| > wrong approach, use the existing helper_         |
|                                                    |
|  [Enter] decline    [Esc] cancel                   |
+----------------------------------------------------+
```

### 4.5 Keys (minimum)

| Key | Action |
|---|---|
| Tab | switch pane: tree / diff / prompt box |
| j, k, Down, Up | move line (diff) or file (tree) |
| Enter on a file | open it |
| Insert, i | add or edit a comment on the active line |
| Delete | remove the comment on the active line |
| s | toggle unified / side-by-side |
| F | fix comments (needs at least one open comment or a non-empty prompt) |
| A | Accept |
| D | Decline (opens the reason dialog) |

Insert on macOS laptops has no key, so `i` does the same in the diff pane. Ctrl+I is not used (terminals send it as Tab). Mouse is optional.

### 4.6 Error handling and security

- `git diff` fails: show the error in the tab, keep the run in `human_review`, no decision possible until it loads.
- Worker fails during a fix: show the error in the bottom bar, comments stay open, user can retry or decline.
- Comment text and prompt go to the worker as data in the prompt. The worker role keeps its normal tool permissions; no new rights. Strip control characters from comment text before display (reuse `display/tui_sanitize.go`).
- File paths in comments come from the diff, never typed by the user. The path check guards a hand-edited `human_review.json`: `BuildFixPrompt` rejects paths that escape the repo (test `TestBuildFixPromptRejectsEscapingPath`).
- Decision is written to disk before the engine moves on, so a crash cannot lose it.
- A run waiting in `human_review` holds a worker slot (decision, simple): it counts against the worker limit.

## 5. Implementation plan

### Issue 1: feat(config): `mode: auto | semi`

Files: `internal/tyciconfig` (config struct and validation), `internal/flow` (the v0.3.0 JSON runner: state kinds and validation) and `tyci workflow validate`, embedded builtin `issue-to-merge`.

Tasks: add `mode` (default `auto`, error on other values); add `human_review` state type to the state machine with outcomes `accept`, `fix`, `decline`; engine routes `review` ACCEPT to `human_review` when mode is `semi`; `workflow validate` checks every `semi` workflow has a `human_review` state with all three outcomes mapped.

Tests:
- `TestModeDefaultsToAuto`; `TestModeRejectsUnknownValue`.
- `TestReviewAcceptGoesToPushInAuto`; `TestReviewAcceptGoesToHumanReviewInSemi`.
- `TestValidateSemiNeedsHumanReviewOutcomes`.

Acceptance:
- [ ] Auto behaviour unchanged (existing tests pass).
- [ ] Semi run stops and waits in `human_review` (state saved to disk, survives restart).

### Issue 2: feat(tui): review tab, file tree and diff

Files: create `internal/diffview/parse.go`, `display/tui_review.go`, `tui_review_view.go`, `tui_review_keys.go`; change `display/tui_view.go`/`tui_update.go` (tab routing), `tui_keys.go`.

Tasks:
1. `diffview.Parse(string) ([]FileDiff, error)`: handle added, deleted, renamed, binary, "\ No newline" lines.
2. `diffview.Git(ctx, worktree, base)` runs git (argv only).
3. Review model: tree list, selected file, scroll offset, active line index, mode (`unified|side`).
4. Render unified and side-by-side from the same `[]DiffLine`; side-by-side pairs `-` and `+` runs.
5. Tab opens when the engine message `run entered human_review` arrives; closes on decision.
6. Handle narrow terminals: below 100 columns force unified and shrink the tree to 18 columns.

Tests:
- `TestParseAddedModifiedDeletedRenamed`, `TestParseBinaryFile`, `TestParseNoNewlineMarker`, `TestParseLineNumbers`.
- `TestReviewViewUnifiedGolden`, `TestReviewViewSideBySideGolden` (compare with files in `testdata/`).
- `TestReviewToggleKeepsActiveLine`, `TestReviewNarrowTerminalFallsBackToUnified`.

Acceptance:
- [ ] Both views render the mockups above for a real worktree diff.
- [ ] Tree shows status letter and comment count per file.
- [ ] Scrolling a 5000-line diff stays responsive: `View()` renders only the visible lines (test `TestReviewViewRendersOnlyVisibleLines` with a 5000-line diff).

### Issue 3: feat(tui): Insert adds a comment on the active line

Files: `display/tui_review.go`, `tui_review_keys.go`; create `internal/humanreview/store.go` (load/save `human_review.json`, atomic write).

Tasks: Insert (and `i`) opens the one-line input under the active line; Enter saves a `Comment` (side from the line kind: `-` lines use `old`); Delete removes; comments listed per file in the bottom list and marked in the diff (`[c1]`); save to disk on every change; refuse comments on context-less header lines.

Tests: `TestInsertAddsCommentOnActiveLine`, `TestCommentOnDeletedLineUsesOldSide`, `TestDeleteRemovesComment`, `TestCommentsSurviveReload`, `TestEmptyCommentIsDiscarded`, `TestCommentTextSanitized`.

Acceptance:
- [ ] Comments persist across TUI restart.
- [ ] Comment count per file in the tree is correct.

### Issue 4: feat(tui): bottom prompt box for a general fix request

Files: `display/tui_review_view.go`; reuse the input model from `display/tui_input.go`.

Tasks: a multi-line input pane at the bottom (Tab to focus); content saved in `HumanReview.Prompt`; shown even when no line comments exist; Esc returns focus to the diff.

Tests: `TestPromptBoxFocusCycle`, `TestPromptSavedToStore`, `TestFixEnabledWithPromptOnly`.

Acceptance:
- [ ] A fix round can start from the prompt alone.
- [ ] Input handling (paste, wrap) is the same as in the chat box.

### Issue 5: feat(workflow): "fix comments" and live diff refresh

Files: `internal/humanreview/prompt.go` (`BuildFixPrompt`), workflow engine (outcome `fix`), `display` message `diff_changed`.

Tasks: on `F`, save the store, engine sends `BuildFixPrompt` to the worker in the existing worktree, the worker commits, engine marks comments `Done`, `Round++`, returns to `human_review`; the tab recomputes the diff and keeps scroll position by file path and line where it still exists; show "worker is fixing..." with the normal subagent progress line and disable A/D/F meanwhile; count the loop against `max_visits` of `code` (on exceeding it, the tab shows "limit reached", only Accept or Decline remain).

Tests: `TestBuildFixPromptListsCommentsAndPrompt`, `TestFixRoundMarksCommentsDone`, `TestFixRoundIncrementsRound`, `TestFixRespectsMaxVisits`, `TestDiffRefreshAfterFix` (fake worker that edits a file), `TestFixWorkerFailureKeepsComments`.

Acceptance:
- [ ] After F the worker changes the code and the tab shows the new diff without reopening.
- [ ] Fixed comments are shown as done; new comments can be added.

### Issue 6: feat(workflow): Accept and Decline with reason

Files: workflow engine (`human_review` outcomes), `display/tui_review.go` (decline dialog), `internal/humanreview/store.go`.

Tasks: `A` writes `decision: accept`, engine moves to `push`; `D` opens the dialog, empty reason refused, reason saved, engine moves per open question 1 (`code`, with the reason as the worker's task; counted in `max_visits`; when exceeded the run ends `failed: declined`); close the tab.

Tests: `TestAcceptMovesToPush`, `TestDeclineRequiresReason`, `TestDeclineGoesToCodeWithReason` (the reason is the worker's task), `TestDeclineBeyondMaxVisitsEndsRun`, `TestDecisionWrittenBeforeTransition`, `TestRestartInHumanReviewReopensTab`.

Acceptance:
- [ ] Accept continues to `push`/`ci`/`merge`.
- [ ] Decline cannot be sent without a reason.
- [ ] Decline behaviour matches the decision on open question 1.

## 6. Testing strategy

- Unit: parser with fixture diffs in `internal/diffview/testdata/`; store; prompt builder; state machine with a fake worker.
- TUI: Bubble Tea model tests that send key messages and assert on `View()` (pattern: `display/tui_test.go`, `tui_modal_keys_test.go`); golden files for views.
- Integration: headless test with the fake forge: run in `semi`, inject comment + F + A through the engine API, assert the final state is `merged`.
- Always: `go build ./...`, `go test ./... -count=1`, `go test -race ./...`, `bin/lint.sh`.

Manual runbook:
```bash
make build
# in a sandbox repo with config: workflows.issue-to-merge.mode = "semi"
./tyci            # start the TUI; type: work on #1
# wait for the Review tab; Insert on a line, type a comment, Enter
# press F; watch the worker fix; diff refreshes
# press A -> run goes to push/ci; or D with a reason
```
Check `~/.tyci/runs/<repo>/<run>/human_review.json` after each step.

## 7. Risks and open questions

1. **Decline target (open, Piotr):** after Decline with a reason, go back to `code` (the reason becomes the task) or end the run? Proposed default (implemented and tested, `TestDeclineGoesToCodeWithReason`, `TestDeclineBeyondMaxVisitsEndsRun`): back to `code` with the reason as the task, bounded by `max_visits`. Piotr to confirm.
2. The change has no PR yet in `human_review` (push comes after). Is that wanted, or should the human review happen after `push` so comments can also land on the PR? Not decided; this SDR assumes before `push`.
3. "Per workflow or role" in the plan: this SDR does per workflow only. Is a per-role mode needed? Not decided.
4. Daemon runs (see [[SDR-v0.12.0-Daemon-and-Later]]) in `semi` mode wait with no TUI attached. Not decided how to notify.
5. The `i` alias for Insert is not verified on all terminals.
6. Not verified: exact v0.9.0 tab API in `display/` (it does not exist yet).

## 8. Glossary

- **Semi-auto mode**: `mode: semi`; a human approves after the LLM review.
- **human_review**: workflow state that waits for a human decision.
- **Line comment**: a note attached to one line of the diff.
- **Fix comments**: action that sends comments and the prompt to the worker.
- **Unified / side-by-side**: two diff layouts (one column with +/-, or old and new next to each other).
- **Decline**: reject the change with a mandatory reason.
- **max_visits**: limit of entries into one state (default 3 on `code`, `ci`).
- **Worktree**: separate git checkout where the worker runs (`~/.tyci/worktrees`).
