# 001: Lint and type-check setup

## Context
`tsc --noEmit` cannot read `.astro` files, so it would skip most of the site.

## Decision
`pnpm typecheck` runs `astro check`, which type-checks `.astro`, `.ts` and `.tsx` together. ESLint uses a flat config with typescript-eslint and eslint-plugin-astro; `@eslint/js` and `globals` are its required companions. The `env.d.ts` triple-slash rule is turned off in the config because Astro generates that line. A stale `react-hooks/exhaustive-deps` disable directive was removed because that plugin is not installed.

## Consequences
`pnpm audit --prod` is report-only in CI; it currently lists many advisories (astro and its transitive packages), to be handled by upgrading Astro in a separate change.
