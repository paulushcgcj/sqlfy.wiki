# Frontend Architecture Changelog

## 2026-06-13 — Initial Architecture Documentation

- **What**: Created frontend architecture overview, structure tree, and guidelines
- **Why**: No architecture documentation existed; established canonical reference for the React 19 + Vite 8 + Tauri 2.11 stack
- **Impact**: Architecture pages, structure tree, and guidelines now available for drift detection and onboarding

## 2026-06-13 — Router Migration Completed

- **What**: Replaced monolithic tab-based App.tsx with @tanstack/react-router page-based architecture
- **Why**: Improved code organisation, enabled route-level code splitting, simplified navigation
- **Impact**: App.tsx removed; 11 page components created under pages/; RootLayout with Outlet pattern adopted

## 2026-06-13 — HealthDashboard Added

- **What**: New HealthDashboard component and HealthPage route added
- **Why**: Provide migration health scoring and safety analysis in the UI
- **Impact**: New `components/schema/HealthDashboard/` directory; new `/health` route

## 2026-06-13 — CLI Bridge Refactored

- **What**: Bridge layer typed with proper `_Raw*` interfaces replacing `any` casts
- **Why**: Improve type safety and maintainability of the deserialisation pipeline
- **Impact**: All `eslint-disable no-explicit-any` removed from bridge/cli.ts
