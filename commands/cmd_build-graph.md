# build-graph

Build complete schema knowledge graph (unified graphify-style output). One command to generate a complete `graphify-out/` directory with all graph features orchestrated.

## Usage

```bash
sqlfy build-graph <migrations-dir> [--output-dir PATH] [--resolution FLOAT]
                  [--min-cohesion FLOAT] [--no-split] [--min-refs N]
                  [--no-queries] [--no-viz] [--at VERSION] [--dialect DIALECT]
```

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--output-dir` | `graphify-out` | Output directory |
| `--resolution` | `1.0` | Community detection resolution |
| `--min-cohesion` | `0.5` | Minimum cohesion to keep a community |
| `--no-split` | — | Disable oversized community splitting |
| `--min-refs` | `20` | Minimum references to classify as god node |
| `--no-queries` | — | Skip pre-computed query results |
| `--no-viz` | — | Skip visualization formats |

## Examples

```bash
sqlfy build-graph ./migrations                     # Creates graphify-out/ directory
sqlfy build-graph ./migrations --output-dir ./out
sqlfy build-graph ./migrations --at V5             # Graph at specific version
sqlfy build-graph ./migrations --no-queries        # Skip pre-computed queries
sqlfy build-graph ./migrations --no-viz            # Skip viz formats
sqlfy build-graph ./migrations --min-refs 10       # God node threshold
```
