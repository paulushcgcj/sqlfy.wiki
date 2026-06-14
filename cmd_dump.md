# dump

Output the Schema State Dictionary — a clean, versioned, serializable snapshot of the final DB state including tables, columns, constraints, indexes, sequences, relationships, and migration history.

## Usage

```bash
sqlfy dump <migrations-dir> [--format json|yaml|summary] [--at VERSION] [--out FILE]
sqlfy dump --json-input FILE  [--format json|yaml|summary] [--out FILE]
```

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `migrations_dir` | — | Directory containing Flyway `V*__*.sql` files |
| `--json-input FILE` | — | JSON file `[{ filename, sql }]` (Tauri bridge) |
| `--dialect` | `oracle` | SQL dialect |
| `--format` | `json` | `json`, `yaml`, or `summary` |
| `--at VERSION` | — | Point-in-time snapshot at a specific Flyway version |
| `--out FILE` | stdout | Write output to file |

## Examples

```bash
sqlfy dump ./migrations                    # JSON to stdout
sqlfy dump ./migrations --format yaml      # YAML output
sqlfy dump ./migrations --format summary   # Human-readable
sqlfy dump ./migrations --at 2             # Point-in-time at V2
sqlfy dump ./migrations --out state.json   # Write to file
sqlfy dump ./postgres-migrations --dialect postgres
```
