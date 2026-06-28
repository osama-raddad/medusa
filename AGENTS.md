# Medusa Core — Agent Guide

Open-source commerce platform. TypeScript monorepo with 30+ modular commerce packages.

This is the canonical guidance file for AI agents working in this repository. It is mirrored
by `CLAUDE.md` at the repo root. Several subdirectories contain their own scoped `AGENTS.md`
with area-specific rules — read the nearest one when working inside that area.

## Scoped guides

| Area | Guide |
| --- | --- |
| Main package (API routes, jobs, subscribers, loaders) | `packages/medusa/AGENTS.md` |
| Commerce modules (services, models, migrations) | `packages/modules/AGENTS.md` |
| Predefined workflows and steps | `packages/core/core-flows/AGENTS.md` |
| Core runtime/framework | `packages/core/framework/AGENTS.md` |
| Admin dashboard (React) | `packages/admin/dashboard/AGENTS.md` |
| Full-stack integration tests | `integration-tests/AGENTS.md` |
| Documentation site | `www/AGENTS.md` |

## 1. Codebase Structure

```
/packages/
├── medusa/              # Main Medusa package (HTTP API, loaders, jobs, subscribers)
├── core/                # Core framework packages
│   ├── framework/       # Core runtime (HTTP, database, container, config)
│   ├── types/           # TypeScript definitions
│   ├── utils/           # Utilities, decorators, base service
│   ├── workflows-sdk/   # Workflow composition primitives
│   ├── core-flows/      # Predefined workflows and steps
│   ├── modules-sdk/     # Module development SDK
│   ├── orchestration/   # Workflow/transaction orchestration engine
│   └── js-sdk/          # Client JS SDK
├── modules/             # 30+ commerce modules
│   ├── product/, order/, cart/, payment/, pricing/ ...
│   └── providers/       # 15+ provider implementations
├── admin/               # Dashboard packages
│   └── dashboard/       # React admin UI (Vite + Vitest)
├── cli/                 # CLI tools
├── design-system/       # UI components (@medusajs/ui)
└── ...
/integration-tests/      # Full-stack integration tests
/www/                    # Documentation site (apps: book, resources, ui, user-guide, cloud, api-reference)
```

**Key directories:**
- `packages/core/framework/` - Core runtime, HTTP, database, container
- `packages/medusa/src/api/` - API routes (admin, store, auth)
- `packages/modules/` - Commerce feature modules
- `packages/core/core-flows/` - Reusable workflows used by API routes
- `packages/admin/dashboard/` - Admin React app

## 2. Build System & Commands

**Package manager**: Yarn 3.2.1 with node-modules linker. Build orchestration via Turborepo.

```bash
# Install dependencies
yarn install

# Build all packages
yarn build

# Build a specific package
yarn workspace @medusajs/medusa build

# Watch mode (run in a package directory)
yarn watch
```

After changing a package, rebuild it (or run `yarn watch` once) before depending packages can
see the change. Many packages compile TypeScript with project references and `tsc-alias`.

## 3. Testing

**Frameworks:** Jest 29.7.0 (backend/core), Vitest 3.0.5 (admin/frontend).

```bash
# All unit tests (turbo)
yarn test

# Integration test suites
yarn test:integration:packages   # per-package integration tests
yarn test:integration:http       # HTTP integration tests
yarn test:integration:api        # API integration tests
yarn test:integration:modules    # module integration tests
```

**Test locations:**
- Unit tests: `__tests__/` directories alongside source
- Package integration tests: `packages/*/integration-tests/__tests__/`
- HTTP/API integration tests: `integration-tests/http/__tests__/`, `integration-tests/api/`

**Patterns:**
- File extension: `.spec.ts` or `.test.ts`
- Unit tests: `describe`/`it` blocks
- Integration tests: custom test runners with DB setup (see `integration-tests/AGENTS.md`)

## 4. Code Style

**Formatting (Prettier):**
- No semicolons
- Double quotes
- 2-space indentation
- ES5 trailing commas
- Always use parens in arrow functions

**TypeScript:**
- Target ES2021, Module Node16
- Strict null checks enabled
- Decorators enabled (experimental)

**Naming:**
- Files: kebab-case (`define-config.ts`)
- Types/Interfaces/Classes: PascalCase
- Functions/Variables: camelCase
- Constants: SCREAMING_SNAKE_CASE
- DB fields: snake_case

**Exports:** barrel exports via `export * from`; named re-exports for specific items.

**General:** NEVER use emojis.

**Lint:**
```bash
yarn lint           # eslint across the repo
yarn lint:path <p>  # eslint a specific path
```

## 5. Architecture Patterns

### 5.1 Module Pattern — Services with Decorators

Services extend `MedusaService<T>` with typed model definitions, inject dependencies via the
constructor, and use decorators for cross-cutting concerns.

**Key decorators:**
- `@InjectManager()` — inject entity manager (use on public methods)
- `@InjectTransactionManager()` — inject transaction manager (use on protected methods)
- `@MedusaContext()` — inject shared context as a parameter
- `@EmitEvents()` — emit domain events after the operation

```typescript
export class OrderModuleService
  extends MedusaService<{ Order: { dto: OrderDTO } }>({ Order })
  implements IOrderModuleService
{
  @InjectManager()
  @EmitEvents()
  async deleteOrders(
    ids: string[],
    @MedusaContext() sharedContext: Context = {}
  ) {
    return await this.deleteOrders_(ids, sharedContext)
  }

  @InjectTransactionManager()
  protected async deleteOrders_(
    ids: string[],
    @MedusaContext() sharedContext: Context = {}
  ) {
    await this.orderService_.softDelete(ids, sharedContext)
  }
}
```

