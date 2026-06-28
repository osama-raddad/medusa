# Commerce Modules

Each subdirectory is a self-contained commerce module (`@medusajs/order`, `@medusajs/product`,
`@medusajs/cart`, ...). `providers/` holds provider implementations (payment, file, notification,
auth, etc.). See the repo-root `AGENTS.md` for global conventions.

## Module layout (`src/`)

Typical structure (see `order/` for a full example):

- `index.ts` — module definition: `export default Module(Modules.X, { service })`
- `services/` — `*-module-service.ts` (public API, extends `MedusaService`) plus internal services
- `models/` — data models (one file per entity, `index.ts` barrel)
- `repositories/` — data-access layer
- `migrations/` — MikroORM migrations
- `types/`, `utils/`, `joiner-config.ts`, `schema/`

## Service conventions

- The module service extends `MedusaService<{ ... }>({ Model })` and implements its
  `I<X>ModuleService` interface from `@medusajs/framework/types`.
- Public methods: `@InjectManager()` (+ `@EmitEvents()` when emitting). Protected workers:
  `@InjectTransactionManager()`. Pass `@MedusaContext() sharedContext` through.
- Throw `MedusaError` with the appropriate `MedusaError.Types.*` for validation/not-found.

Reference: `order/src/services/order-module-service.ts`,
`api-key/src/services/api-key-module-service.ts`.

## Models & migrations

- Models use the model DSL; DB fields are `snake_case`.
- When a model changes, generate a migration (do not hand-edit existing ones):

```bash
yarn workspace @medusajs/order migration:create
yarn workspace @medusajs/order migration:up
```

## Build & test

```bash
yarn workspace @medusajs/order build
yarn workspace @medusajs/order test               # unit tests under src/
yarn workspace @medusajs/order test:integration    # integration-tests/__tests__/*.spec.ts
```

Add a changeset when a module change should publish a new version (see `CONTRIBUTING.md`).
