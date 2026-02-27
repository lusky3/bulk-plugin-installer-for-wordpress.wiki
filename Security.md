# Security

## Overview

Bulk Plugin Installer follows WordPress security best practices across all user-facing operations. Every AJAX endpoint, file upload, and database interaction is protected by multiple layers of verification.

## Nonce Verification

Every AJAX handler verifies a WordPress nonce before processing the request. Nonces are action-scoped so a token for one operation cannot be reused for another.

| Endpoint | Nonce Action |
| --- | --- |
| `bpi_upload` | `bpi_upload` |
| `bpi_preview` | `bpi_preview` |
| `bpi_process` | `bpi_process` |
| `bpi_dry_run` | `bpi_dry_run` |
| `bpi_get_log` | `bpi_get_log` |
| `bpi_clear_log` | `bpi_clear_log` |
| `bpi_save_profile` | `bpi_save_profile` |
| `bpi_delete_profile` | `bpi_delete_profile` |
| `bpi_batch_rollback` | `bpi_batch_rollback` |
| `bpi_add_to_queue` | `bpi_add_to_queue` |
| `bpi_remove_from_queue` | `bpi_remove_from_queue` |

Nonces are checked with `wp_verify_nonce()` and the raw value is unslashed with `wp_unslash()` before verification. A failed nonce check returns HTTP 403 with a localized error message.

## Capability Checks

After nonce verification, every handler checks the current user's capabilities:

- Single site: `install_plugins`
- Network Admin (multisite): `manage_network_plugins`

The capability is determined at runtime by checking `is_multisite()` and `is_network_admin()`. Users without the required capability receive HTTP 403.

```php
$required_cap = 'install_plugins';
if ( is_multisite() && is_network_admin() ) {
    $required_cap = 'manage_network_plugins';
}
if ( ! current_user_can( $required_cap ) ) {
    wp_send_json_error( [...], 403 );
}
```

## ZIP File Validation

Uploaded files go through a multi-step validation pipeline in `BPIBulkUploader`:

1. Presence check — confirms a file was actually uploaded
2. File size limit — enforced via the `bpi_max_file_size` setting (in MB)
3. ZIP structure — opens with `ZipArchive` to confirm it is a valid archive
4. Path traversal scan — every entry name is checked for unsafe patterns
5. Plugin header check — at least one PHP file must contain a `Plugin Name:` header

Files that fail any step are rejected with a descriptive error and never reach the filesystem.

## Path Traversal Protection

`BPIBulkUploader::checkPathTraversal()` iterates every entry in the ZIP and rejects the archive if any entry name contains:

- `../` (Unix directory traversal)
- `..\` (Windows directory traversal)
- `..` followed by `DIRECTORY_SEPARATOR`
- An absolute path (`/root/...` or `C:\...`)

```php
if ( str_contains( $entry_name, '../' )
    || str_contains( $entry_name, '..' . DIRECTORY_SEPARATOR )
    || str_contains( $entry_name, '..\\' )
    || preg_match( '/^(\/|[A-Za-z]:[\\\\\/])/', $entry_name ) ) {
    // Reject archive
}
```

This runs before any extraction or processing occurs.

## Non-ZIP Rejection

Files that are not valid ZIP archives are rejected immediately. `ZipArchive::open()` must return `true` for the file to proceed. Any other result triggers an `invalid_zip` error.

## Input Sanitization

All user-supplied values are sanitized before storage or output:

- `sanitize_text_field()` on text inputs
- `absint()` on numeric inputs
- `wp_unslash()` on `$_POST` / `$_GET` / `$_FILES` values
- `esc_html()` and `esc_attr()` on output

## Database Security

All database queries use `$wpdb->prepare()` with typed placeholders (`%s`, `%d`) to prevent SQL injection. The log table uses parameterized inserts:

```php
$wpdb->insert( $table_name, [
    'action'      => sanitize_text_field( $action ),
    'plugin_slug' => sanitize_text_field( $details['plugin_slug'] ?? '' ),
    // ...
], [ '%s', '%d', '%s', ... ] );
```

## Direct Access Prevention

Every PHP file in `includes/` begins with:

```php
if ( ! defined( 'ABSPATH' ) ) {
    exit;
}
```

The uninstall handler checks `WP_UNINSTALL_PLUGIN`:

```php
if ( ! defined( 'WP_UNINSTALL_PLUGIN' ) ) {
    exit;
}
```

## Data Cleanup on Uninstall

When the plugin is deleted and `bpi_delete_data_on_uninstall` is enabled, the uninstall handler removes:

- All `bpi_*` options from `wp_options`
- The `{prefix}_bpi_log` custom table
- All BPI transients (queues, batches, notices)
- The `wp-content/bpi-backups/` directory and its contents

When the option is disabled (default), all data is preserved for potential reinstallation.

## Reporting Vulnerabilities

Do not open public GitHub issues for security vulnerabilities. Use [GitHub's private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) or email the maintainers directly.

See [SECURITY.md](https://github.com/lusky3/wordpress-advanced-plugin-uploader/blob/main/SECURITY.md) for the full policy.
