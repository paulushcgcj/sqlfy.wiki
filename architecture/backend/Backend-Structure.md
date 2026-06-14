# SQLfy CLI — Structure

```
cli/src/sqlfy/
├── __init__.py
├── __main__.py                    # python -m sqlfy module entry
│
├── main.py                        # Legacy argparse CLI (28 subcommands, 435 lines)
│
├── cli/                           # Modern Typer-based CLI
│   ├── __init__.py                #   Typer app with 7 sub-apps
│   ├── analysis.py                #   Schema analysis commands
│   ├── devtools.py                #   Developer tool commands
│   ├── evolution.py               #   Schema evolution commands
│   ├── graph.py                   #   Graph commands
│   ├── intelligence.py            #   AI/intelligence commands
│   ├── provenance.py              #   Git provenance commands
│   └── schema.py                  #   Schema state commands
│
├── commands/                      # Command implementations (14 files)
│   ├── _utils.py                  #   Shared CLI utilities
│   ├── _git_diff.py               #   Git diff parsing utilities
│   ├── ai.py                      #   AI/ask/chat commands
│   ├── analysis.py                #   Analysis command logic
│   ├── build_graph.py             #   Graph building logic
│   ├── devtools.py                #   Dev tool logic
│   ├── evolution.py               #   Evolution command logic
│   ├── export.py                  #   HTML export logic
│   ├── graph.py                   #   Graph command logic
│   ├── impact.py                  #   Impact analysis logic
│   └── provenance.py              #   Provenance command logic
│
├── analysis/                      # Schema analysis modules (25 files)
│   ├── asker.py                   #   Natural language Q&A engine
│   ├── chunk_cache.py             #   Chunk caching
│   ├── classifier.py              #   Migration classification
│   ├── cost_estimator.py          #   Migration cost estimation
│   ├── deps.py                    #   Dependency analysis
│   ├── differ.py                  #   Schema diff engine
│   ├── domains.py                 #   Semantic domain detection
│   ├── drift_repair.py            #   Schema drift repair
│   ├── health.py                  #   Health scoring
│   ├── impact.py                  #   Impact analysis
│   ├── insights.py                #   Quality insights
│   ├── integrity.py               #   File integrity (SHA256)
│   ├── lineage.py                 #   Column lineage
│   ├── linter.py                  #   SQL linting
│   ├── naming.py                  #   Naming convention enforcement
│   ├── ordering.py                #   Migration ordering validation
│   ├── provenance.py              #   Git provenance
│   ├── query.py                   #   Deterministic graph queries
│   ├── retriever.py               #   RAG chunk retrieval
│   ├── rollback.py                #   Rollback analysis
│   ├── safety.py                  #   Migration safety scoring
│   ├── simulator.py               #   Schema simulation
│   ├── stability.py               #   Schema stability metrics
│   └── validator.py               #   General validation
│
├── contracts/                     # Public contract definitions
│   ├── registry.py                #   Central contract registry
│   ├── common/                    #   Shared contract types
│   ├── analysis/                  #   Analysis contracts (v1)
│   ├── evolution/                 #   Evolution contracts (v1)
│   ├── graph/                     #   Graph contracts (v1)
│   └── impact/                    #   Impact contracts (v1)
│
├── contract_gen/                  # Build-time contract schema generation
│   └── generate_contracts.py
│
├── domain/                        # Domain models
│   ├── models.py                  #   Core domain data classes
│   ├── schema_state.py            #   Schema state representation
│   ├── sqlglot_compat.py          #   sqlglot compatibility helpers
│   └── utils.py                   #   Domain utilities
│
├── graph/                         # Graph construction
│   ├── builder.py                 #   Graph builder
│   ├── clustering.py              #   Community detection
│   └── migration_graph.py         #   Migration timeline graph
│
├── intelligence/                  # AI/RAG modules
│   ├── asker.py                   #   Question answering
│   ├── chunker.py                 #   Vector chunk building
│   ├── chunk_cache.py             #   Chunk caching
│   └── retriever.py               #   RAG retrieval
│
├── migrations/                    # Migration loading and parsing
│   ├── loader.py                  #   File system loader
│   ├── parser.py                  #   SQL content parser
│   └── cache.py                   #   Migration cache
│
├── output/                        # Output formatters (9 modules)
│   ├── chunker.py                 #   Chunk formatter
│   ├── exporter.py                #   HTML/text exporter
│   ├── grapher.py                 #   Graph formatter
│   ├── graph_export.py            #   Multi-format graph export
│   ├── layout.py                  #   Graph layout engine
│   ├── drawio_exporter.py         #   Draw.io XML export
│   └── excalidraw_exporter.py     #   Excalidraw JSON export
│
├── parsing/                       # SQL parsing (sqlglot-based)
│   ├── ast_helpers.py             #   AST traversal utilities
│   ├── column_parser.py           #   Column extraction
│   ├── constraint_parser.py       #   Constraint extraction
│   ├── ddl_handlers.py            #   DDL statement handlers
│   ├── dialects.py                #   SQL dialect definitions
│   └── extractors/                #   Specialised extractors
│
├── semantic/                      # Semantic analysis
│   ├── normalizer.py              #   Schema normalisation
│   └── operations.py              #   Semantic operations
│
├── config.py                      # Configuration management
├── core.py                        # Schema graph engine core
├── cache.py                       # File-based caching
├── clustering.py                  # Graph community detection
├── dialects.py                    # SQL dialect definitions
├── migration_graph.py             # Migration timeline analysis
├── models.py                      # Pydantic models (auto-generated)
└── reconstructor.py               # Stateful migration processor
```
