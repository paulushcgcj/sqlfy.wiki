# graph

Output a graph representation of the schema in various formats.

## Usage

```bash
sqlfy graph <migrations-dir> [--format FORMAT] [--title TEXT] [--at VERSION] [--out FILE]
              [--output-dir PATH] [--resolution FLOAT] [--min-cohesion FLOAT] [--no-split]
```

## Format Options

| Format | Description |
|--------|-------------|
| `dot` _(default)_ | Graphviz DOT — render with `dot -Tsvg schema.dot -o schema.svg` |
| `mermaid` | Mermaid ERD — paste into GitHub Markdown or mermaid.live |
| `excalidraw` | Excalidraw JSON — open in excalidraw.com or VSCode |
| `drawio` | Draw.io XML — open in draw.io or VSCode |
| `summary` | Compact ASCII adjacency list |
| `json` | NetworkX node-link graph with community detection |
| `html` | Interactive vis.js visualization |
| `report` | Human-readable graph summary (GRAPH_REPORT.md) |
| `all` | Generate json, html, and report together |

## Flags

| Flag | Description |
|------|-------------|
| `--output-dir PATH` | Output directory for json/html/report (default: `sqlfy-out`) |
| `--resolution FLOAT` | Community detection resolution: >1 = more communities, <1 = fewer (default: 1.0) |
| `--min-cohesion FLOAT` | Minimum cohesion score to keep a community (default: 0.1) |
| `--no-split` | Disable oversized community splitting |

## Examples

```bash
sqlfy graph ./migrations                              # DOT format
sqlfy graph ./migrations --format mermaid --out erd.md
sqlfy graph ./migrations --format excalidraw --out schema.json
sqlfy graph ./migrations --format drawio --out schema.drawio
sqlfy graph ./migrations --format json --output-dir ./out
sqlfy graph ./migrations --format html --output-dir ./out
sqlfy graph ./migrations --format all                 # All formats
```
