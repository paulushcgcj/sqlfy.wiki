# lineage

Column-level lineage and data flow analysis. Traces column dependencies across tables, views, and stored procedures using SQLLineage integration.

## Usage

```bash
sqlfy lineage <migrations-dir> [TABLE.COLUMN] [--downstream|--upstream] [--unused-columns]
              [--god-columns] [--min-refs N] [--format text|json|mermaid] [--max-depth N]
              [--at VERSION] [--out FILE]
```

## Modes

| Mode | Description |
|------|-------------|
| `TABLE.COLUMN` | Show upstream/downstream dependencies for a specific column |
| `--unused-columns` | Find columns defined but never referenced |
| `--god-columns` | Find heavily referenced columns (default threshold: 20 refs) |
| _(no args)_ | Summary of all column lineage |

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--downstream` | true | Show downstream dependencies |
| `--upstream` | false | Show upstream dependencies |
| `--min-refs` | 20 | Minimum ref count for god columns |
| `--format` | text | Output format: text, json, or mermaid |
| `--max-depth` | 3 | Max depth for Mermaid diagrams |

## Use Cases

- Column rename impact analysis
- Dead code detection (unused columns)
- Performance optimization (heavily used columns)
- Data flow understanding

## Examples

```bash
# Analyze specific column
sqlfy lineage ./migrations APP.USERS.EMAIL --downstream
sqlfy lineage ./migrations APP.USER_ORDERS.CUSTOMER_EMAIL --upstream

# Find unused columns
sqlfy lineage ./migrations --unused-columns

# Find god columns (heavily referenced)
sqlfy lineage ./migrations --god-columns --min-refs 30

# Generate Mermaid diagram
sqlfy lineage ./migrations APP.USERS.EMAIL --format mermaid --max-depth 5 > lineage.mmd

# JSON output for programmatic access
sqlfy lineage ./migrations APP.USERS.EMAIL --format json > lineage.json
```
