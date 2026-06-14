# deps

Analyze migration dependencies to detect circular dependencies, unreferenced objects, parallel-safe migrations, and the critical path. Uses NetworkX graph analysis.

## Usage

```bash
sqlfy deps <migrations-dir> [--format text|json|dot] [--validate] [--strict]
           [--critical-path] [--summary-only] [--out FILE]
```

## Flags

| Flag | Description |
|------|-------------|
| `--format text\|json\|dot` | Output format (default: text) |
| `--validate` | Show validation summary with pass/fail status |
| `--strict` | Exit with code 1 on warnings |
| `--critical-path` | Show longest dependency chain |
| `--summary-only` | Show only summary statistics |

## Detection Categories

| Category | Severity | Description |
|----------|----------|-------------|
| Circular Dependencies | error | Impossible migration order |
| Unreferenced Objects | error | Migrations alter tables never created |
| Isolated Migrations | warning | No dependencies, creates nothing |

## Analysis Features

- Dependency map and reverse dependency map
- Parallel-safe sets (topological layers)
- Critical path (longest chain)
- Validation (unreferenced objects, circular deps)

## Examples

```bash
sqlfy deps ./migrations
sqlfy deps ./migrations --validate
sqlfy deps ./migrations --critical-path
sqlfy deps ./migrations --format dot --out deps.dot
sqlfy deps ./migrations --format json --out deps.json
sqlfy deps ./migrations --summary-only
sqlfy deps ./migrations --validate --strict
```
