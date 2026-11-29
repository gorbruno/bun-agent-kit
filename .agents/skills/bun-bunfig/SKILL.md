---
name: bun-bunfig
description: Configure Bun with bunfig.toml - install settings, registry, preload, test config, server port, and environment. Use whenever a task needs persistent Bun options that would otherwise be CLI flags or .npmrc entries.
license: MIT
metadata:
  author: bun-agent-kit
  version: '1.0'
  framework: bun
  frameworkVersion: '>=1.0'
---

# bun-bunfig (bunfig.toml)

`bunfig.toml` is Bun's per-project config file (next to `package.json`). Prefer it over scattering CLI flags or `.npmrc` entries when a setting should be persistent for the whole project/team.

## Where it lives

- Project: `<project>/bunfig.toml` (auto-loaded)
- Global: `~/.bunfig.toml` (user-level defaults)

## What you can set

- **Install** defaults: `[install]` - registry, `trustedDependencies`, `exact` pinning, `saveTextLockfile`, concurrency.
- **Test** defaults: `[test]` - what `bun test` uses by default (preload, coverage flags).
- **Server** defaults: `[serve]` - `static`/`routes`/`port` for file serving, and `Bun.serve` defaults in `[serve]`.
- **Preload**: `preload = [...]` - TS/JS modules imported before any entrypoint (like a global setup).
- **Runtime flags**: `[bun]` / `[debugger]` - e.g. `SHELL`, debugger port, `fifo` for shell.

## Rules

- Keep `bunfig.toml` small: put persistent project defaults there, put one-off flags on the CLI.
- For registries/private packages, `[install] registry = "..."` overrides the public npm registry; scoped registry support exists (via `.npmrc`).
- `preload` is a great place for polyfills or setup so every entrypoint (and test) picks it up.
- If a setting exists as both CLI flag and bunfig, the CLI flag generally wins for that invocation.

See also: [references/bunfig.md](references/bunfig.md) for a sample `bunfig.toml` and how to verify it applies.
