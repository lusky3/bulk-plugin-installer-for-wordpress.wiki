# Development

## Requirements

- PHP 8.2 or later
- Composer
- No WordPress installation required for testing (stubs are provided)

## Setup

```bash
git clone https://github.com/lusky3/wordpress-advanced-plugin-uploader.git
cd wordpress-advanced-plugin-uploader
composer install
```

## Running Tests

Run the full test suite (568 tests):

```bash
php -d memory_limit=256M vendor/bin/phpunit --no-coverage
```

Run with coverage report (requires PCOV):

```bash
php -d memory_limit=256M vendor/bin/phpunit --coverage-text
```

Run only unit tests:

```bash
vendor/bin/phpunit --testsuite unit
```

Run only property-based tests:

```bash
vendor/bin/phpunit --testsuite property
```

## Test Suites

The project has two test suites configured in `phpunit.xml.dist`:

| Suite | Directory | Count | Purpose |
| --- | --- | --- | --- |
| `unit` | `tests/Unit/` | ~280 | Traditional unit tests for each class |
| `property` | `tests/Property/` | ~288 | Property-based tests using Eris |

### Property-Based Tests

Property tests use [Eris](https://github.com/giorgiosironi/eris) to generate random inputs and verify invariants hold across many cases. Each test file targets a specific correctness property:

- `PathTraversalDetectionTest` — ZIP entries with `../` are always detected
- `NonZipRejectionTest` — non-ZIP files are always rejected
- `DuplicateSlugDeduplicationTest` — duplicate slugs are collapsed
- `SummaryCountInvariantTest` — batch summary counts always add up
- `ProfileExportImportRoundTripTest` — export then import preserves data
- `SettingsValidationTest` — invalid settings are sanitized to safe defaults
- `ValidStatusTransitionsTest` — plugin status only moves through valid states

See `tests/Property/` for the full list.

### WordPress Stubs

Tests run without WordPress by loading stub files that provide minimal implementations of WordPress functions:

- `tests/wp-stubs.php` — Core WordPress function stubs (`get_option`, `wp_verify_nonce`, `current_user_can`, etc.)
- `tests/wp-cli-utils-stubs.php` — WP-CLI utility stubs
- `tests/bootstrap.php` — Defines `ABSPATH`, `WP_CONTENT_DIR`, loads stubs and the plugin

## Project Structure

```text
bulk-plugin-installer.php    Main plugin file, singleton bootstrap, autoloader
includes/                    All plugin classes (BPI* prefix)
tests/
  bootstrap.php              PHPUnit bootstrap
  wp-stubs.php               WordPress function stubs
  wp-cli-utils-stubs.php     WP-CLI stubs
  Unit/                      Unit test files
  Property/                  Property-based test files
assets/
  css/bpi-admin.css          Admin stylesheet
  js/bpi-admin.js            Admin JavaScript
languages/                   Translation files (.pot)
wiki/                        GitHub Wiki (git submodule)
```

## Code Coverage

Current coverage: 96.82% line coverage across `includes/` and `bulk-plugin-installer.php`.

Coverage is measured with [PCOV](https://github.com/krakjoe/pcov) and configured in `phpunit.xml.dist`:

```xml
<source>
    <include>
        <directory suffix=".php">includes</directory>
        <file>bulk-plugin-installer.php</file>
    </include>
</source>
```

## Coding Standards

- [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/) enforced via PHPCS
- PHPStan at level 5
- All user-facing strings use `__()` or `_e()` with the `bulk-plugin-installer` text domain
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for all commit messages

## CI Workflows

| Workflow | File | Triggers |
| --- | --- | --- |
| Tests | `.github/workflows/test.yml` | PHP 8.2, 8.3, 8.4 matrix |
| Lint | `.github/workflows/lint.yml` | PHPCS + PHPStan |
| Security | `.github/workflows/security.yml` | Composer audit |
| Integration | `.github/workflows/integration.yml` | Full integration checks |

All workflows use path-based filtering to skip runs when only unrelated files change.

## Contributing

See [CONTRIBUTING.md](https://github.com/lusky3/wordpress-advanced-plugin-uploader/blob/main/CONTRIBUTING.md) for the full guide covering branch protection, PR process, and commit conventions.
