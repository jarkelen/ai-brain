# campaign-manager
Local path: `/Users/johnvanarkelen/Developer/billybytes/campaign-manager`

## Stack & Versions
- Ruby / Rails:
- Database / Queue / Storage:
- Deployment:

## Notes & Gotchas
- Use UUIDs in URLs for any applicable model exposed via routes/URLs instead of numeric IDs, while keeping primary keys, foreign keys, and background job arguments numeric.
  - Add a `uuid` column (`default: -> { "gen_random_uuid()" }`, backfill existing rows, `null: false`, unique index).
  - Include `HasUuid` (`app/models/concerns/has_uuid.rb`) in the model (`to_param` returns `uuid if persisted?`).
  - Look up records in controllers with `find_by!(uuid: params[:id])` using the existing authorization/tenant scope.
  - Currently enabled on `User` and `JobCampaign`. (`Account` already has a `uuid` column in the schema.)
