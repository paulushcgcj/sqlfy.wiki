# ask

Ask a natural language question about the schema (single question). Uses RAG to retrieve the most relevant schema chunks, then passes them as context to Claude for a grounded answer.

**Requires:** `ANTHROPIC_API_KEY` environment variable.

## Usage

```bash
sqlfy ask <migrations-dir> <question> [--format text|json] [--embed] [--api-key KEY]
          [-k N] [--no-sources] [--no-cache] [--at VERSION] [--out FILE]
```

## Flags

| Flag | Description |
|------|-------------|
| `question` | The question to ask (positional, can be multiple words) |
| `--embed` | Use dense vector search (Voyage AI) instead of BM25 |
| `--api-key KEY` | Override environment variable |
| `-k N` | Number of chunks to retrieve (default: 6) |
| `--no-sources` | Hide source chunk references in output |
| `--no-cache` | Skip chunk cache (rebuild from scratch) |

## Examples

```bash
sqlfy ask ./migrations "What tables store user data?"
sqlfy ask ./migrations "How do orders relate to users?" --format json
sqlfy ask ./migrations "Show me all foreign keys" --embed -k 10
```
