# 002: Strict types and type-aware lint

## Context
AI-written code should be caught by checks, not by reading. The base setup (001) ran untyped ESLint rules and relied on Astro's strict preset without index checks.

## Decision
- `tsconfig.json` sets `strict` and `noUncheckedIndexedAccess` explicitly, so an array or regex-group read is `T | undefined` and must be handled.
- ESLint runs typescript-eslint `recommendedTypeChecked` (with `projectService`) on `.ts` and `.tsx`. `.astro` files keep the untyped rules, because `astro-eslint-parser` does not support `projectService` and cannot resolve `Astro.props` types in type-aware mode; `astro check` type-checks them instead.
- `scripts/check.sh` (copied from the playbook) runs `typecheck` and `lint`. CI runs it after install, and `.pre-commit-config.yaml` runs it locally.
- In `src/React/LetterGlitch.tsx`, a random pick from an empty `glitchColors` prop now returns `""` instead of `undefined`; the canvas ignores both, so the page looks the same.

## Consequences
TypeScript stays on 6.0.x while typescript-eslint 8.74 supports `<6.1.0`. Upgrade both together.
