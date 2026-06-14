# naming

Enforce migration filename naming conventions. Validates that descriptions match a pattern, filenames are not too long, and descriptions have no accidental leading/trailing underscores.

## Usage

```bash
sqlfy naming <migrations-dir> [--pattern REGEX] [--max-len N] [--format text|json] [--strict] [--out FILE]
```

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--pattern REGEX` | `^[a-z0-9_]+$` | Regex for description portion |
| `--max-len N` | `120` | Maximum filename length |
| `--strict` | — | Exit 1 if any warnings found |

## Detection Codes

| Code | Severity | Meaning |
|------|----------|---------|
| `INVALID_FILENAME` | warning | File does not match any Flyway format |
| `DESC_FORMAT` | warning | Description does not match `--pattern` |
| `LONG_FILENAME` | warning | Filename exceeds `--max-len` |
| `DESC_UNDERSCORE` | warning | Leading or trailing `_` in description |

## Examples

```bash
sqlfy naming ./migrations                              # Default rules
sqlfy naming ./migrations --strict                     # Exit 1 on any warning
sqlfy naming ./migrations --pattern "^[a-z0-9_-]+$"   # Allow hyphens
sqlfy naming ./migrations --max-len 80 --format json   # Stricter length, JSON
```
