# Activity Log

All plugin operations are recorded in a dedicated database table for auditing and troubleshooting.

## Database Table

Table name: `{prefix}_bpi_log`

| Column | Type | Description |
|--------|------|-------------|
| `id` | BIGINT UNSIGNED | Auto-increment primary key |
| `timestamp` | DATETIME | When the operation occurred |
| `user_id` | BIGINT UNSIGNED | WordPress user who performed the action |
| `action` | VARCHAR(50) | Operation type: `install`, `update`, `rollback`, `batch_rollback`, `dry_run` |
| `batch_id` | VARCHAR(100) | Batch identifier linking related operations |
| `plugin_slug` | VARCHAR(200) | Plugin directory slug |
| `plugin_name` | VARCHAR(200) | Plugin display name |
| `from_version` | VARCHAR(50) | Previous version (for updates) |
| `to_version` | VARCHAR(50) | New version |
| `status` | VARCHAR(20) | Outcome: `success`, `failed`, `rolled_back`, `incompatible`, `partial` |
| `message` | TEXT | Detailed message or error description |
| `is_dry_run` | TINYINT(1) | 1 if this was a dry run simulation |

### Indexes

- `PRIMARY KEY (id)`
- `idx_timestamp (timestamp)` — for chronological queries
- `idx_batch_id (batch_id)` — for batch-level queries
- `idx_plugin_slug (plugin_slug)` — for per-plugin history

## Viewing the Log

The last 50 entries are displayed on the **Settings → Bulk Plugin Installer** page in a table with columns: Timestamp, Action, Plugin, Status, Message. Dry run entries show a "(Dry Run)" badge.

## AJAX Access

- `wp_ajax_bpi_get_log` — Retrieve entries with `limit` and `offset` parameters
- `wp_ajax_bpi_clear_log` — Truncate the entire log table

Both require `install_plugins` capability and nonce verification.

## What Gets Logged

| Operation | Action Value | Notes |
|-----------|-------------|-------|
| New plugin install | `install` | Includes activation status |
| Plugin update | `update` | Records from/to versions |
| Failed install/update | `install` or `update` | Status = `failed`, includes error message |
| Automatic rollback | `update` | Status = `failed`, message notes rollback |
| Batch rollback | `batch_rollback` | Records batch ID and overall result |
| Dry run simulation | `install` or `update` | `is_dry_run = 1` |
| Incompatible skip | `install` or `update` | Status = `incompatible` |

## Cleanup

- **Clear Log button**: Truncates the table via the settings page
- **Uninstall**: If `bpi_delete_data_on_uninstall` is enabled, the table is dropped via `uninstall.php`