Reference: `packages/modules/order/src/services/order-module-service.ts`,
`packages/modules/api-key/src/services/api-key-module-service.ts`.

### 5.2 API Route Pattern

- Named exports for HTTP methods: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`
- Type requests with `AuthenticatedMedusaRequest<T>` or `MedusaRequest<T>`
- Type responses with `MedusaResponse<T>`
- Access dependencies via `req.scope`
- Call workflows from `@medusajs/core-flows`

```typescript
import { deleteOrderWorkflow } from "@medusajs/core-flows"
import { HttpTypes } from "@medusajs/framework/types"
import {
  AuthenticatedMedusaRequest,
  MedusaResponse,
} from "@medusajs/framework/http"

export const DELETE = async (
  req: AuthenticatedMedusaRequest,
  res: MedusaResponse<HttpTypes.AdminOrderDeleteResponse>
) => {
  const { id } = req.params

  await deleteOrderWorkflow(req.scope).run({
    input: { id },
  })

  res.status(200).json({
    id,
    object: "order",
    deleted: true,
  })
}
```

Common patterns: filters via `req.filterableFields`, pagination via `req.queryConfig.pagination`,
fields via `req.queryConfig.fields`, resolve services via
`req.scope.resolve(ContainerRegistrationKeys.QUERY)`.

Reference: `packages/medusa/src/api/admin/orders/route.ts`,
`packages/medusa/src/api/admin/payment-collections/[id]/route.ts`.

### 5.3 Workflow Pattern

- Define steps with `createStep(id, mainAction, compensationAction?)`, returning
  `StepResponse(result, compensationData)`
- Compose with `createWorkflow(id, fn)`, typed via `WorkflowData<T>` / `WorkflowResponse<T>`
- Chain steps; use `transform()`, `when()`, `parallelize()`
- Query data with `useQueryGraphStep()`; emit events via `createHook()`

```typescript
export const deletePromotionsStep = createStep(
  "delete-promotions",
  async (ids: string[], { container }) => {
    const promotionModule = container.resolve<IPromotionModuleService>(
      Modules.PROMOTION
    )
    await promotionModule.softDeletePromotions(ids)
    return new StepResponse(void 0, ids)
  },
  async (idsToRestore, { container }) => {
    if (!idsToRestore?.length) return
    const promotionModule = container.resolve<IPromotionModuleService>(
      Modules.PROMOTION
    )
    await promotionModule.restorePromotions(idsToRestore)
  }
)
```

```typescript
export const deletePromotionsWorkflow = createWorkflow(
  "delete-promotions",
  (input: WorkflowData<{ ids: string[] }>) => {
    const deletedPromotions = deletePromotionsStep(input.ids)
    const promotionsDeleted = createHook("promotionsDeleted", {
      ids: input.ids,
    })
    return new WorkflowResponse(deletedPromotions, {
      hooks: [promotionsDeleted],
    })
  }
)
```

Reference: `packages/core/core-flows/src/promotion/steps/delete-promotions.ts`,
`packages/core/core-flows/src/promotion/workflows/delete-promotions.ts`,
`packages/core/core-flows/src/order/workflows/update-order.ts`.

### 5.4 Error Handling

Use `new MedusaError(type, message)` with contextual, user-friendly messages. Validate inputs
early in services and workflow steps.

Common types: `MedusaError.Types.NOT_FOUND`, `MedusaError.Types.INVALID_DATA`,
`MedusaError.Types.NOT_ALLOWED`.

```typescript
import { MedusaError, validateEmail } from "@medusajs/framework/utils"

if (!entity) {
  throw new MedusaError(
    MedusaError.Types.NOT_FOUND,
    `Order with id: ${id} was not found`
  )
}

if (input.email) {
  validateEmail(input.email)
}

if (order.status === "cancelled") {
  throw new MedusaError(
    MedusaError.Types.NOT_ALLOWED,
    "Cannot update a cancelled order"
  )
}
```

Reference: `packages/core/utils/src/modules-sdk/medusa-internal-service.ts`,
`packages/core/core-flows/src/order/workflows/update-order.ts`.

### 5.5 Common Import Patterns

**Path aliases (configured per package in tsconfig.json):** `@models`, `@types`, `@services`,
`@repositories`, `@utils`.

```typescript
// Utils and decorators
import {
  InjectManager,
  InjectTransactionManager,
  MedusaContext,
  MedusaError,
  MedusaService,
  EmitEvents,
  Modules,
} from "@medusajs/framework/utils"

// Types
import type {
  Context,
  DAL,
  IOrderModuleService,
} from "@medusajs/framework/types"

// Workflows
import {
  WorkflowData,
  WorkflowResponse,
  createStep,
  createWorkflow,
  transform,
} from "@medusajs/framework/workflows-sdk"

// Core flows
import { deleteOrderWorkflow } from "@medusajs/core-flows"

// HTTP
import {
  AuthenticatedMedusaRequest,
  MedusaResponse,
} from "@medusajs/framework/http"
```

## 6. Contributing Workflow

- Develop on the designated feature branch; create it locally if needed.
- Rebuild changed packages (`yarn build` / `yarn watch`) before testing or depending packages.
- If a change should produce a new published version, add a changeset (see `CONTRIBUTING.md`,
  the changesets guide). Many packages require an accompanying changeset.
- Follow the code style above; run `yarn lint` and the relevant test suite before pushing.
- See `CONTRIBUTING.md` for the full contribution process and `SECURITY.md` for disclosures.
