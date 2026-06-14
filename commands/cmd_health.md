# health

Generate migration folder health report with high-level summary of migration quality including safe vs unsafe migrations, irreversible operations, and health score (0-100).

## Usage

```bash
sqlfy health <migrations-dir> [--format text|json] [--strict] [--at VERSION] [--out FILE]
```

## Flags

| Flag | Description |
|------|-------------|
| `--format text` _(default)_ | Human-readable health report |
| `--format json` | Machine-readable JSON |
| `--strict` | Exit with code 1 if health score is critical |

## Examples

```bash
sqlfy health ./migrations                          # Health report
sqlfy health ./migrations --format json            # JSON format
sqlfy health ./migrations --strict                 # Exit 1 if critical
```
