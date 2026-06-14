# safety

Score each migration by its worst-case SQL operation risk level.

## Usage

```bash
sqlfy safety <migrations-dir> [--format text|json] [--threshold LEVEL] [--verbose] [--out FILE]
```

## Risk Levels

| Level | Triggers |
|-------|----------|
| `SAFE` | CREATE TABLE/SEQUENCE, ADD nullable COLUMN, INSERT, COMMENT |
| `MEDIUM_RISK` | CREATE INDEX (non-concurrent), ADD CONSTRAINT, DROP INDEX/CONSTRAINT, RENAME |
| `HIGH_RISK` | DROP COLUMN/VIEW, ADD COLUMN NOT NULL w/o DEFAULT, MODIFY type, DELETE/UPDATE with WHERE |
| `DANGEROUS` | DROP TABLE, TRUNCATE, DELETE/UPDATE without WHERE |

## Flags

| Flag | Description |
|------|-------------|
| `--threshold LEVEL` | Exit 1 if any migration is at or above this level |
| `--verbose` | Show per-statement breakdown with reason |

## Examples

```bash
sqlfy safety ./migrations                          # Scored list to stdout
sqlfy safety ./migrations --verbose                # Per-statement breakdown
sqlfy safety ./migrations --threshold high         # Exit 1 on HIGH_RISK or worse
sqlfy safety ./migrations --format json            # JSON output for CI/CD
sqlfy safety ./migrations --threshold dangerous    # Exit 1 only on DANGEROUS
```
