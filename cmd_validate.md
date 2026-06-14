# validate

Validate migration folder structure and ordering to prevent deployment failures. Detects out-of-order migrations, version gaps, duplicate versions, and invalid filename formats.

## Usage

```bash
sqlfy validate <migrations-dir> [--format text|json] [--strict] [--fix-numbering] [--out FILE]
```

## Detection Categories

| Category | Severity | Description |
|----------|----------|-------------|
| Out-of-Order Migrations | error | Filename sort differs from version sort |
| Duplicate Versions | error | Two+ files with the same version number |
| Version Gaps | warning | Missing sequential versions |
| Invalid Filename Format | warning | File doesn't match Flyway naming standard |

## Supported Formats

- `V1__description.sql` — Simple versioned migration
- `V1.2.3__description.sql` — Dotted version
- `V1_2_3__description.sql` — Underscore version
- `R__repeatable.sql` — Repeatable migration
- `U1__undo.sql` — Undo migration

## Exit Codes

- `0` — No issues (or warnings in non-strict mode)
- `1` — Errors found (or warnings in strict mode)

## Examples

```bash
sqlfy validate ./migrations                        # Basic validation
sqlfy validate ./migrations --strict               # Treat warnings as errors
sqlfy validate ./migrations --fix-numbering        # Show renumbering suggestions
sqlfy validate ./migrations --format json          # JSON output for automation
sqlfy validate ./migrations --out validation.json  # Write to file
```
