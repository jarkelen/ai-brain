# Data Quality — 2027 master plan

**Status:** Proposed. Design and rollout only; no application changes yet.

## Goal

Make data quality as routine as catalog maintenance: discover what needs checking, run checks automatically, publish a trustworthy monthly report, and fix repeatable problems without a person touching each row. Stewards decide business rules and handle exceptions; the system does the scanning, grouping, routing, and verified repairs. The end goal is a fully managed data quality system with the possibility of creating reports and list of to fix data attributes when called for.

**Starting scope:** Cerios DWH dimensions and facts. Pilot on `dim_accounts`, `dim_companies`, and `dim_customers`; include `dim_users` in report-only mode for temporal and privacy checks. Add one high-value fact with its business owner before broad rollout. The catalog stays the inventory; this is not a catalog rewrite or an enterprise data-cleanup project on day one.

## What exists and what to change

| Today                                                                                                                                                                                                                                                                                                                                               | Consequence                                                                                                                                                                                              | Proposed change                                                                                                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `app/jobs/dg/catalog_sync_job.rb` and `app/services/dg/catalog_populator.rb` discover `dim_`/`fact_` tables, column types and declared or inferred relationships; catalog entries hold classification and owner metadata.                                                                                                                           | A good source of scope, but a naming-based relationship is not an approved business rule.                                                                                                                | Reuse the catalog and its change detection. Separate proposed from active rules; carry forward steward overrides, detect invalid dependencies, and never activate repair from inference. Also make the rules visible in the UI for reference. |
| `app/models/dg/data_catalog_entry.rb` advertises checks such as range, recency and outlier; `app/services/agents/data_quality_agent.rb` implements nine check types and silently skips unknown keys.                                                                                                                                                | A configured check may never run; inferring a rule does not prove coverage.                                                                                                                              | One registry for validation, inference, and execution. Inventory configured-but-unsupported rules and surface them explicitly.                                                                                                                |
| Loader/task call sites cover `dim_accounts`, `dim_companies`, `dim_customers`, `dim_brokers`, and `dim_users`; the activity call is commented out. Calls observe incoming rows, and relationship checks query per value.                                                                                                                            | No independent check of warehouse contents, untouched rows, or most facts. ETL row-level checks cannot measure table freshness or drift.                                                                 | Run set-based PostgreSQL checks on stable committed loads. Keep relevant pre-load checks for raw parsing and rejected rows, which stored types cannot reveal.                                                                                 |
| `app/services/dg/quality_incident_recorder.rb` deduplicates by table, original ID, column and check key, reopens previously resolved findings and stores full input payloads in some legacy logs. `app/controllers/dg/data_quality_controller.rb` loads those logs to build triage and XLSX, and uses the governance read permission for mutations. | Legacy logs are not measured run history; the identity can conflate source/account or historical versions. Personnel payloads can include sensitive fields. No observed pass means no verified recovery. | Make structured incidents and run results the source for triage and reporting. Separate reader, steward, and repair permissions. Stop copying full payloads; assess existing exposure and agree retention/cleanup with the privacy owner.     |
| `app/jobs/dg/quality_fail_alert_job.rb` counts incidents opened in the preceding hour; `lib/tasks/dwh_scheduler.rake` exposes an enqueue task. `config/initializers/good_job.rb` uses `app/services/dwh/pipeline_schedule.rb` for app-managed cron.                                                                                                 | Hourly alerts are not monthly reporting. Deployment-side triggers and actual cadence still need confirmation.                                                                                            | Use existing GoodJob scheduling and `Europe/Amsterdam`. Confirm deployment triggers before changing alerts; keep immediate alerts for critical failures only.                                                                                 |

Source review only. Current production volumes, rule assignments, scan costs, ownership completeness and scheduler configuration are not yet measured.

## Target operating model

