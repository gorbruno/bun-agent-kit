---
name: bun-watch-mode
description: Restart processes on file changes with bun --watch (replaces nodemon / nest --watch / ts-node-dev). Use whenever a task wants auto-reload during development.
license: MIT
metadata:
  author: bun-agent-kit
  version: '1.0'
  framework: bun
  frameworkVersion: '>=1.0'
---

# bun-watch-mode (bun --watch)

Bun has a built-in watch mode that restarts a process when files change - no nodemon or ts-node-dev required.

## Usage

```bash
bun --watch ./src/main.ts
bun --watch run start      # watch while running a script
```

## What it does

- Watches the module graph and restarts your entrypoint on change.
- Adds `--watch` to `bun test` for test re-run on change (`bun test --watch`).

## Rules

- Use `bun --watch` for dev servers instead of adding nodemon to your deps.
- For a NestJS-style project, prefer `bun --watch ./src/main.ts` (Bun runs TS directly, no separate compile step needed).
- Runtime flags like `--watch` are per-invocation; if you always want watch in dev, note it in the project's scripts, not in bunfig.

See also: [references/watch-mode.md](references/watch-mode.md) for examples.
