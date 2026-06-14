# SQLfy CLI — Architecture Overview

## Overview

The SQLfy CLI is a Python 3.11+ command-line tool that parses Flyway SQL migrations into a schema graph AST, reconstructs the final database schema state, and exports structured output for analysis, visualisation, and LLM context ingestion.

## Purpose

The CLI is the core engine behind SQLfy. It ingests Flyway migration files across multiple SQL dialects, builds a complete dependency graph of schema objects, detects anti-patterns, computes health scores, simulates schema changes, and generates LLM-ready vector chunks for RAG workflows. It exposes both a legacy argparse interface and a modern Typer-based CLI.

## Structure

| Boundary/Layer | Framework | Version | Purpose |
|---|---|---|---|
| CLI Interface | Typer + Argparse | 0.12 | Dual CLI entry points (legacy and modern) |
| SQL Parsing | sqlglot | 25.0 | SQL AST generation and dialect support |
| Graph Engine | NetworkX | 3.0 | Schema dependency graph construction |
| Column Lineage | sqllineage | 1.5 | Column-level data lineage |
| Data Models | Pydantic | 2.0 | Contract schemas and validation |
| Output Formatting | Rich | 13 | Terminal formatting |
| Type Checking | pyright | 1.1 | Static type analysis |

## Behaviour

### Request Lifecycle

```mermaid
sequenceDiagram
    participant User as User / Frontend
    participant CLI as CLI Entry
    participant Parser as SQL Parser
    participant Graph as Graph Engine
    participant Analysis as Analysis Modules
    participant Output as Output Formatters

    User->>CLI: sqlfy <subcommand> [options]
    CLI->>Parser: Load and parse migration files
    Parser->>Graph: Build schema AST
    Graph->>Graph: Reconstruct schema state
    Graph->>Analysis: Run domain-specific analysis
    Analysis->>Output: Format results
    Output->>User: JSON / text / YAML / HTML
```

### Diagram History
- **2026-06-13**: Initial diagram published — CLI request lifecycle

### Module Dependency Flow

```mermaid
graph TD
    Entry["CLI Entry<br/>(main.py + cli/)"]
    Commands["Commands<br/>(commands/)"]
    Parsing["SQL Parsing<br/>(parsing/)"]
    Domain["Domain Models<br/>(domain/)"]
    Graph["Graph Engine<br/>(graph/)"]
    Analysis["Analysis<br/>(analysis/)"]
    Intelligence["Intelligence/RAG<br/>(intelligence/)"]
    Migrations["Migration Loader<br/>(migrations/)"]
    Contracts["Contracts<br/>(contracts/)"]
    Output["Output Formatters<br/>(output/)"]

    Entry --> Commands
    Commands --> Migrations
    Commands --> Parsing
    Commands --> Graph
    Commands --> Analysis
    Commands --> Intelligence
    Migrations --> Domain
    Parsing --> Domain
    Graph --> Domain
    Analysis --> Contracts
    Analysis --> Output
    Intelligence --> Output
```

### Diagram History
- **2026-06-13**: Initial diagram published — module-level dependency flow

## Public Interface

- **Entry points**:
  - `sqlfy` — legacy argparse CLI (28 subcommands)
  - `sqlfy-ng` — modern Typer CLI (7 subcommand groups)
  - `python -m sqlfy` — module invocation
- **Output formats**: JSON, YAML, text, HTML, Draw.io XML, Excalidraw JSON, Graphviz DOT, Mermaid ERD
- **Input**: Directory of Flyway migration `.sql` files, or JSON input via `--json-input`

## Dependencies

- **External APIs**: None (all processing is local)
- **Third-party libraries**: sqlglot 25, networkx 3, sqllineage 1.5, typer 0.12, rich 13, pydantic 2
- **Optional**: pyyaml (YAML output), sqlfluff (SQL linting)
- **Infrastructure**: Python 3.11+, pip/uv for installation

## Known Constraints

- **Dialect coverage**: Oracle is the best-supported dialect; PostgreSQL, MySQL, and SQLite may have edge cases in the parser
- **Single-threaded**: Graph construction and analysis are single-threaded; large migrations (1000+ files) may be slow
- **Memory-bound**: Schema state is held in memory; extremely large schemas may exhaust available RAM
- **No persistent state**: The CLI is stateless; each invocation re-parses migrations from scratch (unless cached)

## Change Impact

- **Component pages**: All modules under `cli/src/sqlfy/`
- **Pattern pages**: CLI Bridge Pattern, Shared Schema Codegen
- **API pages**: CLI subcommand interface (28 commands)
- **Guidelines**: Backend Structure Guidelines

## See Also

- [Backend Structure](Backend-Structure)
- [Backend Guidelines](Backend-Structure-Guidelines)
- [Frontend Architecture Overview](../frontend/Frontend-Architecture-Overview)
- [Getting Started](../../Home)
