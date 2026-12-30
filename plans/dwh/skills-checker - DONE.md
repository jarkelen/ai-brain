# Skills Checker

Status: Implemented; migrations, rollout, and manual verification pending

## Goal

Let authorized users paste an assignment and see which currently employed consultants have the requested skills, without creating a MatchFlow opportunity or changing existing rankings.

## Plan

- [x] **Access.** Add Skills Checker below MatchFlow in the desktop and mobile sidebar. Register `skills_checker:read` (the app’s `resource:action` format) in the permission catalog. Require it for opening the wizard, starting a run, and reading progress/results. Do not grant it automatically to existing MatchFlow users. Results are private to the user who started the run.
- [x] **Employee pool.** Add `Matchflow::SkillsCheckerEmployee` backed by `matchflow_skills_checker_employees` in the MatchFlow database. Upsert by stable employee identity (`source_application`, `original_id`); retain the current `dim_user` reference, normalized profile data needed by the matcher, and refresh timestamp. Resolve start and leave dates through `dim_dates.original_date` (inclusive); select the latest employed `dim_users` version per employee, then require `CON` anywhere in that version’s role, case-insensitively. Apply no source or market filter. Rows missing a stable source/original ID are excluded rather than merged into another person's record. Never combine versions or use availability status as an eligibility filter.
- [x] **Refresh.** Extend the job behind `matching_refresh_employee_skills`: fetch CVTool data once, keep the existing available-employee update and rerank behavior, then sync the Skills Checker pool before optional reranking. Reuse profile normalization and match CVTool profiles by normalized email. Include eligible employees without an available-employee record; show employees without CVTool skills as unscored. Exclude stale/ineligible employees at run start and reconcile stale rows on successful sync. Keep the last good profile data on a failed or incomplete fetch; make reruns safe.
- [x] **Wizard.** Use Dutch I18n, Turbo and Stimulus for a chat-style wizard: **Wat is de opdracht?** → **Welke medewerkers wil je checken?** → **Matchen**. Scope choices: **Iedereen** (every currently employed `dim_users` employee whose role contains `CON`, regardless of market), one **Business unit** (`dim_accounts`), or one **Team** (`dim_companies`), following the existing DWH filters. Validate text and scope server-side; show the selected employee count before starting. The wizard is fixed-step, not a chatbot that decides who to check.
- [x] **Matching and progress.** Start a GoodJob run immediately after confirmation. Extract the requested skills once via `JobOpportunityEnricher.extract_matching_attributes`; reuse the skill criterion, profile terms/levels, prompts and Azure retry/concurrency behavior behind **Opnieuw matchen**. Score skills only; do not apply distance, availability or pipeline-status rules. Poll a private Turbo frame for progress and show results in batches as they arrive. Keep run state in the shared Rails cache for up to 24 hours, pass only the run ID to GoodJob, and discard the raw assignment after extraction. No saved search history, opportunity or ranking records, or new run table in v1. Send only required skills and normalized skill terms/levels to the scoring agent, not employee names or email addresses.
- [x] **Results.** Show every selected employee once, sorted by score when results arrive, with percentage and matched/missing skills using the existing ranking detail patterns. Use labeled badges: green ≥80%, orange ≥50% and <80%, red <50%. Keep **Geen skillgegevens** and retry-exhausted errors separate from a genuine low score. If no skills can be extracted, ask for a more specific assignment instead of scoring everyone red.

## Rollout and manual verification

- [x] Run `bin/rails db:migrate:primary db:migrate:matchflow`, then `bin/rails dwh:matching_refresh_employee_skills` to queue the initial pool sync. Ensure GoodJob workers run the new code; grant `skills_checker:read` to selected users.
- [x] Verify standalone permission access and deny direct access to other users' runs. Verify Everyone, business unit and team scopes, including employees not in Available Employees, future starters, leavers and employees with several `dim_users` versions.
- [x] Compare scores and matched/missing explanations against **Opnieuw matchen** for the same terms and profile. Try an empty scope, missing CVTool skills, provider failure, and a full-pool run; confirm progress appears without blocking and no opportunity/ranking records change.

## Open questions

None.
