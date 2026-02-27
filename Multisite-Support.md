# Multisite Support

Bulk Plugin Installer fully supports WordPress Multisite installations.

## Network Admin Integration

When running on a Multisite network, the plugin:

1. Detects multisite via `is_multisite()` during `init()`
2. Registers a `network_admin_menu` hook to add the Bulk Upload page under **Network Admin → Plugins**
3. Uses `manage_network_plugins` capability instead of `install_plugins` for all operations in Network Admin context

## Capability Checks

The plugin dynamically selects the required capability based on context:

| Context | Required Capability |
|---------|-------------------|
| Single site | `install_plugins` |
| Multisite (site admin) | `install_plugins` |
| Multisite (Network Admin) | `manage_network_plugins` |

This check is performed in:
- `BPIAdminPage::getRequiredCapability()`
- `BPIPluginProcessor::getRequiredCapability()`
- `BPIBulkUploader::verifyAjaxRequest()`

## Network Activation

In Network Admin context:

- Each plugin in the preview screen shows a **Network Activate** toggle
- When enabled, the plugin is activated network-wide via `activate_plugin( $file, '', true )`
- The `network_activate` flag is passed through the processing pipeline
- The admin JS receives `isNetworkAdmin: true` and a `networkActivateNonce` in the localized data

## Menu Registration

- **Single site**: Submenu under `plugins.php` via `admin_menu`
- **Network Admin**: Submenu under `plugins.php` via `network_admin_menu`, using `manage_network_plugins` capability

Both use the same page slug (`bpi-bulk-upload`) and render callback.
