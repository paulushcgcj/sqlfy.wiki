# Welcome to the sqlfy wiki

SQLfy is a **Schema Graph Engine** that parses Flyway SQL migrations into an AST, reconstructs the final database schema state, and exports LLM-ready vector context chunks. Think of it as a static-analysis toolkit for your database migrations — no database connection required.

## Key Features

- **Schema Reconstruction** — Parse Flyway migrations into a complete, versioned schema state dictionary
- **Impact Analysis** — BFS traversal over the schema dependency graph to find transitive blast radius of object changes
- **LLM Integration** — RAG-based Q&A (ask/chat), vector chunk export for grounding LLM prompts
- **Graph Visualization** — DOT, Mermaid, Excalidraw, Draw.io, vis.js HTML, JSON graph export
- **Code Quality** — SQL linting via sqlfluff, migration validation, naming conventions, dependency analysis
- **Safety & Risk** — Migration safety scoring, rollback analysis, cost estimation, drift detection
- **Schema Insights** — Orphan tables, missing PKs, god tables, cross-domain joins, circular FKs
- **Domain Detection** — Community detection (Leiden/Louvain) to infer business domains
- **Lineage** — Column-level data flow tracking across tables and views
- **Multiple Dialects** — Oracle, PostgreSQL, MySQL, SQLite

## Supported SQL Dialects

| Dialect | Status |
|---------|--------|
| Oracle PL/SQL | Full support |
| PostgreSQL | Supported (sqlglot) |
| MySQL | Supported (sqlglot) |
| SQLite | Supported (sqlglot) |

## Quick Install

```bash
pip install sqlfy
# Or from source:
git clone https://github.com/paulushcgcj/sqlfy.git
cd sqlfy
pip install -e .
```

## Quick Start

```bash
# Dump schema state from a directory of Flyway migrations
sqlfy dump ./migrations --format summary

# Generate an interactive schema graph
sqlfy graph ./migrations --format html --output-dir ./out

# Ask questions about the schema (requires ANTHROPIC_API_KEY)
sqlfy ask ./migrations "What tables store user data?"

# Analyze the impact of schema changes
sqlfy impact ./migrations --from-diff HEAD~1

# Check migration health
sqlfy health ./migrations
```

## CLI Commands

SQLfy has 31 CLI subcommands. See the [Commands](commands/Commands) index for full documentation on each.

## Architecture

- [Frontend Architecture Overview](architecture/frontend/Frontend-Architecture-Overview) — React 19 + Vite 8 + Tauri 2.11
- [Frontend Structure](architecture/frontend/Frontend-Structure) — Directory layout and taxonomy
- [Frontend Guidelines](architecture/frontend/Frontend-Structure-Guidelines) — Conventions and patterns
- [Backend Architecture Overview](architecture/backend/Backend-Architecture-Overview) — Python CLI core engine
- [Backend Structure](architecture/backend/Backend-Structure) — Package layout and taxonomy
- [Backend Guidelines](architecture/backend/Backend-Structure-Guidelines) — Conventions and patterns

## Changelogs

- [Frontend Architecture Changelog](changes/Frontend-Architecture-Changelog)
- [Backend Architecture Changelog](changes/Backend-Architecture-Changelog)
