# cost

Estimate the relative runtime and impact of migrations using heuristics. Returns a per-file `score` (0–100), `category` (low|medium|high|very_high), `estimated_seconds` (float) and a list of per-statement `operations` with reasons.

## Usage

```bash
sqlfy cost <migrations-dir> [--format text|json] [--out FILE]
           [--table-stats FILE] [--throughput MBPS]
           [--weight-profile default|plsql|data-migration]
```

## Flags

| Flag | Description |
|------|-------------|
| `--table-stats FILE` | Optional JSON mapping table → {rows, avg_row_size} |
| `--throughput N` | Throughput in MB/s (default: 100) |
| `--weight-profile` | Tuning presets: `default`, `plsql`, `data-migration` |

## Examples

```bash
sqlfy cost ./migrations --format text
sqlfy cost ./migrations --table-stats ./table-stats.json --throughput 120.0 --weight-profile plsql --format json --out cost.json
```