1. **Catalog → versioned rules.** A typed Rails registry implements supported check and repair types. Persist versioned rule configurations linked to catalog entries; allow table, row-group and cross-table rules. Each active rule has a stable key, scope/grain and applicability, versioned parameters, severity, owner, cadence, expected input/watermark, and repair policy. Schema facts seed candidates; confidence comes from comparing against constraints and representative data, then owner approval. Add safe defaults only after policy approval. Removed or changed columns suspend dependent rules and create a steward task, not a pass. No arbitrary SQL from UI input.
2. **Rules → measured runs.** Use GoodJob for post-load checks, nightly sweeps of unchanged data where relevant, and a bounded baseline/month-end scan. Prefer read-only, set-based queries with indexed keys, per-query timeouts, concurrency budgets, and partitions or watermarks, plus periodic broader scans to catch old errors/deletions. Record a run ID, rule version, data cutoff, scope, rows eligible/evaluated, failure count, sampled/masked evidence, and execution status. Distinguish pass, fail, not applicable, skipped, and error/incomplete. A retried job must not double-count results; a stale or partial load must not pass a freshness or reconciliation check. Compare rules on the same committed batch or compatible watermarks; avoid unrestricted scans on the ETL database and confirm replica lag before using a replica.
3. **Results → incidents.** Use stable rule and subject identities: source/account + business key or version key where required, and partition/group key for aggregate rules. Group shared root causes such as an unavailable upstream feed rather than assigning one task per affected row. Keep first/last seen, events, owner, severity, exceptions with reason and expiry, and links to pipeline run/lineage. Only a successful recheck covering the same subject and applicable rule can verify recovery; skipped, failed or partial checks, rule retirement, and approved waivers are separate outcomes. Migrate legacy status only when the identity maps unambiguously; do not invent historical coverage.
4. **Incidents → action.** Route to the data owner or source owner with the cause, impact, and next action. Permissions and catalog classification govern detail access; reports and job arguments use IDs and aggregates, not raw records. Keep monthly snapshots and redacted repair audits under an agreed retention policy independent of GoodJob history. Keep quality controls separate from the ETL critical path initially; consider blocking publication only for proven, owner-approved checks with a recovery path.

## Check ladder

| Level | Examples | Enablement |
|---|---|---|
| Attribute | Conditional required/blank, accepted values and formats, valid ranges, length, precision, foreign-key existence. | Use constraints where valid; check ingestion for raw types. Do not equate nullable with optional in business terms, or infer non-negative for every number. |
| Record and relationships | Required when a status applies; start ≤ end; composite uniqueness; orphan dimensions; SCD interval overlap at the declared business grain. | Explicit grain and exceptions. For `dim_users`, resolve keys through `dim_dates.original_date` and evaluate employment as of the check date, inclusively; don't merge historical versions. Verify in shadow mode that current future-starter, leaver, dashboard-excluded and `Subco` behavior is preserved or intentionally changed. |
| Dataset and reconciliation | Freshness per source, missing/empty batch, volume and null-rate changes, source-to-DWH counts or control totals. | Agree expected schedule and tolerance per owner; compare compatible cutoffs, entity grain, and filters. Check missing or partial source data separately from successful zero-volume loads. |
| Patterns | Weekday/month-end seasonality, shifts in distributions, unexpected category combinations, probable duplicates across systems. | Start with explainable rules, minimum volumes, robust baselines and observe-only findings. Account for holidays, backfills and new business units. Promote only after stewards validate precision against real examples. Never auto-fix an anomaly or probabilistic match. |

## Monthly report

- Generate once per Amsterdam reporting month after the load-close deadline. Use `[month_start, next_month_start)` for period activity and a declared completed scan cutoff for month-end backlog. Store a versioned snapshot keyed by period; retries are idempotent and any correction is an explicit revision. If checks miss the close deadline, publish a clearly labeled partial report with missing coverage and follow-up rather than silently treating missing checks as clean.
- Include coverage (critical assets with required checks run successfully, scheduled vs executed rules, stale/missing checks); trends by rule and dataset (failed / eligible records at comparable grain, not a total across unrelated denominators); opened, reopened, verified resolved, and still-open incidents; aged critical issues and owners; suppressed/waived items and expiry; verified repair volume, repair failures and repeat offenders. Flag scope/rule changes rather than implying trends are directly comparable.
- Publish an access-controlled Rails report with a short summary to governance and links to owner-level worklists. Offer a masked export if needed; no sensitive row details in emails. Share the same incident and run data between reports, alerts and worklists. Baseline the first cycle; never backfill lost denominators from legacy failure logs.

