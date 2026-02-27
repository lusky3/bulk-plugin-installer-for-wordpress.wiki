# Rollback & Recovery

The plugin provides two levels of rollback: per-plugin automatic rollback and batch-level manual rollback.

## Per-Plugin Rollback

When `bpi_auto_rollback` is enabled (default: on):

### For Updates
1. Before upgrading, the existing plugin directory is copied to `wp-content/bpi-backups/` with a timestamped, randomized name
2. The upgrade runs via WordPress `Plugin_Upgrader`
3. **On success**: The backup is deleted
4. **On failure**: The backup is restored to the original plugin directory, and the result is marked as "rolled back"

### For New Installs
- No backup is needed (nothing to restore to)
- **On failure**: Any partially extracted files are cleaned up from the plugins directory

## Batch Rollback

After a batch completes, a **Rollback Entire Batch** button appears on the Results screen.

### How It Works

1. When a batch finishes, a manifest is stored in a WordPress transient keyed by `bpi_batch_{batch_id}`
2. The manifest contains all plugin results, backup paths, and metadata
3. The transient expires after the configured `bpi_rollback_retention` hours (default: 24)
4. Active batch IDs are tracked in the `bpi_active_batches` option

### Rollback Behavior

When triggered, the batch rollback:

- **Updated plugins**: Restored from their backup directory
- **Newly installed plugins**: Removed entirely
- **Failed plugins**: Skipped (they weren't successfully processed)
- Continues processing even if individual plugin rollbacks fail
- Logs the operation as `batch_rollback` in the activity log
- Sends a rollback notification email (if notifications are enabled)
- Cleans up the batch transient and removes the batch from active tracking

### Retention & Cleanup

- Batch manifests expire based on `bpi_rollback_retention` (1–720 hours)
- Expired batches are cleaned up via `BPIBatchRollbackManager::cleanupExpired()`
- Backup directories are removed when their batch expires

## Backup Storage

Backups are stored at `wp-content/bpi-backups/` with the naming pattern:

```
{plugin-slug}_{unix-timestamp}_{random-6-chars}/
```

## Deactivation Cleanup

When the plugin is deactivated:
- All `bpi_queue_*`, `bpi_batch_*`, and `bpi_admin_notice_*` transients are deleted
- The `wp-content/bpi-backups/` directory is recursively removed
- Settings, profiles, and logs are preserved
