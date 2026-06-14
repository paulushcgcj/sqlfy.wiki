# integrity

Check migration file integrity using SHA256 hashes. Detect tampering or edits to migration files by comparing current file hashes against a manifest of previously recorded hashes.

## Usage

```bash
sqlfy integrity <migrations-dir> [--strict] [--update-manifest]
```

## Flags

| Flag | Description |
|------|-------------|
| `--strict` | Exit with error if modified migrations detected |
| `--update-manifest` | Accept modifications and update manifest |

## Examples

```bash
sqlfy integrity ./migrations                       # Check integrity
sqlfy integrity ./migrations --strict              # Exit 1 if modified
sqlfy integrity ./migrations --update-manifest     # Update after review
```
