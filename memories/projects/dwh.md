# Cerios DWH
Local path: `/Users/johnvanarkelen/Developer/cerios/dwh`

## Notes & Gotchas
- `dim_users` is a slowly changing dimension and can contain multiple versions of the same user. Unless instructed otherwise, use a single version that covers the requested date. Resolve `start_date` and `leave_date` through `dim_dates.id` to `dim_dates.original_date`. The start date must be on or before the requested date, and the leave date must be null or on or after it. If no version covers the date, treat the person as not employed. Do not combine versions.
