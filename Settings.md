# Settings

Access settings at **Settings → Bulk Plugin Installer**. All settings are registered via the WordPress Settings API.

## Configuration Options

| Setting | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Auto-Activate Plugins | checkbox | — | Off | Automatically activate newly installed plugins |
| Maximum Plugins Per Upload | number | 1–100 | 20 | Max plugins allowed per bulk upload batch |
| Auto-Rollback on Failure | checkbox | — | On | Rollback plugin updates when installation fails |
| Maximum File Size (MB) | number | 0–99999 | 0 | Max ZIP file size. 0 = use server default |
| Rollback Retention (Hours) | number | 1–720 | 24 | How long batch rollback backups are kept |
| Email Notifications | checkbox | — | Off | Send email summaries after batch operations |
| Additional Email Recipients | text | — | Empty | Comma-separated list of extra notification emails |
| Delete Data on Uninstall | checkbox | — | Off | Remove all plugin data when the plugin is deleted |

## Storage

Each setting is stored as an individual WordPress option with the `bpi_` prefix:

- `bpi_auto_activate`
- `bpi_max_plugins`
- `bpi_auto_rollback`
- `bpi_max_file_size`
- `bpi_rollback_retention`
- `bpi_email_notifications`
- `bpi_email_recipients`
- `bpi_delete_data_on_uninstall`

## Validation

Settings are sanitized on save:

- **Integer ranges** are validated against min/max bounds; out-of-range values are rejected with an error notice and the previous value is preserved
- **Email recipients** are validated with `is_email()` and sanitized with `sanitize_email()`; invalid addresses cause the entire field to revert
- **Checkboxes** are cast to boolean
- **Non-negative integers** reject negative values

## Activity Log

The settings page also displays the last 50 activity log entries in a table with columns: Timestamp, Action, Plugin, Status, Message. A "Clear Log" button truncates the log table.
