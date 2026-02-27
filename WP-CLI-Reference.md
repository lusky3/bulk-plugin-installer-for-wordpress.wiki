# WP-CLI Reference

The plugin registers commands under `wp bulk-plugin` when WP-CLI is available.

## `wp bulk-plugin install`

Install or update multiple plugins from ZIP files or a saved profile.

### Synopsis

```
wp bulk-plugin install [<file>...] [--profile=<name>] [--dry-run] [--yes]
```

### Arguments

| Argument | Type | Description |
|----------|------|-------------|
| `<file>` | positional, repeating | One or more paths to plugin ZIP files |
| `--profile=<name>` | associative | Load a saved plugin profile by name |
| `--dry-run` | flag | Simulate installation without making changes |
| `--yes` | flag | Skip the confirmation prompt |

### Examples

```bash
# Install from ZIP files
wp bulk-plugin install plugin-a.zip plugin-b.zip

# Install from a saved profile
wp bulk-plugin install --profile=my-stack

# Dry run to preview what would happen
wp bulk-plugin install plugin-a.zip --dry-run

# Skip confirmation prompt
wp bulk-plugin install plugin-a.zip plugin-b.zip --yes
```

### Output

1. **Preview table** showing Name, Version, Action, and Installed Version for each plugin
2. **Confirmation prompt** (unless `--yes` or `--dry-run` is set)
3. **Progress bar** with per-plugin status lines
4. **Summary line**: `Summary: X succeeded, Y failed, Z total.`

### Exit Codes

| Code | Meaning |
|------|---------|
| `0` | All plugins processed successfully |
| `1` | Partial failure (some succeeded, some failed) |
| `2` | Complete failure (all failed, or no valid files/profile) |

### Validation

- Each file path is checked for existence
- ZIP files are validated for structure, path traversal, and plugin headers
- Invalid files produce a warning and are skipped; processing continues with valid files
- If no valid files remain, the command exits with code 2

### Profile Loading

When `--profile` is specified, the named profile is loaded from `bpi_profiles` option. The command:

1. Looks up the profile by name
2. Resolves each plugin's install/update status against currently installed plugins
3. Proceeds with the standard preview → process flow
