# SQLfy Frontend — Structure Guidelines

## React

- Page components must have `Page` suffix in export names (e.g. `LandingPage`, `HealthPage`)
- Use `export function Name()` named exports; also use `export default Name` for router imports
- Props interfaces are co-located or imported from `@/core/types`
- Panels (components used inside pages) live under `components/schema/` or `components/core/`
- No prop drilling beyond 2 levels — use `AppContext` instead
- Use `Activity` pattern (now replaced by router `<Outlet />`) for conditional rendering is deprecated

## Routing

- Use `@tanstack/react-router` for all route definitions
- Routes are defined in `router/index.tsx` using `Route` + `RootRoute` from `@tanstack/react-router`
- Each route maps to a page component under `pages/`
- Register the router type for type safety via `declare module '@tanstack/react-router'`

## CLI Bridge

- All CLI communication goes through `bridge/cli.ts`
- The bridge supports three modes: Tauri sidecar, Vite dev server proxy, in-browser fallback
- Exported functions return `Promise<ParseResult>` or `Promise<string>`
- Snake_case to camelCase conversion happens in deserialiser functions
- Raw response types are defined as `_Raw*` interfaces in the bridge module

## TypeScript

- `strict: true` enforced in all tsconfig files
- No `any` types in service/bridge methods — use proper interfaces for raw JSON shapes
- Path alias `@/` maps to `./src/*`
- `verbatimModuleSyntax` enabled — use `import type` for type-only imports
- Auto-generated types in `core/types.ts` must not be edited manually (regenerated via `npm run codegen`)

## Testing

- Test files are co-located with source files using `.unit.test.ts` or `.unit.test.tsx` suffix
- Use Vitest with `@testing-library/react` for component tests
- Mock the CLI bridge layer (`bridge/cli.ts`) when testing components that invoke CLI commands

## State Management

- Global state lives in `context/AppContext/index.tsx` via React Context
- Use the typed `useAppContext()` hook — never use raw `useContext(AppContext)`
- State includes: migration files, parsed schema graph, vector chunks, UI state (selectedTable, error, parsing)

## Styling

- Styles are written in SCSS (`.scss`) with partials in `styles/`
- Component-level styles use `index.scss` co-located in the component directory
- CSS class naming follows BEM-like conventions within component scope

## Performance

- D3.js force simulations use `useForceSimulation` hook with cleanup on unmount
- Expensive computations (schema parsing) run off the main thread via the CLI bridge
- Tab/route switching avoids full re-renders via route-level code splitting
