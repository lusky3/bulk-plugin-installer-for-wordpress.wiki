# Profiles

Profiles let you save a set of plugins for repeatable installation across sites.

## Saving a Profile

After a batch completes on the Results screen, click **Save as Profile**. Provide a name and the successful plugins from the batch are saved.

Each profile stores:
- `id` — Auto-incremented integer
- `name` — User-provided name
- `created_at` — ISO 8601 timestamp
- `plugins` — Array of plugin objects with `slug`, `name`, and `version`

Profiles are stored in the `bpi_profiles` WordPress option as a JSON array.

## Using a Profile

### Via WP-CLI

```bash
wp bulk-plugin install --profile=my-stack
```

This loads the profile's plugin list, checks each against currently installed plugins to determine install vs. update action, and proceeds with the standard processing flow.

### Via Admin UI

Profile management is available through the AJAX API (see [[AJAX API Reference]]).

## Export / Import

Profiles can be exported as JSON and imported on another site:

### Export

Send a request to `wp_ajax_bpi_export_profile` with a `profile_id`. Returns the profile as a formatted JSON string.

### Import

Send a request to `wp_ajax_bpi_import_profile` with `profile_json` containing a JSON string. The JSON must have a `name` string and a `plugins` array. A new profile is created with a fresh ID.

### JSON Format

```json
{
  "id": 1,
  "name": "My Plugin Stack",
  "created_at": "2025-01-15T10:30:00Z",
  "plugins": [
    { "slug": "akismet", "name": "Akismet Anti-spam", "version": "5.3" },
    { "slug": "wordfence", "name": "Wordfence Security", "version": "7.11" }
  ]
}
```

## Deleting a Profile

Profiles can be deleted by ID via the admin UI or programmatically through `BPIProfileManager::deleteProfile( int $id )`.
