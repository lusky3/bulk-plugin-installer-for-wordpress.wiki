# AJAX API Reference

All endpoints require authentication (WordPress admin AJAX). Each verifies a nonce and the `install_plugins` capability (or `manage_network_plugins` in Network Admin context).

## Endpoints

### `wp_ajax_bpi_upload`

Upload a single plugin ZIP file.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `plugin_zip` | FILE | Yes | The ZIP file |
| `_wpnonce` | string | Yes | Nonce for `bpi_upload` |

**Success response:**
```json
{
  "success": true,
  "data": {
    "slug": "my-plugin",
    "file_name": "my-plugin.zip",
    "file_size": 102400,
    "headers": {
      "plugin_name": "My Plugin",
      "version": "1.2.0",
      "author": "Author Name",
      "description": "Plugin description",
      "requires_php": "8.0",
      "requires_wp": "5.8"
    }
  }
}
```

---

### `wp_ajax_bpi_preview`

Get preview data for all queued plugins.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `_wpnonce` | string | Yes | Nonce for `bpi_preview` |

**Success response:** Array of plugin preview objects with slug, name, version, action, compatibility issues, changelog, etc.

---

### `wp_ajax_bpi_process`

Process selected plugins (install/update).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `selected_plugins` | array | Yes | Array of plugin data objects |
| `dry_run` | bool | No | If truthy, simulates without changes |
| `_wpnonce` | string | Yes | Nonce for `bpi_process` |

**Success response:** `results` array, `summary` object, and `batch_id`.

---

### `wp_ajax_bpi_dry_run`

Dedicated dry run endpoint (alternative to `bpi_process` with `dry_run=true`).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `selected_plugins` | array | Yes | Array of plugin data objects |
| `_wpnonce` | string | Yes | Nonce for `bpi_dry_run` |

**Success response:** Same as `bpi_process` plus `is_dry_run: true` and a message.

---

### `wp_ajax_bpi_queue_remove`

Remove a plugin from the upload queue.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `slug` | string | Yes | Plugin slug to remove |
| `_wpnonce` | string | Yes | Nonce for `bpi_queue_remove` |

---

### `wp_ajax_bpi_batch_rollback`

Rollback an entire batch.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `batch_id` | string | Yes | Batch identifier |
| `_wpnonce` | string | Yes | Nonce for `bpi_batch_rollback` |

---

### `wp_ajax_bpi_save_profile`

Save a plugin profile.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Profile name |
| `plugins` | array | Yes | Array of plugin objects |
| `_wpnonce` | string | Yes | Nonce for `bpi_save_profile` |

---

### `wp_ajax_bpi_import_profile`

Import a profile from JSON.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `profile_json` | string | Yes | JSON string of the profile |
| `_wpnonce` | string | Yes | Nonce for `bpi_import_profile` |

---

### `wp_ajax_bpi_export_profile`

Export a profile as JSON.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `profile_id` | int | Yes | Profile ID |
| `_wpnonce` | string | Yes | Nonce for `bpi_export_profile` |

---

### `wp_ajax_bpi_get_log`

Retrieve activity log entries.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `limit` | int | No | Max entries (default: 50) |
| `offset` | int | No | Pagination offset (default: 0) |
| `_wpnonce` | string | Yes | Nonce for `bpi_get_log` |

---

### `wp_ajax_bpi_clear_log`

Clear all activity log entries.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `_wpnonce` | string | Yes | Nonce for `bpi_clear_log` |

## Error Responses

All endpoints return standard `wp_send_json_error` responses:

- **403**: Nonce verification failed or insufficient capabilities
- **400**: Invalid input (missing required fields, empty queue, etc.)
- **404**: Resource not found (e.g., plugin not in queue, profile not found)
