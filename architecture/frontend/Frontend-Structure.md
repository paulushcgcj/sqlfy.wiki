# SQLfy Frontend — Structure

```
app/src/
├── main.tsx                        # Entry point — renders AppContextProvider + RouterProvider
├── index.scss                      # Global style imports
│
├── bridge/                         # CLI communication layer
│   ├── cli.ts                      #   Three-way bridge: Tauri sidecar, Dev proxy, Browser fallback
│   └── folder.ts                   #   Folder/file dialog bridge (Tauri + fallback)
│
├── components/
│   ├── core/                       # Reusable core UI components
│   │   ├── ErdCanvas/              #   SVG-based ERD canvas with zoom/pan
│   │   ├── ForceErd/               #   D3.js force-directed graph with simulation controls
│   │   └── TableDetail/            #   Column/constraint detail panel
│   └── schema/                     # Domain-specific schema panels (routed from pages)
│       ├── AskPanel/               #   Natural language Q&A over schema chunks
│       ├── DiffPanel/              #   Schema version diff viewer
│       ├── GraphExportPanel/       #   Graph export format options
│       ├── GraphTab/               #   Schema graph visualisation tab
│       ├── HealthDashboard/        #   Migration health scoring dashboard
│       ├── InsightsPanel/          #   Schema anti-pattern and quality insights
│       ├── LlmTab/                 #   LLM vector chunks viewer
│       ├── MigrationsTab/          #   Migration file list and ordering
│       ├── SchemaTab/              #   Full schema state viewer with dump panel
│       └── SimulatePanel/          #   Schema change simulation
│
├── config/                         # Test setup and configuration
│   └── tests/setup.ts
│
├── context/                        # Global application state
│   └── AppContext/
│       └── index.tsx               #   AppContext + useAppContext hook (files, graph, chunks, UI state)
│
├── core/                           # Browser-side fallback parser
│   ├── core.ts                     #   SQL parsing, migration application, chunk building
│   ├── types.ts                    #   Auto-generated TypeScript types (from schema/types.json)
│   └── local-types.ts              #   App-internal type extensions
│
├── data/
│   └── samples.ts                  #   Embedded sample Oracle migrations for demo
│
├── dev/
│   └── cliUtils.ts                 #   Vite dev server CLI proxy utilities
│
├── hooks/
│   ├── usePrefersDark.ts           #   Dark mode media query hook
│   └── usePrefersDark.unit.test.ts
│
├── layouts/
│   └── RootLayout/
│       └── index.tsx               #   Root layout shell with top bar and <Outlet />
│
├── pages/                          # Route page components (11 total)
│   ├── AskPage/index.tsx           #   Natural language Q&A
│   ├── ChunksPage/index.tsx        #   LLM vector chunks
│   ├── DiffPage/index.tsx          #   Schema diff comparison
│   ├── GraphExportPage/index.tsx   #   Graph export
│   ├── GraphPage/index.tsx         #   Schema graph visualisation
│   ├── HealthPage/index.tsx        #   Health scoring dashboard
│   ├── InsightsPage/index.tsx      #   Schema insights
│   ├── LandingPage/index.tsx       #   Home/landing — folder selection + parse
│   ├── MigrationsPage/index.tsx    #   Migration file list
│   ├── SchemaStatePage/index.tsx   #   Schema state viewer
│   └── SimulatePage/index.tsx      #   Schema simulation
│
├── router/
│   └── index.tsx                   #   @tanstack/react-router configuration (11 routes)
│
├── styles/                         # SCSS partials
│   ├── _badges.scss
│   ├── _base.scss
│   ├── _layout.scss
│   ├── _pages.scss
│   ├── _reset.scss
│   ├── _sidebar.scss
│   ├── _tabs.scss
│   ├── _tokens.scss
│   ├── _topbar.scss
│   ├── _utilities.scss
│   └── index.scss                  #   Main stylesheet entry
│
└── utils/                          # Shared utilities
    ├── io.ts                       #   File I/O helpers
    ├── validateMigrations.ts       #   Migration validation logic
    └── *.unit.test.ts              #   Co-located unit tests
```
