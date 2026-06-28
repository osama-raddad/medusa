# `@medusajs/core-flows` — Predefined Workflows

Reusable workflows and steps consumed by API routes and other packages. Organized by domain
(`order/`, `cart/`, `product/`, `promotion/`, `payment/`, ...). See the repo-root `AGENTS.md`
for global conventions.

## Domain layout

Each domain folder typically contains:

- `steps/` — single-responsibility steps created with `createStep(...)`
- `workflows/` — compositions created with `createWorkflow(...)`
- `utils/` — shared helpers
- `index.ts` — barrel exports

## Step conventions

- `createStep(id, mainAction, compensationAction?)`; return `StepResponse(result, compensationData)`.
- The compensation function rolls back using the data returned from the main action; guard for
  empty/undefined input.
- Resolve modules inside the step via `container.resolve<I...Service>(Modules.X)`.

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

## Workflow conventions

- `createWorkflow(id, fn)`; type input with `WorkflowData<T>`, return `WorkflowResponse<T>`.
- Compose with `transform()`, `when()`, `parallelize()`; query with `useQueryGraphStep()`.
- Expose extension points with `createHook(...)` and return them in the response `hooks`.

Reference: `src/promotion/steps/delete-promotions.ts`,
`src/promotion/workflows/delete-promotions.ts`, `src/order/workflows/update-order.ts`.

## Build & test

```bash
yarn workspace @medusajs/core-flows build
yarn workspace @medusajs/core-flows test
```
