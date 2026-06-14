# diff-versions

Compare two version snapshots from the same migration set. Unlike `diff` (which takes two directories), this command applies a single folder up to two different versions and diffs the resulting states — ideal for seeing what changed between releases.

## Usage

```bash
sqlfy diff-versions <migrations-dir> [--from VERSION] [--to VERSION] [--format json|text] [--out FILE]
```

## Flags

| Flag | Description |
|------|-------------|
| `--from VERSION` | Base version snapshot (default: latest) |
| `--to VERSION` | Target version snapshot (default: latest) |
| `--format json\|text` | Output format (default: `json`) |

## Examples

```bash
sqlfy diff-versions ./migrations --from 5 --to 10
sqlfy diff-versions ./migrations --from 1 --to latest --format text
sqlfy diff-versions ./migrations --from 3
```
