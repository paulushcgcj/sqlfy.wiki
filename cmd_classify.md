# classify

Classify migrations by semantic category (table_creation, data_migration, cleanup, etc.).

## Usage

```bash
sqlfy classify <migrations-dir> [--format text|json] [--category CAT]
               [--risk LEVEL] [--group-by-category] [--at VERSION] [--out FILE]
```

## Categories

- `table_creation` — New tables
- `column_addition` — Adding columns
- `column_removal` — Removing columns
- `constraint_modification` — PK/FK/UK changes
- `index_management` — Index changes
- `data_migration` — DML data movement
- `cleanup` — Dropping objects
- `refactor` — Schema refactoring
- `view_trigger_procedure` — Logic objects
- `mixed` — Multiple categories

## Flags

| Flag | Description |
|------|-------------|
| `--category CAT` | Filter by primary category |
| `--risk LEVEL` | Filter by risk level (low/medium/high) |
| `--group-by-category` | Group output by category |

## Examples

```bash
sqlfy classify ./migrations
sqlfy classify ./migrations --category data_migration
sqlfy classify ./migrations --format json
```
