# FEATURE_MAP: portfolio
<!-- For AI agents. Read this before searching. Paths are repo-relative; `file::name` = symbol in file. -->
<!-- Keep it true: when a feature changes, update its block in the same commit, then run `python scripts/check_feature_map.py`. -->
<!-- Block keys: does, entry, consts (tunable values), files, gotchas. -->
**Values:** all constants and settings with readers, copies, tests and UNREAD flags: `TUNABLES.md` (from `scripts/gen_tunables.py`; CI fails if stale). Check it before changing a value.

**What:** one-page static portfolio (Home, Projects, Contact) on GitHub Pages, plus a cron that keeps the abattoir-ops demo awake.
**Stack:** Astro 7 (static), React 19 islands, Tailwind 3, TypeScript strict, pnpm. No tests; CI = lint + `astro check` + build.
**Run:** `pnpm dev` (http://localhost:4321/portfolio/). **Check:** `pnpm lint`, `pnpm typecheck`, `pnpm build`.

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
| Add/edit/remove a project card | `src/site.ts::projects` (fields in `src/site.ts::Project`; only invoice-app sets `demo`, none sets `video`) | nothing; `demo` adds a live-demo button. A `video` link also needs a new `{p.video && ...}` button in `src/components/projects.astro` (renders only `p.repo` + `p.demo`) |
| Name, role, tagline, location | `src/site.ts::site` | |
| GitHub / LinkedIn / email links | `src/site.ts::site` (`github`, `linkedin`, `email`; "" hides the icon) | |
| Contact form target | `src/site.ts::site` (`formspreeId` "mzerrbzv") | read only by `src/components/contact.astro` form action `https://formspree.io/f/${site.formspreeId}` |
| Skills accordion items | `src/site.ts::skills` (4 categories -> string lists) | long list: raise `max-h-[500px]` in `src/React/SkillsList.tsx` |
| Stack strip items | `src/site.ts::stack` (`{ name, icon? }`, `icon` = simple-icons export, e.g. "siPython") | wrong icon name = text only, no error (F4) |
| Stack strip speed | `src/components/logoWall.astro` `.animate-scroll` (60s; 50s at min-width 768px) | keyframes `scroll` in same file |
| Colours | CSS vars in `src/layouts/Layout.astro` (`--sec` #a476ff accent, `--background` #101010, `--white` #dfdfdf) | glitch colours in `src/components/home.astro` |
| Font | `src/layouts/Layout.astro` (`@fontsource-variable/montserrat` import + `font-family`) | `package.json` |
| Hero headline text | `src/components/home.astro` (h1 is hard-coded) | |
| Add a page section | new `src/components/` file with `<section id=...>`, import in `src/pages/index.astro` | `src/components/nav.astro::navItems` |
| Site URL / base path (custom domain, repo rename) | `astro.config.mjs` (`site` "https://henke4rie-oss.github.io", `base` "/portfolio") | `src/site.ts::site` `siteUrl` ("https://henke4rie-oss.github.io/portfolio/"; feeds canonical, og:url, JSON-LD in `src/layouts/Layout.astro`); favicon there uses `BASE_URL`; `.github/workflows/deploy-pages.yml` targets GitHub Pages |
| Keep-awake schedule / target | `.github/workflows/keep-abattoir-awake.yml`: cron `"7,17,27,37,47,57 * * * *"` (every 10 min, string); URL `https://abattoir-ops.onrender.com/` inline in the curl step (`--max-time 90 --retry 3 --retry-delay 15 --retry-all-errors`, s); job `timeout-minutes: 8`; concurrency group `keep-abattoir-awake` (no cancel) | no other copy; abattoir-ops is not a card in `src/site.ts::projects`; no tests |

## F1 Site content
does: single source for every personal string; all components import from it.
entry: `src/site.ts::site`, `src/site.ts::projects`, `src/site.ts::stack`, `src/site.ts::skills`
gotchas: `Project.video` exists but no component renders it yet. `siteUrl` duplicates `astro.config.mjs` `site`+`base`; change both.

## F2 Page shell
does: html head (title, description; canonical, og:url and JSON-LD Person `url` all = `site.siteUrl`), favicon `${BASE_URL}/favicon.png`, global CSS vars, scrollbar, selection colour.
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
files: `src/components/home.astro` (mounts `<SkillsList skills={skills} client:load />` and `<LetterGlitch>` with `glitchColors` ["#5e4491","#A476FF","#241a38"], `glitchSpeed` 33), `src/components/logoWall.astro` (stack strip), `src/React/SkillsList.tsx` ("What I do?" accordion), `src/React/LetterGlitch.tsx`
consts: `src/React/LetterGlitch.tsx::fontSize` (16), `src/React/LetterGlitch.tsx::charWidth` (10), `src/React/LetterGlitch.tsx::charHeight` (20), `src/React/LetterGlitch.tsx::lettersAndSymbols`; 5% of letters per tick inline 0.05 in `src/React/LetterGlitch.tsx::updateLetters`; scroll inline 60s (50s at min-width 768px) on `.animate-scroll` in `src/components/logoWall.astro`
flow: strip: `src/components/logoWall.astro` does `import * as icons from "simple-icons"`, looks up `icons[t.icon]?.path`, renders `[...stack, ...stack]` and keyframes `scroll` moves it -50% (seamless loop; 2nd copy aria-hidden). Accordion: `src/React/SkillsList.tsx` `openItem` state, one category open at a time; data from `src/site.ts::skills`.
gotchas: unknown `icon` name -> `?.path` undefined -> silently text only. Open accordion panel capped by inline `max-h-[500px]` + `overflow-hidden` on the card, so a long list is cut off; category label truncates at `max-w-[200px]` on mobile.

## F5 Projects
does: two-column cards from `projects`: stack chips, summary, title, status, repo button, optional demo button; "More on GitHub" link.
entry: `src/components/projects.astro`

## F6 Contact + footer
does: Formspree POST form (action `https://formspree.io/f/${site.formspreeId}`), inline script `fetch`es it, swaps form for a thank-you on success, alert on error; footer with year and template credit.
files: `src/components/contact.astro`, `src/components/footer.astro`
gotchas: footer credit is required by the MIT template licence (`LICENSE`); keep it.

## F7 Workflows
files: `.github/workflows/ci.yml` (lint, typecheck, build, report-only audit, gitleaks), `.github/workflows/deploy-pages.yml` (push to main builds `dist` and deploys), `.github/workflows/keep-abattoir-awake.yml` (values in "Where to change X"; also `workflow_dispatch`, `permissions: {}`), `scripts/check_feature_map.py` (map checker, stdlib Python, not run by CI)
gotchas: cron minutes avoid :00/:30 on purpose (busy GitHub slots).

Repo files that are not code: `README.md`, `TODO.md`, `CLAUDE.md`, `AGENTS.md`, `docs/adr/` (decision records), `eslint.config.js`, `.pre-commit-config.yaml` (gitleaks), `.claude/settings.json`, `LICENSE`, `CODE_OF_CONDUCT.md`.
