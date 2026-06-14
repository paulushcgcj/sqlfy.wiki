# rollback-analysis

Analyze migration rollback feasibility. Determines whether each migration can be safely rolled back and generates rollback scripts where possible.

## Usage

```bash
sqlfy rollback-analysis <migrations-dir> [--format text|json] [--generate] [--at VERSION] [--out FILE]
```

## Classifications

- **Reversible** — Can be undone without data loss (rare)
- **Partially reversible** — Can be undone with caveats (CREATE TABLE, ADD COLUMN)
- **Irreversible** — Cannot be undone (DROP, DELETE, UPDATE, MODIFY)

## Analysis Includes

- Rollback difficulty score (0-100)
- Generated rollback script (for reversible operations)
- Data loss warnings
- Backup and testing recommendations

## Examples

```bash
sqlfy rollback-analysis ./migrations                  # Full analysis
sqlfy rollback-analysis ./migrations --format json    # JSON output
sqlfy rollback-analysis ./migrations --out report.txt
```
