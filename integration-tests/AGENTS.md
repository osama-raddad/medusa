# Integration Tests

Full-stack integration tests that boot a Medusa application against a real database. See the
repo-root `AGENTS.md` for global conventions.

## Layout

- `http/` — HTTP-level API tests (`__tests__/`)
- `api/` — API integration tests
- `modules/` — cross-module integration tests
- `factories/`, `helpers/`, `environment-helpers/` — shared setup utilities
- `setup.js`, `setup-env.js`, `globalSetup`/`globalTeardown`, `jest.config.js` — runner config

## Conventions

- Tests are Jest `*.spec.ts` files under `__tests__/` directories.
- They require a running/available Postgres (and Redis for some suites). Use the provided
  helpers and factories to create app state rather than seeding by hand.
- Build the packages under test first (`yarn build` / `yarn watch`) so changes are picked up.

## Running

From the repo root:

```bash
yarn test:integration:http
yarn test:integration:api
yarn test:integration:modules
```

See `integration-tests/README.md` and the local-development docs for environment setup.
