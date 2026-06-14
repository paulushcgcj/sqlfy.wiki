# CLI Commands

SQLfy has 31 CLI subcommands. Click any command below for full documentation including usage, flags, and examples.

| Command | Description |
|---------|-------------|
| [cmd_dump](cmd_dump) | Output the Schema State Dictionary |
| [cmd_manifest](cmd_manifest) | Output graph manifest/metadata summary |
| [cmd_chunks](cmd_chunks) | Output LLM vector chunks |
| [cmd_diff](cmd_diff) | Compare two Schema State Dictionaries or migration directories |
| [cmd_diff-versions](cmd_diff-versions) | Compare two version snapshots from one migration set |
| [cmd_graph](cmd_graph) | Output schema graph (DOT, Mermaid, Excalidraw, Draw.io, JSON, HTML, report) |
| [cmd_graph-migrations](cmd_graph-migrations) | Visualize migration timeline and dependency graph |
| [cmd_build-graph](cmd_build-graph) | Build complete graphify-out/ directory |
| [cmd_rollback-analysis](cmd_rollback-analysis) | Analyze migration rollback feasibility |
| [cmd_insights](cmd_insights) | Analyse schema and report insights |
| [cmd_health](cmd_health) | Generate migration folder health report |
| [cmd_simulate](cmd_simulate) | Simulate schema evolution with hypothetical SQL |
| [cmd_integrity](cmd_integrity) | Check migration file integrity using SHA256 hashes |
| [cmd_provenance](cmd_provenance) | Collect git provenance for migration files |
| [cmd_cost](cmd_cost) | Estimate migration execution cost |
| [cmd_cache](cmd_cache) | Manage the file-based caching system |
| [cmd_ask](cmd_ask) | Ask a natural language question about the schema (RAG) |
| [cmd_chat](cmd_chat) | Interactive multi-turn schema chat session |
| [cmd_export](cmd_export) | Export schema as self-contained HTML documentation |
| [cmd_query](cmd_query) | Deterministic graph-traversal queries (no LLM) |
| [cmd_impact](cmd_impact) | Analyze the transitive impact of schema object changes |
| [cmd_lint](cmd_lint) | Lint migration SQL files for quality and style (sqlfluff) |
| [cmd_drift](cmd_drift) | Detect schema drift and generate repair SQL |
| [cmd_domains](cmd_domains) | Detect semantic business domains using community detection |
| [cmd_stability](cmd_stability) | Calculate schema stability metrics and churn rates |
| [cmd_validate](cmd_validate) | Validate migration folder structure and ordering |
| [cmd_naming](cmd_naming) | Enforce migration filename naming conventions |
| [cmd_deps](cmd_deps) | Analyze migration dependencies and detect issues |
| [cmd_lineage](cmd_lineage) | Column-level lineage and data flow analysis |
| [cmd_classify](cmd_classify) | Classify migrations by semantic category |
| [cmd_safety](cmd_safety) | Score migrations by safety level |
