# Use UUIDs in Rails URLs without changing primary keys

Use a UUID in public URLs (`/projects/<uuid>` instead of `/projects/42`) while keeping `project.id` and all foreign keys numeric. This is the same pattern as DWH’s `HasUuid`, but this example uses PostgreSQL 13+ to generate UUIDs, so the Rails concern doesn’t need a callback.

## 1. Add a UUID column and backfill existing records

```sh
bin/rails generate migration AddUuidToProjects
```

Replace the methods inside the generated migration class, keeping the generated Rails migration version:

```ruby
def up
  add_column :projects, :uuid, :uuid
  change_column_default :projects, :uuid, -> { "gen_random_uuid()" }

  execute "UPDATE projects SET uuid = gen_random_uuid() WHERE uuid IS NULL"

  change_column_null :projects, :uuid, false
  add_index :projects, :uuid, unique: true
end

def down
  remove_column :projects, :uuid
end
```

Run `bin/rails db:migrate`. The default covers new rows, the update covers existing rows, and the unique index prevents duplicates. For a large production table, split this into separate deploys with a batched backfill and a concurrent index rather than running it as one migration.

## 2. Add the reusable concern

**`app/models/concerns/has_uuid.rb`**

```ruby
module HasUuid
  extend ActiveSupport::Concern

  def to_param
    uuid if persisted?
  end
end
```

**`app/models/project.rb`**

```ruby
class Project < ApplicationRecord
  include HasUuid
end
```

Rails path helpers now use the UUID when you pass the record: `project_path(project)`. Passing `project.id` explicitly still puts the numeric ID in the URL, so update any helpers that do that.

## 3. Look up records by UUID in the controller

Keep `resources :projects` unchanged in `config/routes.rb`. The parameter is still named `params[:id]`; only its value changes.

In **`app/controllers/projects_controller.rb`**, use this lookup for member actions such as `show`, `edit`, `update`, and `destroy`:

```ruby
def set_project
  @project = current_user.projects.find_by!(uuid: params[:id])
end
```

Replace `current_user.projects` with your app’s existing authorization scope. A UUID is an identifier, not a permission check.

## 4. Verify before switching over

- Open an existing project through `project_path(project)` and confirm the URL contains its UUID.
- Create a new project and confirm it gets a UUID automatically.
- Confirm an unknown UUID returns a 404 and `project.id` is still numeric.
- If old numeric URLs are already shared or bookmarked, decide whether to redirect them before switching. They won’t resolve with the UUID-only lookup.
