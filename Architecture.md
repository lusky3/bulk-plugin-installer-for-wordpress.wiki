# Architecture

## Overview

Bulk Plugin Installer is a single-file bootstrapped WordPress plugin using a singleton pattern. All classes live in `includes/` and are loaded by a custom autoloader.

## Autoloader

The `bpiAutoloader()` function registered via `spl_autoload_register` maps PascalCase class names to kebab-case file paths:

```
BPILogManager → includes/class-bpi-log-manager.php
BPICLIInterface → includes/class-bpi-cli-interface.php
```

Only classes prefixed with `BPI` or named `BulkPluginInstaller` are handled.

## Class Map

| Class | File | Responsibility |
|-------|------|----------------|
| `BulkPluginInstaller` | `bulk-plugin-installer.php` | Singleton bootstrap, lifecycle hooks, component wiring |
| `BPIAdminPage` | `class-bpi-admin-page.php` | Admin menu registration, page rendering, preview AJAX |
| `BPIBulkUploader` | `class-bpi-bulk-uploader.php` | File upload handling, ZIP validation, header extraction, path traversal detection |
| `BPIQueueManager` | `class-bpi-queue-manager.php` | Per-user upload queue via transients |
| `BPICompatibilityChecker` | `class-bpi-compatibility-checker.php` | PHP/WP version checks, slug conflict detection |
| `BPIChangelogExtractor` | `class-bpi-changelog-extractor.php` | Parses readme.txt and CHANGELOG.md from ZIPs |
| `BPIPluginProcessor` | `class-bpi-plugin-processor.php` | Sequential install/update via Plugin_Upgrader, dry run simulation |
| `BPIRollbackManager` | `class-bpi-rollback-manager.php` | Per-plugin backup, restore, and cleanup |
| `BPIBatchRollbackManager` | `class-bpi-batch-rollback-manager.php` | Batch manifest tracking, batch-level rollback |
| `BPIProfileManager` | `class-bpi-profile-manager.php` | Profile CRUD, JSON export/import |
| `BPISettingsManager` | `class-bpi-settings-manager.php` | Settings API registration, sanitization, settings page |
| `BPILogManager` | `class-bpi-log-manager.php` | Activity log database table, CRUD, AJAX handlers |
| `BPINotificationManager` | `class-bpi-notification-manager.php` | Email summaries, admin notice queuing |
| `BPICLIInterface` | `class-bpi-cli-interface.php` | WP-CLI command registration and handling |

## Dependency Graph

```
BulkPluginInstaller (bootstrap)
├── BPISettingsManager
├── BPILogManager
├── BPIRollbackManager
├── BPINotificationManager ← BPISettingsManager
├── BPIAdminPage
├── BPIBulkUploader
├── BPIQueueManager
├── BPIPluginProcessor ← BPIRollbackManager, BPILogManager, BPISettingsManager
│   ├── → BPINotificationManager (via setter)
│   └── → BPIBatchRollbackManager (via setter)
├── BPIBatchRollbackManager ← BPIRollbackManager, BPISettingsManager, BPILogManager
│   └── → BPINotificationManager (via setter)
├── BPIProfileManager
└── BPICLIInterface ← BPIBulkUploader, BPIQueueManager, BPICompatibilityChecker,
                       BPIPluginProcessor, BPIProfileManager
```

## Data Flow

### Upload → Preview → Process

```
1. User drops ZIP files
2. BPIBulkUploader.handleUpload() validates and extracts headers
3. Client adds to BPIQueueManager (stored in user transient)
4. BPIAdminPage.handlePreview() fetches queue, runs BPICompatibilityChecker,
   extracts changelogs via BPIChangelogExtractor, returns preview JSON
5. User selects plugins and clicks Install
6. BPIPluginProcessor.processBatch() iterates sequentially:
   a. For updates: BPIRollbackManager.createBackup()
   b. Plugin_Upgrader runs install/upgrade
   c. On failure: BPIRollbackManager.restoreBackup() or removePartialInstall()
   d. On success: optional activation, cleanup backup
   e. BPILogManager.log() records each operation
7. BPIBatchRollbackManager.recordBatch() stores manifest
8. BPINotificationManager.sendBatchEmail() sends summary
```

## Storage

| Data | Storage Mechanism | Key/Table |
|------|-------------------|-----------|
| Upload queue | Transient | `bpi_queue_{user_id}` |
| Batch manifests | Transient | `bpi_batch_{batch_id}` |
| Active batch IDs | Option | `bpi_active_batches` |
| Settings | Options | `bpi_auto_activate`, `bpi_max_plugins`, etc. |
| Profiles | Option | `bpi_profiles` |
| Activity log | Custom table | `{prefix}_bpi_log` |
| Plugin backups | Filesystem | `wp-content/bpi-backups/` |
| Admin notices | Transient | `bpi_admin_notices_{user_id}` |
