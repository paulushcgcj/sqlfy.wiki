# SQLfy Frontend Architecture — Overview

## Overview

The SQLfy frontend is a React 19 desktop application built with Vite 8, TypeScript 6, and Tauri 2.11. It provides an interactive graphical interface for parsing Flyway SQL migrations into schema graphs, exploring database schemas, and exporting LLM-ready vector context chunks.

## Purpose

The frontend bridges the gap between SQL migration files and actionable schema intelligence. It lets developers load Flyway migrations, visualise the reconstructed schema as an interactive ERD, detect schema anti-patterns, compare schema versions, simulate changes, and export context chunks for RAG workflows — all through a native desktop GUI.

## Structure

| Boundary/Layer | Framework | Version | Purpose |
|---|---|---|---|
| UI Components | React | 19.2 | Component rendering and state management |
| Routing | @tanstack/react-router | 1.170 | Client-side page routing |
| Desktop Shell | Tauri | 2.11 | Native desktop wrapper and CLI bridge |
| Schema Rendering | D3.js | 7.9 | Force-directed graph visualisation |
| Styling | Sass (SCSS) | 1.100 | Application styles |
| Bridge Layer | Custom | — | Three-way CLI communication (Tauri/Dev/Browser) |
| Build Tooling | Vite | 8.0 | Dev server and production builds |

## Behaviour

### CLI Bridge Flow

```mermaid
sequenceDiagram
    participant User as User Action
    participant UI as React UI
    participant Bridge as Bridge Layer
    participant CLI as Python CLI
    participant Browser as TS Core

    User->>UI: Load migrations
    UI->>Bridge: parse(files)
    alt Tauri Desktop
        Bridge->>CLI: write temp JSON + spawn python3
        CLI->>Bridge: stdout JSON {graph, chunks}
    else Vite Dev Server
        Bridge->>CLI: POST /api/sqlfy/parse
        CLI->>Bridge: JSON response
    else Pure Browser
        Bridge->>Browser: applyMigrations() + buildChunks()
        Browser->>Bridge: {graph, chunks}
    end
    Bridge->>UI: deserialise → camelCase
    UI->>User: Render schema graph
```

### Diagram History
- **2026-06-13**: Initial diagram published — CLI bridge flow covering three runtime modes

The frontend communicates with the Python CLI through a three-tier bridge. In production (Tauri), it spawns the CLI as a sidecar. In development, it proxies through the Vite dev server. In a pure browser context, it falls back to an in-process TypeScript parser.

### Routing Structure

```mermaid
graph TD
    Root["RootLayout<br/>(Shell + TopBar)"]
    Landing["LandingPage<br/>/"]
    Migrations["MigrationsPage<br/>/migrations"]
    Graph["GraphPage<br/>/graph"]
    Chunks["ChunksPage<br/>/chunks"]
    Ask["AskPage<br/>/ask"]
    Schema["SchemaStatePage<br/>/schema-state"]
    Insights["InsightsPage<br/>/insights"]
    GraphExport["GraphExportPage<br/>/graph-export"]
    Health["HealthPage<br/>/health"]
    Simulate["SimulatePage<br/>/simulate"]
    Diff["DiffPage<br/>/diff"]

    Root --> Landing
    Root --> Migrations
    Root --> Graph
    Root --> Chunks
    Root --> Ask
    Root --> Schema
    Root --> Insights
    Root --> GraphExport
    Root --> Health
    Root --> Simulate
    Root --> Diff
```

### Diagram History
- **2026-06-13**: Initial diagram published — 11 flat routes under shared RootLayout

### Component Hierarchy

```mermaid
graph TD
    AppContext["AppContextProvider<br/>(Global State)"]
    Router["RouterProvider<br/>(tanstack-router)"]
    RootLayout["RootLayout<br/>(Shell + TopBar)"]
    Pages["Page Components<br/>(11 pages)"]
    SchemaPanels["Schema Panels<br/>(10 panels)"]
    CoreComponents["Core Components<br/>(3 modules)"]

    AppContext --> Router
    Router --> RootLayout
    RootLayout --> Pages
    Pages --> SchemaPanels
    Pages --> CoreComponents
```

### Diagram History
- **2026-06-13**: Initial diagram published — component hierarchy showing context, router, layout, and page structure

## Public Interface

- **Entry point**: `app/src/main.tsx` — renders `AppContextProvider` wrapping `RouterProvider`
- **Base URL**: Tauri file protocol (desktop), `http://localhost:1420` (dev server)
- **Routes**: 11 flat routes under root layout (see Routing diagram)
- **Exported modules**: `app/src/core/core.ts` (in-browser parser), `app/src/bridge/cli.ts` (CLI bridge)

## Dependencies

- **External APIs**: None (all processing is local)
- **Runtime**: Python 3 CLI sidecar (production), Node.js dev server (development), pure TypeScript fallback (browser)
- **Third-party libraries**: react 19, react-dom 19, @tanstack/react-router 1.170, d3 7.9, @tauri-apps/plugin-shell 2.3, @tauri-apps/plugin-fs 2.5, @tauri-apps/plugin-dialog 2.7, sass 1.100
- **Infrastructure**: Node.js 22+, Tauri 2.11 (Rust backend)

## Known Constraints

- **CLI dependency**: Full schema analysis requires the Python CLI; the in-browser TypeScript parser handles basic migrations but may not support all SQL dialects
- **Single-window**: Tauri desktop is currently single-window; multi-monitor workflows are not supported
- **No offline-first**: The app loads sample migrations on first launch but has no persistent storage layer
- **Dialect bias**: Oracle SQL is the primary dialect; PostgreSQL, MySQL, and SQLite support may have edge cases

## Change Impact

- **Component pages**: All `components/schema/*` and `components/core/*` panels
- **Pattern pages**: CLI Bridge Pattern, Shared Schema Codegen
- **API pages**: Vite Dev Server Proxy API
- **Guidelines**: Frontend Structure Guidelines

## See Also

- [Frontend Structure](Frontend-Structure)
- [Frontend Guidelines](Frontend-Structure-Guidelines)
- [Backend Architecture Overview](../backend/Backend-Architecture-Overview)
- [Getting Started](../../Home)
