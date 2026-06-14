# diff

Compare two Schema State Dictionaries or migration directories. Detects added/removed/modified tables, columns, constraints, and relationships. Both arguments accept either a `.json` state file (from `sqlfy dump`) or a migrations directory reconstructed on the fly.

## Usage

```bash
sqlfy diff <state-a> <state-b> [--format json|text] [--out FILE]
```

## Examples

```bash
sqlfy diff state_v2.json state_v5.json              # Diff two state files
sqlfy diff state_v2.json state_v5.json --format json
sqlfy diff ./migrations-v1 ./migrations-v2          # Diff two directories
```
