# drift

Detect schema drift between two migration folders and generate repair SQL. Compares two migration-derived schemas and identifies missing/extra tables, column changes, constraint differences, and index differences.

## Usage

```bash
sqlfy drift <base-migrations-dir> <target-migrations-dir> [--format text|json]
            [--generate-migration] [--next-version N] [--description DESC]
            [--dialect DIALECT] [--out FILE]
```

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--format` | `text` | Output format: `text` or `json` |
| `--generate-migration` | — | Generate catch-up migration file in target directory |
| `--next-version` | auto | Version number for generated migration |
| `--description` | `catch_up_drift` | Description for generated migration |

## Drift Categories

| Category | Severity | Description |
|----------|----------|-------------|
| `missing_table` | error | Table in base but not target |
| `extra_table` | warning | Table in target but not base |
| `missing_column` | error | Column in base but not target |
| `type_mismatch` | error | Column type differs |
| `nullability_mismatch` | warning | Nullability differs |
| `missing_constraint` | warning | Constraint in base but not target |
| `missing_index` | info | Index in base but not target |

## Key Advantages

- No database connection required
- Branch-safe comparison
- Automatic repair SQL per finding
- Deterministic — same inputs, same report

## Examples

```bash
sqlfy drift migrations-prod/ migrations-dev/
sqlfy drift migrations-prod/ migrations-dev/ --generate-migration
sqlfy drift migrations-prod/ migrations-dev/ --generate-migration --next-version 15
sqlfy drift migrations-prod/ migrations-dev/ --format json > drift.json
sqlfy drift migrations-main/ migrations-feature-branch/ --generate-migration
```
