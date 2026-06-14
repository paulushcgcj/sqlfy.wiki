# query

Run a deterministic graph-traversal query against the schema. No LLM, no API calls — instant results.

## Usage

```bash
sqlfy query <migrations-dir> <query-type> [OPTIONS] [--format text|json|csv] [--out FILE]
```

## Query Types

| Type | Description |
|------|-------------|
| `tables` | List/filter tables by pattern, schema, properties |
| `columns` | List/filter columns by name, type, flags |
| `fk-path` | Shortest FK path between two tables (BFS) |
| `refs` | Tables referencing or referenced by a table |
| `orphans` | Tables with no FK relationships |
| `islands` | Disconnected clusters of tables |
| `cycles` | Circular FK references |
| `missing-pk` | Tables without a primary key |
| `missing-fk` | Columns that look like FKs but have no constraint |
| `impact` | Tables affected by dropping a given table |
| `indexes` | List all indexes |

## Common Filters

| Flag | Description |
|------|-------------|
| `--pattern REGEX` | Name regex filter |
| `--schema NAME` | Schema filter |
| `--table TABLE` | Table name (full) |
| `--type-like TYPE` | Column type substring |
| `--direction in\|out\|both` | refs direction (default: both) |
| `--has-pk BOOL` | Filter by PK presence |
| `--is-orphan BOOL` | Filter by orphan status |
| `--min-cols N` / `--max-cols N` | Column count range |
| `--created-in VER` | Filter by created version |

## Examples

```bash
# Tables
sqlfy query ./migrations tables
sqlfy query ./migrations tables --pattern "order"
sqlfy query ./migrations tables --has-pk false
sqlfy query ./migrations tables --is-orphan true

# Columns
sqlfy query ./migrations columns --type-like VARCHAR
sqlfy query ./migrations columns --is-fk true --nullable false

# FK path
sqlfy query ./migrations fk-path --from-table APP.ORDER_ITEMS --to-table APP.USERS

# Analysis
sqlfy query ./migrations orphans
sqlfy query ./migrations islands
sqlfy query ./migrations cycles
sqlfy query ./migrations missing-pk
sqlfy query ./migrations impact --table APP.USERS

# Indexes
sqlfy query ./migrations indexes --table APP.ORDERS
sqlfy query ./migrations indexes --unique-only
```
