# FEATURE_MAP: portfolio
<!-- For AI agents. Read this before searching. Paths are repo-relative; `file::name` = symbol in file. -->
<!-- Keep it true: when a feature changes, update its block in the same commit, then run `python scripts/check_feature_map.py`. -->
<!-- Block keys: does, entry, consts (tunable values), files, gotchas. -->

**What:** one-page static portfolio (Home, Projects, Contact) on GitHub Pages, plus a cron that keeps the abattoir-ops demo awake.
**Stack:** Astro 7 (static), React 19 islands, Tailwind 3, TypeScript strict + `noUncheckedIndexedAccess`, type-aware typescript-eslint on .ts/.tsx, pnpm. No tests; CI = `scripts/check.sh` + lint + `astro check` + build.
**Run:** `pnpm dev` (http://localhost:4321/portfolio/). **Check (must pass):** `bash scripts/check.sh` (runs `pnpm typecheck` + `pnpm lint`), then `pnpm build`.

## Index
| ID | Feature | Entry |
|---|---|---|
| F1 | Site content (one data file) | `src/site.ts` |
| F2 | Page shell, SEO, colours, font | `src/layouts/Layout.astro` |
| F3 | Nav bar | `src/components/nav.astro` |
| F4 | Hero, logo strip, skills, glitch art | `src/components/home.astro` |
| F5 | Projects grid | `src/components/projects.astro` |
| F6 | Contact form + footer | `src/components/contact.astro` |
| F7 | CI, deploy, keep-awake cron | `.github/workflows/` |

## Where to change X
| To change | Edit | Also touch |
|---|---|---|
| Type/lint rules | `tsconfig.json`, `eslint.config.js`, `scripts/check.sh` | `docs/adr/002-strict-types-and-type-aware-lint.md`, `.github/workflows/ci.yml` (check.sh step), `.pre-commit-config.yaml` |
| Add/edit/remove a project card | `src/site.ts::projects` (fields in `src/site.ts::Project`) | nothing; `demo` adds a live-demo button |
| Name, role, tagline, location | `src/site.ts::site` | |
| GitHub / LinkedIn / email links | `src/site.ts::site` (`github`, `linkedin`, `email`; "" hides the icon) | |
| Contact form target | `src/site.ts::site` (`formspreeId`) | |
| Skills accordion | `src/site.ts::skills` | |
| Scrolling stack strip | `src/site.ts::stack` (`icon` = simple-icons export name) | |
| Colours | CSS vars in `src/layouts/Layout.astro` (`--sec` is the purple accent, `--background`, `--white`) | glitch colours in `src/components/home.astro` |
| Font | `src/layouts/Layout.astro` (`@fontsource-variable/montserrat` import + `font-family`) | `package.json` |
| Hero headline text | `src/components/home.astro` (h1 is hard-coded) | |
| Add a page section | new `src/components/` file with `<section id=...>`, import in `src/pages/index.astro` | `src/components/nav.astro::navItems` |
| Site URL / base path | `astro.config.mjs` (`site`, `base`) | `src/site.ts::site` (`siteUrl`) |
| Keep-awake schedule / target | `.github/workflows/keep-abattoir-awake.yml` (`cron`, curl URL) | |

## F1 Site content
does: single source for every personal string; all components import from it.
entry: `src/site.ts::site`, `src/site.ts::projects`, `src/site.ts::stack`, `src/site.ts::skills`
gotchas: `Project.video` exists but no component renders it yet.

## F2 Page shell
does: html head (title, description, canonical, Open Graph, JSON-LD Person), global CSS vars, scrollbar, selection colour.
entry: `src/pages/index.astro` (stacks Nav, Home, Projects, Contact, Footer), `src/layouts/Layout.astro`
files: `astro.config.mjs` (`@` alias to `src`, port inline 4321), `tailwind.config.mjs` (extra keyframes, unused), `tsconfig.json`, `src/env.d.ts`
gotchas: `public/svg/` and `public/fonts/` are leftover template assets; nothing references them.

## F3 Nav bar
does: fixed pill nav (bottom bar on mobile), shrinks on scroll, highlights the section in view, smooth-scrolls `#` links.
entry: `src/components/nav.astro::navItems`, `src/components/nav.astro::updateNav`
consts: `src/components/nav.astro::maxScroll` (1000), `src/components/nav.astro::minWidth` (528 px), IntersectionObserver threshold inline 0.6
gotchas: uses `--component-bg`, which is never defined. Duplicate `<style>` block at file end.

## F4 Home
does: hero text + icon links, scrolling stack strip, skills accordion, canvas letter-glitch art.
files: `src/components/home.astro` (glitch props `glitchColors`, `glitchSpeed`), `src/components/logoWall.astro` (scroll inline 60s, 50s at md), `src/React/SkillsList.tsx` (one open item at a time), `src/React/LetterGlitch.tsx`
consts: `src/React/LetterGlitch.tsx::fontSize`, `src/React/LetterGlitch.tsx::charWidth`, `src/React/LetterGlitch.tsx::charHeight`, `src/React/LetterGlitch.tsx::lettersAndSymbols`; 5% of letters per tick inline 0.05 in `src/React/LetterGlitch.tsx::updateLetters`

## F5 Projects
does: two-column cards from `projects`: stack chips, summary, title, status, repo button, optional demo button; "More on GitHub" link.
entry: `src/components/projects.astro`

## F6 Contact + footer
does: Formspree POST form, inline script swaps form for a thank-you on success, alert on error; footer with year and template credit.
files: `src/components/contact.astro`, `src/components/footer.astro`
gotchas: footer credit is required by the MIT template licence (`LICENSE`); keep it.

## F7 Workflows
files: `.github/workflows/ci.yml` (`scripts/check.sh`, lint, typecheck, build, report-only audit, gitleaks), `.github/workflows/deploy-pages.yml` (push to main builds `dist` and deploys), `.github/workflows/keep-abattoir-awake.yml` (curl every 10 min at :07,:17.., timeout inline 90s, 3 retries), `scripts/check_feature_map.py` (map checker, stdlib Python, not run by CI), `scripts/check.sh` (strict types + lint gate, copied from the playbook; CI and pre-commit run it)
gotchas: cron minutes avoid :00/:30 on purpose (busy GitHub slots).

Repo files that are not code: `README.md`, `TODO.md`, `CLAUDE.md`, `AGENTS.md`, `docs/adr/` (decision records), `eslint.config.js`, `.pre-commit-config.yaml` (gitleaks + local check.sh hook), `.claude/settings.json`, `LICENSE`, `CODE_OF_CONDUCT.md`.
