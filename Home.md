# tyci-agent wiki

tyci is a coding-only orchestrator: the human plans and decides, tyci does the rest
(code → review → CI → merge → findings) through simple JSON state-machine workflows.

## Design records (SDR), in build order

The first milestone (v0.3.0) makes the issue-to-merge loop work on tyci itself, so every
later milestone is built by tyci (dogfooding).

| Milestone | SDR | Exit criterion (short) |
|---|---|---|
| v0.3.0 | [[One issue, start to merge|SDR-v0.3.0-Issue-to-Merge]] | one accepted issue → merged PR from the chat |
| v0.4.0 | [[Roadmap at start and 3 workers|SDR-v0.4.0-Roadmap-and-Workers]] | tyci picks and runs issues by itself |
| v0.5.0 | [[A loop that survives problems|SDR-v0.5.0-Resilient-Loop]] | 10 issues merged in a row, no loop fixes |
| v0.6.0 | [[Removals and headless CLI|SDR-v0.6.0-Removals]] | TUI only, no /model, no presets |
| v0.7.0 | [[Message bus|SDR-v0.7.0-Message-Bus]] | eventbus, mailbox, Notifier queue gone |
| v0.8.0 | [[Async tools and roles in full|SDR-v0.8.0-Async-Tools-and-Roles]] | async eval green on 2 providers |
| v0.9.0 | [[TUI layout|SDR-v0.9.0-TUI-Layout]] | left agent tree, tabs, Ctrl+B, Alt+1..9 |
| v0.10.0 | [[Milestone lifecycle workflows|SDR-v0.10.0-Milestone-Lifecycle]] | milestone close → release → rebalance |
| v0.11.0 | [[Planner and safe extension|SDR-v0.11.0-Planner-and-Safe-Extension]] | planning tabs, sandboxed Lua tools |
| v0.12.0 | [[Daemon, GitLab, MCP, multi-repo|SDR-v0.12.0-Daemon-and-Later]] | headless daemon with triggers |
| v0.13.0 | [[Semi-auto mode (human review)|SDR-v0.13.0-Semi-Auto-Review]] | human line comments, fix, accept/decline |

v0.1.0 is released; v0.2.0 is the current milestone with its own issues.

## Status

All SDRs are **Draft** (2026-10-05). Each page ends with open questions for the maintainer.
Where a page depends on code from an earlier milestone that is not built yet, it says "Not verified".
