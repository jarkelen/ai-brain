# Update AI Subscriptions

Status: Implemented, runtime review pending

## Goal

Manage multiple AI subscriptions per employee, show accurate status and per-subscription usage, and retain daily usage for year-by-year reporting. Use a provider-agnostic setup with Copilot as the first integration.

## Plan

- [x] **Allow multiple subscriptions.** Add an explicit provider to subscription rows and plan options. Backfill from existing plans and resolve ambiguous rows. Replace the unique `user_id` index and validation with composite uniqueness on `user_id` and provider so an employee can have one subscription per provider. Apply the same rule when carrying rows forward to a new `DimUser` version. Keep subscription IDs when an employee’s `DimUser` version changes and carry all eligible rows forward. Keep default-row creation idempotent and scope automatic Copilot license updates to the intended Copilot row.
- [x] **Update the report and registration flow.** Show every subscription row with its provider. Let users with existing write permission add and edit rows for an existing employee. Reject duplicate providers for an employee and validate plan/provider combinations and employee scope server-side. Refresh affected rows, summaries, and totals via Turbo. Count employees once, sum costs per subscription, and avoid counting the same provider activity twice.
- [x] **Apply the green status per employee.** Green requires exactly one subscription row in total and an exact match between two present current and assigned plan IDs on that row. Multiple rows, missing plans, and mismatches are non-green. Remove the blank-current Copilot Basic exception. Apply the same rule to the list, detail header, and summary using all rows for the employee, regardless of report filters.
- [x] **Create a provider-agnostic usage setup.** Define a shared communicator contract for provider, workspace, member identity, activity date, and labeled metrics. Adapt existing Microsoft Graph and Office 365 Audit sources for Copilot Premium and Basic. Route ingestion through configured providers and use the same storage and report views for each provider. Keep credentials in Doppler and surface unavailable or unmapped usage. [Microsoft Graph](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusageuserdetailbydate)
- [x] **Persist daily history.** Add a separate DWH table keyed by provider, workspace, member, and usage date, linked to the applicable subscription. Seed from recoverable Copilot `ReportData` points and backfill the available Copilot dates. Retain all collected dates without a rolling cutoff. Keep day-level metrics and source information.
- [x] **Collect usage nightly.** Schedule a GoodJob job through `Dwh::PipelineSchedule`. Ingest through each source’s latest available completed day, catch up on recoverable gaps, and refresh recent days for late data. For Copilot, use the selected activity date for the stored day and the refresh date for availability. Upsert completed batches so retries and overlaps avoid duplicates. Preserve existing data on failures and distinguish confirmed zero activity from missing data. Move report reads to persisted usage, then switch the existing daily ETL generator to the new collection path so both paths do not ingest independently.
- [x] **Show usage for each row.** Load all of the employee’s subscriptions on the detail page and render one card per row with its plan, provider, usage metrics, and a GitHub-style daily activity grid. Let users navigate all stored years. Label the metric and show date and value on hover or keyboard focus, with distinct states for zero and missing data.
- [x] **Review with John.** Verify adding and editing subscriptions across providers, duplicate prevention, exact plan ID matching, status and totals, user-dimension changes, Copilot attribution, repeat and missed nightly runs, and heatmap navigation across years.

## Rollout

1. With the new code and target environment configuration, run `bin/rails db:migrate:dwh`.
2. Run `bin/rails runner 'AiUsageCollectionJob.perform_now(archive_only: true)'` to seed recoverable archives and cache before serving the new report.
3. Start the new web release and restart its GoodJob workers. Verify the nightly job with John.

## Follow-up integrations

- [ ] Configure ChatGPT when workspace analytics access is available and add its communicator using the shared contract. [ChatGPT Analytics API](https://learn.chatgpt.com/docs/enterprise/analytics-api)
- [ ] Configure Claude when workspace analytics access is available and add its communicator using the shared contract. [Claude Analytics APIs](https://platform.claude.com/docs/en/manage-claude/analytics-api)

## Open questions

None for the initial Copilot rollout.
