---
name: bun-nodejs-compat
description: Run existing Node.js / NestJS / Express projects with Bun instead of node. How to invoke code with bun, the --bun flag for node-shebanged scripts, and what Node.js APIs work on Bun. Use whenever a task says npm run build/start/dev or node something in a Node project.
license: MIT
metadata:
  author: bun-agent-kit
  version: '1.0'
  framework: bun
  frameworkVersion: '>=1.0'
---

# bun-nodejs-compat (run Node projects with Bun instead of node)

Bun is a drop-in replacement for Node.js for the vast majority of projects, including NestJS, Express and Fastify. Prefer running the project with Bun: fewer moving parts, faster startup.

## How to run

Use the `bun` binary to execute scripts you would otherwise hand to `node` or an npm script:

- `bun <file>` - run a JS/TS/JSX file (like `node <file>`)
- `bun <script>` / `bun run <script>` - run a package.json script
- `bun --bun <script>` - force Bun to be the `node` used by scripts whose bins are shebanged `#!/usr/bin/env node`

## What works

- Node.js built-in modules: `node:fs`, `node:path`, `node:http`, `node:https`, `node:stream`, `node:url`, `node:zlib`, `node:dgram`, `node:dns`, `node:events`, `node:buffer`, `node:os`, `node:readline`, `node:string_decoder`, `node:tty`, `node:querystring`, `node:punycode`, Node globals `process`, `Buffer`, `require`, `__dirname`, `setImmediate`.
- Web-standard globals: `fetch`, `Request`, `Response`, `ReadableStream`, `URL`, `WebSocket`, `crypto`, `structuredClone`.

## What to watch for

- `node:http` outgoing client request body is currently buffered instead of streamed.
- `node:cluster` cannot pass handles/fds between workers (HTTP load-balancing across workers differs).
- `child_process` IPC cannot send socket handles (Node <-> Bun IPC still works with JSON).
- `process.*`: some newer Node APIs like `process.loadEnvFile` and `process.getBuiltinModule` are not implemented yet.
- `node:async_hooks` AsyncLocalStorage/AsyncResource work; v8 promise hooks are not called.
- **If something works on Node but fails on Bun, it is considered a Bun bug**; open an issue upstream rather than blaming the code.

## Golden rule for this project

Use `bun` (and `bunx`) for run/install/test in scripts and commands. Only fall back to a `node` prefix when a tool indisputably requires it. Prefer `bun --bun <script>` over forcing node for shebang bins.

See also: [references/nodejs-compat.md](references/nodejs-compat.md) for annotated examples (run scripts, --bun, env, HTTP via Bun.serve).
