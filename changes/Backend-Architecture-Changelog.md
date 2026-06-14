# CLI Architecture Changelog

## 2026-06-13 — Initial Architecture Documentation

- **What**: Created CLI architecture overview, structure tree, and guidelines
- **Why**: No architecture documentation existed; established canonical reference for the Python CLI architecture
- **Impact**: Architecture pages, structure tree, and guidelines now available for drift detection and onboarding

## 2026-06-13 — Contract System Established

- **What**: Formalised CLI output contracts with Pydantic v1 schemas and central registry
- **Why**: Provide versioned, discoverable, validated JSON output contracts for frontend consumers
- **Impact**: New `contracts/` package with `registry.py` and per-domain v1 modules

## 2026-06-13 — Impact Analysis Enhanced

- **What**: Added `--from-diff` flag for git-diff-driven impact analysis
- **Why**: Enable CI/CD workflows to detect schema change blast radius from PR diffs
- **Impact**: New `_git_diff.py` utility; `impact.py` extended with git-aware mode
