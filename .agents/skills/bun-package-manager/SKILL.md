---
name: bun-package-manager
description: Install, update and run packages with Bun instead of npm/npx/yarn/pnpm. bun install, bunx, bun add/rm/update, workspaces, lockfile. Use whenever a task says to install a package, run an npm script, or invoke an npx binary.
license: MIT
metadata:
  author: bun-agent-kit
  version: '1.0'
  framework: bun
  frameworkVersion: '>=1.0'
---

# bun-package-manager (instead of npm / npx)

Use bun, never npm. Bun's package manager is a drop-in replacement for npm that works in existing Node.js projects (package.json + node_modules).

## Command map (npm -> bun)

| npm                              | bun                                  |
| -------------------------------- | ------------------------------------ |
| npm install                      | bun install                          |
| npm i <pkg> / npm install -D     | bun add <pkg> / bun add -d <pkg>     |
| npm uninstall <pkg>              | bun remove <pkg>                     |
| npm update                       | bun update                           |
| npm run <script>                 | bun <script> / bun run <script>      |
| npx <bin>                        | bunx <bin>                           |
| npm ls / npm outdated            | bun pm ls / bun pm ls --outdated     |
| node <file>                      | bun <file>                           |
| npm exec <local-bin>             | bun <local-bin>                      |

## Rules

- bun install writes bun.lock and creates a Node-compatible node_modules. In CI use bun install --frozen-lockfile.
- Migrating an existing project: bun install reads package.json / package-lock.json / yarn.lock, resolves deps, and writes bun.lock - no manual steps. Let Bun generate bun.lock naturally; keep your existing source files.
- Lifecycle scripts of third-party packages are NOT run by default (security). To run them for a package, add it to trustedDependencies in package.json, then bun install again. Your own project's pre/postinstall scripts do run.
- bunx runs a package without installing it persistently (like npx). Use it for one-off CLI tools (bunx tsx, bunx nest, bunx skills). Prefer bunx over commands that need a separate global npm install.
- bun <script> runs the matching package.json script. For a script that expects node in the shebang, Bun respects it (use bun --bun <script> to force Bun's runtime - see bun-nodejs-compat).

See also: [references/package-manager.md](references/package-manager.md) for runnable examples (install, workspaces, monorepo filter).
