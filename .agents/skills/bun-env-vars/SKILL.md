---
name: bun-env-vars
description: Read environment variables in Bun - Bun.env, automatic .env loading, Bun's env-file arguments, and how it replaces dotenv/process.env patterns. Use whenever a task reads configuration from environment variables.
license: MIT
metadata:
  author: bun-agent-kit
  version: '1.0'
  framework: bun
  frameworkVersion: '>=1.0'
---

# bun-env-vars (environment variables)

Bun loads environment variables for you - no dotenv dependency needed.

## Key facts

- **`Bun.env`** is a plain object with the loaded environment variables (also still available via `process.env`).
- **Auto-loaded `.env` files**: Bun loads `.env`, `.env.production`/`.env.development`, `.env.local`, plus `.env.{NODE_ENV}` variants automatically when you run `bun`/`bunx`.
- **Explicit file**: `bun --env-file=.env.custom ./src/main.ts` loads a specific file first (also `--env-file-if-exists` to not fail on a missing one).
- **`.env` precedence**: real shell/process env beats `.env`, and `.env.{mode}` beats `.env`.

## Rules

- Don't add `dotenv` to dependencies; Bun already loads `.env`.
- Use `process.env` or `Bun.env` - both work; prefer `Bun.env` when writing Bun-native code, but keep `process.env` for drop-in Node compatibility.
- Don't check secrets (`API_KEY`, `DATABASE_URL`) into the repo: put them in `.env` (gitignored) or in your CI secret store.
- To make a var available in all tests, put it in `.env.test` and set `NODE_ENV=test`, or use a `[test] preload` in bunfig.

See also: [references/env-vars.md](references/env-vars.md) for examples.
