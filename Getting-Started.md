# Getting Started

## Requirements

- WordPress 5.8 or later
- PHP 8.2 or later

## Installation

### Via WordPress Admin

1. Download the latest release ZIP from [Releases](https://github.com/lusky3/wordpress-advanced-plugin-uploader/releases)
2. Go to **Plugins → Add New → Upload Plugin**
3. Upload the ZIP and click **Activate**

### Via WP-CLI

```bash
wp plugin install bulk-plugin-installer.zip --activate
```

## What Happens on Activation

When activated, the plugin:

1. Creates a `{prefix}_bpi_log` database table for activity logging
2. Sets default option values (if they don't already exist):

| Option | Default | Description |
|--------|---------|-------------|
| `bpi_auto_activate` | `false` | Auto-activate after install |
| `bpi_max_plugins` | `20` | Max plugins per batch |
| `bpi_auto_rollback` | `true` | Rollback failed updates |
| `bpi_max_file_size` | `0` | Max ZIP size in MB (0 = server default) |
| `bpi_rollback_retention` | `24` | Hours to keep batch rollback backups |
| `bpi_email_notifications` | `false` | Send email after batch ops |
| `bpi_email_recipients` | `""` | Additional notification emails |
| `bpi_delete_data_on_uninstall` | `false` | Remove all data on delete |

## First Use

Navigate to **Plugins → Add New → Bulk Upload** to access the upload interface.
