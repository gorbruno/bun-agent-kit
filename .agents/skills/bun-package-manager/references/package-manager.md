# bun-package-manager - examples

All commands assume Bun is installed (`bun --version`).

## Install everything

```bash
bun install
# or, frozen for CI (fails if lockfile would change):
bun install --frozen-lockfile
```

## Add / remove / update

```bash
bun add react              # runtime dependency
bun add -d vitest          # dev dependency (also: --optional, --peer)
bun add react@19.1.1       # exact version
bun remove react
bun update react           # within semver range in package.json
bun update --latest        # bump all to latest
```

## Run scripts & bins

```bash
bun start                  # npm run start
bun run start:dev
bunx tsx script.ts         # npx tsx script.ts
bun ./src/main.ts          # node ./src/main.ts
```

## Migrating an existing npm project to bun.lock

```bash
# 1) from the project root that has package.json + package-lock.json
bun install
# -> resolves deps and writes bun.lock; node_modules stays Node-compatible
# 2) verify
cat bun.lock | head
```

## Allow a package's lifecycle scripts (postinstall etc.)

Some packages (e.g. esbuild, sharp) need their postinstall scripts. Bun skips third-party scripts by default; opt in:

```json
{
  "name": "my-app",
  "trustedDependencies": ["esbuild"]
}
```

```bash
bun install
```

## Workspaces (monorepo)

```json
{
  "name": "monorepo",
  "workspaces": ["packages/*"]
}
```

```bash
bun install
# run a script across every workspace package matching a glob:
bun --filter 'packages/*' build
# list packages in a workspace set:
bun pm ls
```

## Scripts that expect `node` in the shebang

```bash
# `#!/usr/bin/env node` is respected; Bun runs that bin with the system node.
# Force Bun's runtime instead:
bun --bun <script>
```