## Background repair policy

**Exact first.** Exact is the source of truth for most data the ETL pipelines read. For an incorrect Exact-owned value, correct it in Exact and let the normal ETL carry the change into the warehouse. Never patch the warehouse copy as a substitute: a later load can overwrite the patch and leave Exact wrong. If Exact is correct and the warehouse is wrong, fix the mapping or replay the affected load. Only repair directly in the DWH when the DWH owns the value and the repair is durable under reload.

For each repair candidate, identify the Exact entity, record key, company/division, and field owner. Where a supported Exact write workflow is explicitly approved, start with a preview and approval; only allowlist proven, deterministic actions for automatic execution. If write access, source truth, or a supported update path is missing, group findings into one actionable work item for the Exact owner. Track **awaiting Exact correction**, **awaiting ETL**, and **verified** separately. A successful Exact update is not a resolved incident until ETL has picked it up and the warehouse check passes.

| Policy | Examples | Behavior |
|---|---|---|
| Automatic, explicitly allowlisted | Retry a known partial import after source recovery; rebuild a derived warehouse value from an authoritative input; reprocess rows after an ETL mapping deployment. | Prefer corrective ETL/replay to patching a derived table. A direct DWH write requires documented DWH ownership, durability under reload, and an owner-approved rollback path. |
| Approval required | Re-key a confidently matched relationship, backfill material derived values, or change records that affect financial reporting. | Show a masked preview, affected scope, rationale and rollback plan; use separate approval and execution identities. Start HR/financial fields as report-only. |
| Never automatic | Guess missing source truth; merge people/companies from fuzzy matches; change sensitive HR values; delete records or write upstream without an explicitly supported and approved source workflow. | Route one actionable case to the source owner and verify on the next sync. Fix recurring root causes in the producer or pipeline, not by nightly cleanup. |

Build one GoodJob repair worker around registered actions, not a generic updater. Always dry-run new actions first. Persist a plan tied to the incident/rule version and target, enforce batch/rate limits and a kill switch, and serialize overlapping targets with ETL/other repairs. Re-read authoritative inputs and the target before applying; stale proposals no-op and go back to review. Use idempotency keys and transactions where supported. For Exact writes, use narrowly scoped credentials and supported APIs, re-read source state before applying, and reconcile uncertain outcomes against Exact before retrying. For cross-system writes and audits, reconcile interrupted jobs rather than assuming an atomic commit. Record who or what approved and executed the action, its version, affected count, timestamps, redacted outcome, and rollback/replay reference. Re-run the exact check after repair, and confirm the effect survives the next load. Report vetoes, failures and reopened incidents, not just jobs completed.

## Implementation phases

Mark each item when complete. The last checkbox in each phase is its sign-off gate; confirm it before starting the next phase. Quarters are indicative.

### Phase 1 — Inventory and baseline (Q1)

- [ ] Inventory configured rules and unsupported keys, check call sites, schedules, and ownership/classification gaps.
- [ ] Confirm pilot assets and owners; document record grain, Exact entity/division where applicable, load completion signals, and business exceptions.
- [ ] Run a representative read-only baseline; measure coverage, query cost, and the biggest sources of manual work.
- [ ] **Sign-off:** Owners agree pilot scope and rules, scans fit the agreed DB budget, and the privacy owner approves evidence handling.

### Phase 2 — Read-only check engine (Q1)

