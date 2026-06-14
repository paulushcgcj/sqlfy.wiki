# chunks

Output LLM vector chunks from the schema. Each chunk is self-contained and embedding-ready.

## Usage

```bash
sqlfy chunks <migrations-dir> [--format json|text] [--at VERSION] [--out FILE]
```

## Examples

```bash
sqlfy chunks ./migrations                   # Human-readable chunks
sqlfy chunks ./migrations --format json     # JSON array
sqlfy chunks ./migrations --out chunks.json # Write to file
```
