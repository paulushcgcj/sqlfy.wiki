# stability

Calculate schema stability metrics and churn rates to identify unstable tables requiring refactoring.

## Usage

```bash
sqlfy stability <migrations-dir> [--format text|json] [--show-all]
                [--high-churn-threshold FLOAT] [--stable-threshold FLOAT]
                [--at VERSION] [--out FILE]
```

## Metrics

- **Churn rate** — Percentage of migrations affecting each table (0-100%)
- **Stability score** — Inverse of churn, 0-100 scale (higher is better)
- **Volatility** — Standard deviation of modification counts
- **Letter grade** — Overall assessment (A=Excellent, F=Critical)

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--show-all` | — | Show all tables (default: only high-churn and stable) |
| `--high-churn-threshold` | 20.0% | Threshold for high-churn classification |
| `--stable-threshold` | 10.0% | Threshold for stable classification |

## Examples

```bash
sqlfy stability ./migrations                       # Stability report
sqlfy stability ./migrations --format json         # JSON output
sqlfy stability ./migrations --show-all            # Include all tables
sqlfy stability ./migrations --high-churn-threshold 15.0
```
