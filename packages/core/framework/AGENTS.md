# `@medusajs/framework` — Core Runtime

The runtime that ties modules, workflows, HTTP, and persistence together. Most other packages
import from its subpath exports (`@medusajs/framework/utils`, `/types`, `/http`,
`/workflows-sdk`). See the repo-root `AGENTS.md` for global conventions.

## Layout (`src/`)

- `http/` — HTTP server, request/response types, middlewares
- `database/` — DB connection, MikroORM integration
- `container.ts`, `modules-sdk/` — dependency container and module loading
- `config/` — `defineConfig` and configuration loading
- `workflows/`, `workflows-sdk/`, `orchestration/` — workflow execution surface
- `links/`, `subscribers/`, `jobs/`, `policies/`, `logger/`, `telemetry/`
- `mikro-orm-cli/`, `migrations/` — ORM tooling
- `zod/`, `utils/`, `types/`, `feature-flags/`

## Conventions

- This package defines the public decorators and base classes (`MedusaService`,
  `@InjectManager`, `@InjectTransactionManager`, `@MedusaContext`, `@EmitEvents`, `MedusaError`).
  Changes here ripple across every module — prefer additive, backward-compatible changes.
- Keep subpath export surfaces stable; update barrels intentionally.
- Public types belong in `@medusajs/types`; re-export through framework where appropriate.

## Build & test

```bash
yarn workspace @medusajs/framework build
yarn workspace @medusajs/framework test
```

Changes here almost always need a changeset (see `CONTRIBUTING.md`).
