# SQLfy CLI — Structure Guidelines

## Package Structure

- All source code lives under `cli/src/sqlfy/`
- Tests mirror the source tree under `cli/tests/`
- Command implementations go in `commands/` (not in `main.py`)
- Typer-based CLI entry points go in `cli/` as sub-app files
- Analysis modules go in `analysis/` — one file per concern

## CLI Architecture

- The legacy argparse entry point (`main.py`) must remain functional for backward compatibility
- New commands should be added to the Typer-based `cli/` package first, then optionally exposed via argparse
- Command implementations go in `commands/` — the CLI layer is thin (parse args, delegate, format output)
- Use `shared()` and `rag_shared()` helper patterns for consistent argument definitions

## Naming Conventions

- Source files use `snake_case.py`
- Command modules in `commands/` use descriptive names (e.g. `impact.py`, `evolution.py`)
- Internal helpers prefixed with underscore (e.g. `_utils.py`, `_git_diff.py`)
- Classes use `PascalCase`
- Functions and methods use `snake_case`
- Constants use `UPPER_SNAKE_CASE`

## Data Models

- Use Pydantic for all contract/output schemas (under `contracts/`)
- Domain models go in `domain/` — plain dataclasses or Pydantic as needed
- Auto-generated models (`models.py`) must not be edited manually (regenerated via `make codegen`)

## SQL Parsing

- All SQL parsing uses sqlglot as the primary engine
- New dialect support goes in `parsing/dialects.py`
- DDL handlers must be registered in `parsing/ddl_handlers.py`

## Testing

- Tests use pytest with the standard `assert` pattern
- Test files mirror the source tree path under `tests/`
- Use `tmp_path` fixture for file-based tests
- Use parameterised tests for dialect variants
- Integration tests should test end-to-end with actual migration samples from `samples/`

## Error Handling

- Command implementations should raise typed exceptions or return `ProblemDetails`-shaped errors
- CLI entry points should catch and format errors for human-readable output
- JSON output mode must always produce valid JSON even on error

## Observability

- Key functions should include appropriate logging (use Python `logging` module)
- Cache operations should log hits/misses at debug level
- Performance-sensitive paths should consider timing instrumentation

## Configuration

- Configuration defaults live in `config.py`
- User overrides come from CLI flags (not config files)
- The `--dialect` flag controls SQL dialect selection
