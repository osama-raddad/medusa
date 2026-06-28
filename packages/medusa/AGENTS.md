# `@medusajs/medusa` — Main Package

The HTTP application: API routes, middlewares, loaders, scheduled jobs, subscribers, and
feature flags. See the repo-root `AGENTS.md` for global conventions.

## Layout (`src/`)

- `api/` — HTTP routes, split by surface: `admin/`, `store/`, `auth/`, plus `hooks/`,
  `middlewares.ts`, and shared `utils/`
- `loaders/` — application bootstrap loaders
- `jobs/` — scheduled jobs
- `subscribers/` — event subscribers
- `commands/` — CLI commands exposed by the package
- `core-flows/`, `modules/` — wiring of default modules and flows
- `feature-flags/`, `policies/`, `migration-scripts/`, `instrumentation/`

## API route conventions

- One folder per path segment; dynamic segments use `[param]` folders (e.g. `orders/[id]/`).
- Export HTTP handlers as named exports: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`.
- Type the request with `AuthenticatedMedusaRequest<T>` (authenticated surfaces) or
  `MedusaRequest<T>`; type the response with `MedusaResponse<T>` using `HttpTypes` from
  `@medusajs/framework/types`.
- Do business logic in workflows from `@medusajs/core-flows`, not inline in the route.
- Resolve services/utilities from `req.scope`. Use `req.filterableFields`,
  `req.queryConfig.pagination`, and `req.queryConfig.fields` for list endpoints.

Reference: `src/api/admin/orders/route.ts`,
`src/api/admin/payment-collections/[id]/route.ts`, `src/api/middlewares.ts`.

## Build & test

```bash
yarn workspace @medusajs/medusa build
yarn workspace @medusajs/medusa test
```

Full-stack HTTP/API behavior is covered by `/integration-tests` rather than unit tests here.
