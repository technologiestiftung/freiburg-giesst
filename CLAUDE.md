# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Freiburg frontend of Gieß den Kiez: a copy of upstream `technologiestiftung/giessdenkiez-de` with full history. Workspace-wide rules (remotes, branching, data protection, keeping upstream merges small) are in `../../CLAUDE.md`.

## Commands

Node version from `.nvmrc` (v24). Env comes from `.env` / `.env.local` / `.env.dev` (see `.env.sample`).

- `npm run dev` – Vite dev server on http://localhost:5173
- `npm run build` – `tsc && vite build` (type check is part of the build)
- `npm run lint` – ESLint (flat config, `@technologiestiftung/eslint-config`, no default exports)
- `npm run prettier` / `npm run prettier:ci` – format / check (tabs, TSB Prettier config + Tailwind plugin)
- `npm run test:unit` – Vitest, only `tests/unit/**/*.test.ts`
  - single file: `npx vitest run --config ./tests/unit/vitest.config.ts tests/unit/baby-tree-water-needs.test.ts`
- `npm run test:e2e` – Playwright (chromium, webkit, Mobile Chrome, Mobile Safari)
  - needs a local Supabase stack from `freiburg-giesst-postgres-api` (`npx supabase start`); `tests/e2e/global-setup.ts` refuses non-local Supabase URLs
  - locally the webServer runs `VITE_PW_TEST=true npm run build && npm run preview`
  - single test / project: `npx playwright test --config=tests/e2e/playwright.config.ts tests/e2e/navigation.test.ts --project=chromium`

CI (`linting-and-unit-tests.yml`) runs `prettier:ci`, `lint` and `test:unit` on PRs into `dev`, `staging` and `main`. E2E checks out the private `freiburg-giesst-postgres-api@staging`. Branch flow: `dev` → `staging` → `main`; `warnForPRIntoMain.yml` flags PRs into `main` that do not come from `staging`.

## Architecture

React 19 + TypeScript + Vite + Tailwind 3, state in Zustand, map in Mapbox GL, charts in D3. No router library and no data-fetching library.

- **Layout** (`src/app.tsx`): the `<Map />` is always mounted full-screen. The `<Router />` UI sits in a `pointer-events-none` grid layer on top of it, so overlays must opt back in with `pointer-events-auto`.
- **Routing** (`src/components/router/`): `useUrlState` (Zustand) holds a `URL` object and writes it to `window.history` (search-param changes are debounced 500 ms and tracked in Matomo). `router.tsx` switches on `url.pathname` (`/map`, `/profile`, `/profile/reset-password`, `/about`, `/stats`). The selected tree is the `?treeId=` search param; filters and language are also restored from the URL (`filter-store.recoverUrlParams`). Use `setPathname` / `addSearchParam` / `removeSearchParam` instead of `history` directly.
- **Stores**: one Zustand store per feature, colocated (`map-store`, `filter-store`, `tree-detail/stores/*`, `stats/store`, `splash-store`, `error/error-store`), plus `src/auth/auth-store.tsx` and `src/shared-stores/` (profile, contact recipient).
- **Map** (`src/components/map/hooks/`): `use-map-setup.tsx` creates the map and adds sources. Trees come from a Mapbox **vector tileset** (`VITE_MAPBOX_TREES_TILESET_URL` / `_LAYER`) that the harvester rebuilds daily with rain and watering data baked in. They are not loaded from Supabase. Circle colouring and filtering are Mapbox expressions in `use-tree-circle-style.tsx`, interaction is in `use-map-trees-interaction.tsx`, and constants are in `use-map-constants.tsx`. The pumps layer loads `VITE_MAP_PUMPS_SOURCE_URL`; Freiburg has no pumps and serves an empty GeoJSON there.
- **Backend access**: Supabase via `src/auth/supabase-client.ts` (anon key) – tables `trees`, `trees_watered`, `trees_adopted`, `profiles`, plus the edge functions `gdk_stats`, `check_contact_request` and `submit_contact_request` (these live in `freiburg-giesst-postgres-api`). Exception: `remove_account` is called with a plain `fetch` to `/rest/v1/rpc` in `shared-stores/profile-store.tsx`.
- **Water-need logic**: `tree-detail/hooks/use-tree-water-needs-data.tsx` + `use-tree-age-classification.tsx` (+ `use-special-districts.tsx`, `utils/use-is-in-vegetation-period.tsx`). This is the only code with unit tests (`tests/unit/*-water-needs*.test.ts`).
- **i18n**: `src/i18n/de.ts` and `en.ts` must match the `Content` type in `content-types.ts`. Add every new string to all three. Components read text via `useI18nStore().i18n()`.

## Env and Docker

`import.meta.env.VITE_*` is the only config mechanism. Freiburg also builds a runtime-configurable Docker image (`Dockerfile`, published to GHCR by `release.yml` on a GitHub release):

- `vite build --mode docker` activates the `runtime-env` plugin in `vite.config.ts`, which rewrites `import.meta.env.VITE_X` → `window.__ENV__.VITE_X` in `src/` and injects `/env.js` (also for the Matomo snippet in `index.html`).
- `docker/40-env.sh` writes `/env.js` on container start from a hard-coded variable list and fails if a required one is missing.
- **When adding a new `VITE_*` variable**, also add it to the `VARS` list in `docker/40-env.sh` (mark `optional` if it may be empty), to `.env.sample`, and to the env block in `.github/workflows/e2e-tests.yml` if E2E needs it.

## Freiburg vs. upstream

- `README.md` and `README_DEV.md` stay identical to upstream; Freiburg-specific differences (no pumps harvester, cron job for `rain.yml`) go into `README_FREIBURG.md`.
- Freiburg-only so far: `Dockerfile`, `docker/`, `.dockerignore`, the `runtime-env` plugin in `vite.config.ts`, and the Freiburg values and private API checkout in `e2e-tests.yml`. Keep further city-specific changes in env vars or separate files where possible.
