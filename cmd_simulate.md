# simulate

Simulate schema evolution with hypothetical migrations. Test DDL changes before committing by applying what-if SQL on top of existing state.

## Usage

```bash
sqlfy simulate <migrations-dir> [--sql SQL | --file PATH] [--format text|json]
               [--diff] [--strict] [--at VERSION] [--out FILE]
```

## Flags

| Flag | Description |
|------|-------------|
| `--sql SQL` | Inline SQL to simulate |
| `--file PATH` | Path to SQL file to simulate |
| `--diff` | Show diff between base and simulated state |
| `--strict` | Exit with error if simulation is unsafe |

## Examples

```bash
sqlfy simulate ./migrations --sql "ALTER TABLE APP.USERS ADD COLUMN EMAIL VARCHAR2(255)"
sqlfy simulate ./migrations --file ./test-migration.sql --diff
sqlfy simulate ./migrations --file ./test.sql --strict --format json
```
