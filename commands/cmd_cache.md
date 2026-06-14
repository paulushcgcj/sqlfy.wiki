# cache

Manage the file-based caching system.

## Usage

```bash
sqlfy cache <clear|info>
```

## Subcommands

| Subcommand | Description |
|---|---|
| `clear` | Delete all cache entries |
| `info` | Show cache statistics (entry count, total size) |

## Examples

```bash
sqlfy cache info                                   # Show cache stats
sqlfy cache clear                                  # Clear all cache
```
