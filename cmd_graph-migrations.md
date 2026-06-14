# graph-migrations

Visualize the migration timeline and dependency graph. Shows which migrations depend on others based on DDL operations (CREATE TABLE, ALTER TABLE, CREATE VIEW, foreign keys).

## Usage

```bash
sqlfy graph-migrations <migrations-dir> [--format FORMAT] [--at VERSION] [--out FILE]
```

## Format Options

| Format | Description |
|--------|-------------|
| `timeline` _(default)_ | Text-based chronological view with dependency annotations |
| `dot` | Graphviz DOT format |
| `html` | Interactive vis.js visualization with hierarchical layout |
| `json` | Machine-readable graph structure with nodes and edges |

## Dependency Detection

- `CREATE TABLE` → no dependencies
- `ALTER TABLE` → depends on migrations that created the table
- `CREATE VIEW` → depends on tables used in the view
- Foreign keys → depends on referenced tables
- Transitive dependency resolution

## Examples

```bash
sqlfy graph-migrations ./migrations                   # Timeline view
sqlfy graph-migrations ./migrations --format dot      # Graphviz format
sqlfy graph-migrations ./migrations --format html --out migrations.html
sqlfy graph-migrations ./migrations --format json --out graph.json
```
