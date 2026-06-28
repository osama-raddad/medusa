# Documentation Site

The documentation monorepo (`www/`). Holds the content and code for all docs projects under
`apps/`: `book` (main docs), `resources`, `ui`, `user-guide`, `cloud`, `api-reference`, plus
`bloom` and `docs`. See the repo-root `AGENTS.md` for global conventions.

## Conventions

- Content is authored in MDX. Follow the existing structure and component usage of the app you
  are editing — each app has its own components and conventions.
- Prose style is checked with Vale (`.vale.ini`, `www/vale/`); keep language clear and concise.
- Do not hand-edit generated reference output (e.g. API reference); update the source instead.
- When working in Claude Code, the `writing-docs` skill encodes the house rules for MDX changes
  across these apps — load it before modifying MDX files.

## Commands

Run within `www/` (its own Yarn workspace + Turborepo):

```bash
cd www
yarn install
# build/dev/lint via the app's package scripts, e.g.
yarn workspace book dev
```

Refer to `www/README.md` for the list of projects and their individual setup.
