# domains

Detect semantic business domains in the schema using community detection algorithms (Leiden/Louvain). Automatically clusters tables into domains based on dependency density, naming patterns, and cross-domain dependencies.

## Usage

```bash
sqlfy domains <migrations-dir> [--format text|json] [--resolution FLOAT]
              [--min-cohesion FLOAT] [--no-split] [--at VERSION] [--out FILE]
```

## Flags

| Flag | Description |
|------|-------------|
| `--resolution FLOAT` | Community detection resolution: >1 = more, <1 = fewer communities (default: 1.0) |
| `--min-cohesion FLOAT` | Minimum cohesion to keep a domain (default: 0.1) |
| `--no-split` | Disable oversized domain splitting |

## Outputs

- List of domains with table membership
- Domain cohesion scores (0.0-1.0)
- Cross-domain dependencies with strength classification
- Semantic labels inferred from table names

## Use Cases

- Architecture review — ensure domains are properly separated
- Microservice extraction — identify schema boundaries
- Documentation — auto-generate domain documentation

## Examples

```bash
sqlfy domains ./migrations                         # Detect domains
sqlfy domains ./migrations --format json           # JSON output
sqlfy domains ./migrations --resolution 1.5        # More granular domains
sqlfy domains ./migrations --min-cohesion 0.5      # Filter weak domains
```
