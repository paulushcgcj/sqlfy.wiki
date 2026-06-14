# lint

Lint migration SQL files for quality and style using sqlfluff. Checks keyword capitalization, naming conventions, query anti-patterns (SELECT *), and SQL best practices.

**Requires:** `sqlfluff>=3.0.0` (optional dep, install with `pip install sqlfluff`)

## Usage

```bash
sqlfy lint <path> [--format text|json] [--min-score N] [--config FILE]
           [--dialect DIALECT] [--fix] [--no-recursive] [--out FILE]
```

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--format` | `text` | Output format: `text` or `json` |
| `--min-score N` | `0` | Fail if score < N (CI/CD gate) |
| `--config FILE` | — | Path to `.sqlfluff` config file |
| `--dialect` | `oracle` | SQL dialect |
| `--fix` | — | Apply automatic fixes in-place (creates `.bak` backups) |
| `--no-recursive` | — | Do not recursively scan subdirectories |
| `--out FILE` | stdout | Write output to file |

## Quality Score

- Starts at 100
- -10 per error violation
- -5 per warning violation
- -1 per info violation

## Examples

```bash
sqlfy lint ./migrations
sqlfy lint ./migrations --fix
sqlfy lint migrations/V2__add_users.sql
sqlfy lint migrations/ --min-score 80
sqlfy lint migrations/ --config .sqlfluff
sqlfy lint migrations/ --dialect postgres
sqlfy lint migrations/ --format json --min-score 80
sqlfy lint migrations/ --no-recursive
```
