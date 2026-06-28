# `@medusajs/dashboard` — Admin UI

The React admin application (Vite + React + Vitest), using `@medusajs/ui` components and the
JS SDK to talk to the Medusa API. See the repo-root `AGENTS.md` for global conventions.

## Layout (`src/`)

- `routes/` — route components (admin pages)
- `components/` — reusable UI building blocks
- `hooks/` — data-fetching and UI hooks
- `providers/`, `dashboard-app/`, `lib/`, `utils/`
- `i18n/` — translations (validated via scripts)
- `app.tsx`, `main.tsx`, `index.ts` — entry points and extension exports

## Conventions

- This is frontend code: TypeScript + TSX, React function components and hooks.
- Tests use **Vitest** (`*.test.ts`/`*.test.tsx`), not Jest.
- Build runs a typecheck first (`tsgo --noEmit`) then bundles with tsup.
- Static data (e.g. currencies) is generated — do not hand-edit generated files; run the
  `generate:*` scripts instead.
- i18n: validate translations with `yarn workspace @medusajs/dashboard i18n:validate`.
- Follow repo formatting (no semicolons, double quotes, 2-space indent).

## Commands

```bash
yarn workspace @medusajs/dashboard dev        # local dev server (Vite)
yarn workspace @medusajs/dashboard typecheck
yarn workspace @medusajs/dashboard test       # Vitest
yarn workspace @medusajs/dashboard lint
yarn workspace @medusajs/dashboard build
```