- [ ] Implement the typed, versioned rule registry and catalog-synced candidates; surface unsupported checks and invalid dependencies.
- [ ] Implement basic attribute and relationship checks, including explicit eligibility and pilot exceptions.
- [ ] Persist run results and structured incidents with stable identities, masked evidence, and verified recovery.
- [ ] Schedule post-load and recurring GoodJob checks; add scoped reruns and shadow legacy detection without duplicate alerts.
- [ ] **Sign-off:** Verify known-bad, clean, skipped, and failed scopes; reruns don't duplicate results; schema changes don't silently remove coverage.

### Phase 3 — Worklist and first monthly report (Q2)

- [ ] Move `dg/data_quality` to paginated structured incidents with owner/severity/age filters; preserve steward decisions where identities map unambiguously.
- [ ] Separate read, triage, and repair permissions; verify evidence masking and agree legacy payload retention/cleanup.
- [ ] Schedule the versioned Amsterdam month-end snapshot with coverage, trends, backlog, and owner worklists; publish the first report.
- [ ] **Sign-off:** Reconcile report totals at the cutoff, rehearse a partial close and restricted access, then retire superseded views and alerts.

### Phase 4 — Exact-first repair pilot (Q2–Q3)

- [ ] Pick one recurring, deterministic issue; confirm if the correction belongs in Exact, ETL, or a DWH-owned value.
- [ ] For Exact-owned issues, route grouped cases to the Exact owner and prove the Exact → ETL → DWH verification flow before enabling any automated write.
- [ ] Build the GoodJob repair workflow with previews, approvals, audit, idempotency, throttling, and a kill switch. Enable Exact writes only for explicitly approved actions and scope.
- [ ] Verify stale proposals, concurrent loads, retries, rollback, and post-load recovery. Enable one narrow automatic action behind a feature flag once approved.
- [ ] **Sign-off:** No unauthorized or duplicate writes; every applied repair is audited and verified; measure time saved before widening scope.

### Phase 5 — Priority facts and reconciliation (Q3)

- [ ] Expand to agreed critical facts; add conditional and temporal checks, freshness checks, and source-to-DWH control totals at matching cutoffs.
- [ ] Bound scan costs with windowed and periodic broader scans; review recurring failures monthly with source and pipeline owners.
- [ ] **Sign-off:** Critical datasets have named owners, actionable coverage, and a documented exception path.

### Phase 6 — Pattern detection and handover (Q4)

- [ ] Pilot explainable seasonal drift and duplicate candidates in observe-only mode once enough baseline history exists.
- [ ] Review precision with stewards; enable alerts only for actionable patterns. Keep anomaly and fuzzy-match results out of automatic repair.
- [ ] Document operating owners, scan budget, rollback, month-close procedures, and the next coverage priorities.
- [ ] **Sign-off:** Owners accept the operating process and alerts meet the steward-agreed precision threshold.

## Measures of success

Baseline the first month and agree targets with owners. Track critical datasets with an owner and successful required checks; monthly reports published on time with explicit coverage; critical issue age and recurrence; manual minutes per incident; and percent of *eligible* incidents verified as repaired automatically with no repeat on the next load. Suggested pilot targets: 100% of in-scope critical datasets owned and covered, every applied repair audited and rechecked, and at least 50% less handling time for the first automated issue class. Do not target raw issue counts: more coverage initially discovers more defects.

## Open questions

1. Which business processes and facts matter most for the pilot, and who owns the warehouse and source-side decisions for each? answer: dim_users, fact_hr_mutations and fact_activities are essential. The admin owns the warehouse and makes decisions
2. Who receives the monthly report, what is the close deadline after month-end, and how much history and evidence are we allowed to keep? answer: make it a download option in the dg/data_quality screen.
3. Which recurring issue should we address first? For Exact-owned issues, which entities, fields and divisions may a job update, using which supported workflow and approvals? Which exceptions are explicitly DWH-owned? answer: lets focus on exact owned issues in the pilot and only report, and not change data in the data warehouse yet
4. What scan budget and production load windows can we use, and what currently invokes catalog sync and the legacy hourly alert in production? We can control this by a nightly background job
