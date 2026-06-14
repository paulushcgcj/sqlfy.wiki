# export

Export schema as a self-contained HTML documentation file with no external dependencies.

## Features

- Searchable/filterable table list with column details
- Inline Mermaid ERD diagram
- Optional schema insights panel
- Migration history timeline
- Dark/light mode toggle

## Usage

```bash
sqlfy export <migrations-dir> [--title TEXT] [--insights] [--at VERSION] [--out FILE]
```

## Flags

| Flag | Description |
|------|-------------|
| `--title TEXT` | Document title (default: "Schema Documentation — V{version}") |
| `--insights` | Include insights panel in the HTML output |
| `--out FILE` | Output filename (default: `schema_docs.html`) |

## Examples

```bash
sqlfy export ./migrations                          # Basic HTML export
sqlfy export ./migrations --insights --out docs.html
sqlfy export ./migrations --title "My Schema" --at 5
```
