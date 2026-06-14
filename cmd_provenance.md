# provenance

Collect git provenance metadata for migration files. Records per-file commit hash, author, commit date, branches containing the commit, and attempts to detect PR numbers from commit messages.

## Usage

```
sqlfy provenance <migrations-dir> [--format text|json] [--record] [--out FILE] [--verify MANIFEST]
```

## Flags

| Flag | Description |
|------|-------------|
| `--format` | `text` (default) or `json` |
| `--record` | Write provenance manifest to disk (defaults to `<migrations-dir>/provenance.json`) |
| `--out FILE` | Write output to file instead of stdout |
| `--verify MANIFEST` | Compare current provenance to an existing manifest JSON file |
| `--no-recursive` | Do not recurse into subdirectories |
| `--include-untracked` | Include untracked files |

## Examples

```bash
sqlfy provenance ./samples --format json --out sqlfy-out/provenance-samples.json
sqlfy provenance ./nr-forest-client --record --out nr-forest-client/provenance.json
sqlfy provenance ./nr-waste-plus --verify nr-waste-plus/provenance.json
sqlfy provenance ./migrations --include-untracked --no-recursive --out ./provenance.json
```
