# Hooks & Filters

## Actions Registered

The plugin registers the following WordPress action hooks during `BulkPluginInstaller::init()`:

| Hook | Callback | Description |
|------|----------|-------------|
| `init` | `BulkPluginInstaller::loadTextdomain` | Loads the `bulk-plugin-installer` text domain |
| `admin_menu` | `BPIAdminPage::registerMenu` | Registers the Bulk Upload submenu under Plugins |
| `admin_notices` | `BPINotificationManager::displayAdminNotices` | Displays queued admin notices |
| `wp_ajax_bpi_upload` | `BPIBulkUploader::handleUpload` | Handles ZIP file uploads |
| `wp_ajax_bpi_preview` | `BPIAdminPage::handlePreview` | Returns preview data for queued plugins |
| `wp_ajax_bpi_process` | `BPIPluginProcessor::handleAjaxProcess` | Processes selected plugins |
| `wp_ajax_bpi_dry_run` | `BPIPluginProcessor::handleAjaxDryRun` | Dry run simulation |
| `wp_ajax_bpi_queue_remove` | `BPIQueueManager::handleQueueRemove` | Removes a plugin from the queue |
| `wp_ajax_bpi_batch_rollback` | `BPIBatchRollbackManager::handleAjaxRollback` | Batch rollback |
| `wp_ajax_bpi_save_profile` | `BPIProfileManager::handleAjaxSaveProfile` | Saves a profile |
| `wp_ajax_bpi_import_profile` | `BPIProfileManager::handleAjaxImportProfile` | Imports a profile |
| `wp_ajax_bpi_export_profile` | `BPIProfileManager::handleAjaxExportProfile` | Exports a profile |
| `wp_ajax_bpi_get_log` | `BPILogManager::handleGetLog` | Retrieves log entries |
| `wp_ajax_bpi_clear_log` | `BPILogManager::handleClearLog` | Clears the activity log |

## Multisite Hooks

When running on a WordPress Multisite installation:

| Hook | Callback | Description |
|------|----------|-------------|
| `network_admin_menu` | `BulkPluginInstaller::registerNetworkAdminHooks` | Registers the Bulk Upload menu in Network Admin |

## Filters

| Filter | Callback | Description |
|--------|----------|-------------|
| `plugin_install_action_links` | `BPIAdminPage::addBulkUploadLink` | Adds a "Bulk Upload" link on the Add New Plugins screen |

## Lifecycle Hooks

| Hook | Callback | Description |
|------|----------|-------------|
| `register_activation_hook` | `BulkPluginInstaller::activate` | Creates log table, sets default options |
| `register_deactivation_hook` | `BulkPluginInstaller::deactivate` | Cleans up transients and backup files |

## WP-CLI Commands

When `WP_CLI` is defined and true:

| Command | Handler | Description |
|---------|---------|-------------|
| `wp bulk-plugin install` | `BPICLIInterface::install` | Bulk install/update from files or profile |
