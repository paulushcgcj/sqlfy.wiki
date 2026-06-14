# chat

Start an interactive multi-turn chat session about the schema. Follow-up questions maintain context from previous turns.

**Requires:** `ANTHROPIC_API_KEY` environment variable.

## Usage

```bash
sqlfy chat <migrations-dir> [--embed] [--api-key KEY] [-k N] [--at VERSION]
```

## Controls

- Type `exit`, `quit`, or Ctrl-C to end
- Type `reset` to clear conversation history

## Examples

```bash
sqlfy chat ./migrations                            # Start chat session
sqlfy chat ./migrations --embed -k 10              # With embeddings
```
