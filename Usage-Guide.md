# Usage Guide

## Upload Screen

The main interface is a drag-and-drop upload zone at **Plugins → Add New → Bulk Upload**.

1. **Drag and drop** one or more `.zip` plugin files onto the upload zone, or click to browse
2. Files are uploaded individually via AJAX and added to the **upload queue**
3. The queue shows file name, size, upload status, and a remove button
4. Non-ZIP files are rejected client-side with a notice
5. Duplicate slugs are automatically deduplicated (latest upload wins)

### File Size Limits

If `bpi_max_file_size` is set to a value greater than 0, files exceeding that limit (in MB) are rejected during upload.

## Preview Screen

After uploading, click **Continue to Preview** to see:

- **Plugin name, version, author, and description** extracted from the ZIP's plugin header
- **Action label**: "New Install" or "Update" based on whether the slug is already installed
- **Version badges**: For updates, a semantic classification badge (major/minor/patch)
- **Compatibility warnings**: PHP version and WordPress version checks, plus slug conflict detection
- **Changelog**: For updates, changelog entries between the installed and new version (parsed from `readme.txt` or `CHANGELOG.md` inside the ZIP)
- **Per-plugin checkboxes**: Select which plugins to process
- **Per-plugin activate toggle**: Override the global auto-activate setting per plugin
- **Select All / Deselect All** controls

Incompatible plugins are unchecked by default but can be overridden with the "Install anyway" link.

## Processing Screen

Click **Install Selected** to begin sequential processing:

- Each plugin is processed one at a time
- A progress indicator shows pending → installing → success/failed states
- For updates, a backup is created before the upgrade runs
- Failed updates are automatically rolled back if `bpi_auto_rollback` is enabled
- Failed new installs have partial files cleaned up
- Processing continues even if individual plugins fail

## Results Screen

After processing completes, you see:

- **Summary cards**: Installed count, Updated count, Failed count
- **Per-plugin results**: Success/failure status with messages
- **Rolled back** badge on plugins that were restored from backup
- **Rollback Entire Batch** button (available for the rollback retention period)
- **Save as Profile** button to save the successful set for reuse
- **Back to Upload** to start a new batch

## Dry Run Mode

Click **Dry Run** instead of "Install Selected" to simulate the entire process without making any filesystem changes. The dry run:

- Checks compatibility for each plugin
- Reports what would be installed, updated, or skipped
- Reports whether plugins would be activated
- Logs all simulated operations with a "Dry Run" flag
- Leaves the queue intact so you can proceed to actual installation afterward
