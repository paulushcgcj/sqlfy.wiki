# LESSONS_HINT Annotations

## 2026-06-13 — Deserialiser `any` casts

**Pattern**: Service/bridge deserialiser functions using `as any` type casts instead of proper interfaces

**Occurrences**: 7 functions in `app/src/bridge/cli.ts` (deserialiseGraph, deserialiseColumn, deserialiseConstraint, deserialiseIndex, deserialiseEdge, deserialiseChunks, plus inner map casts)

**Category**: TypeScript
**Severity**: medium
**Status**: Fixed in this session — all `_Raw*` interfaces defined and `any` casts removed

**Specialist**: react-specialist

LESSONS_HINT: This pattern crossed the proposal threshold (>=3 occurrences). Consider adding to react-specialist ANALYZE checklist under "TypeScript Validation":
  - "Deserialiser functions using `as any` type casts should use proper discriminated union types or Zod schemas — flag as `medium`"
