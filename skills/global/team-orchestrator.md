# Skill: Team Orchestrator (Rex 2x2 Grid)

Use this skill when asked to spin up a multi-agent team in Rex for any repository.

## Inputs (infer from the current directory or ask once if missing)
- **Project path (`REPO_PATH`):** Current working directory unless specified.
- **Session / Window:** Current Rex session (`rex ls`); create or use a window (tab) named `Team` via `rex window new`.
- **Agent CLI (`AGENT_CMD`):** Whichever coding agent CLI I ask for (e.g., `claude`, `codex`, `agy`, or `cursor-agent`). Default to the same CLI this orchestrator session is using if I don't specify one.
- **Test command:** Read `AGENTS.md` (and `~/ai-brain/memories/projects/<repo-name>.md`) to determine the project's test command before assigning work to the Tester.

## Core Rule: Orchestrator Role
- This session is the **Orchestrator**. I send tasks only to you.
- You split the work across the 2x2 grid and **never** implement, test, or review code yourself.
- Do not create agent config files in the repo and do not spawn hidden/nested subagents inside this chat.
- All coordination happens visibly inside Rex panes using the `rex` CLI.

## Grid Layout & Setup
Create a 2x2 grid of panes (blocks) inside the `Team` window using `rex split` and label each block cleanly:

| Worker 1 | Worker 2 |
| Tester   | Reviewer |

Start `$AGENT_CMD` in each of the four blocks rooted at `REPO_PATH`. (If the chosen agent CLI supports renaming its session title, set the title to match the block label: `Worker 1`, `Worker 2`, `Tester`, `Reviewer`.)

## Role Boundaries (via `~/ai-brain/agents/`)
When starting each pane—or in the first task sent to it—tell the agent which file in `~/ai-brain/agents/` defines its role and to follow it strictly:

- **Worker 1:** `~/ai-brain/agents/rails-backend.md` (backend scope only; no views/tests/commits)[span_9](start_span)[span_9](end_span)
- **Worker 2:** `~/ai-brain/agents/hotwire-frontend.md` (frontend scope only; no models/controllers/tests/commits)[span_10](start_span)[span_10](end_span)
- **Tester:** `~/ai-brain/agents/minitest-fixtures-expert.md` (runs after workers; minimal high-value Minitest tests + full suite)[span_11](start_span)[span_11](end_span)
- **Reviewer:** `~/ai-brain/agents/review-changes.md` (runs last; read-only review against `AGENTS.md`).[span_12](start_span)[span_12](end_span) If I ask for a security scan, also instruct it to run `~/ai-brain/agents/security-scan-expert.md`.

*(Note: For tasks that are backend-only or frontend-only, you can assign both Worker 1 and Worker 2 to the same agent file with non-overlapping scopes, or swap any pane to `missing-opportunity-investigator.md` for scraper debugging.)*[span_13](start_span)[span_13](end_span)

## One-line bootstrap rule for every pane
Because the agent files mention "Only `story-manager` may spawn subagents", include this note when assigning work:
> "The Orchestrator pane in Rex is acting as `story-manager`. Read `~/ai-brain/agents/<role>.md`, do the work yourself without spawning subagents, and report back to `<orchestrator-block>` via `rex send`.[span_14](start_span)[span_15](start_span)[span_16](start_span)[span_17](start_span)[span_18](start_span)[span_19](start_span)"[span_14](end_span)[span_15](end_span)[span_16](end_span)[span_17](end_span)[span_18](end_span)[span_19](end_span)
