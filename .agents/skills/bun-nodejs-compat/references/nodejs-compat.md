# bun-nodejs-compat - examples

## Run a package.json script with Bun

Suppose `package.json` has:

```json
{
  "scripts": {
    "start": "node dist/main",
    "build": "nest build",
    "test": "vitest run"
  }
}
```

Run them with Bun (Bun reads the script; the shebang inside is respected):

```bash
bun start
bun run build
bun run test
bun ./src/main.ts  # -- run a TS entrypoint directly
```

## Force Bun as `node` for shebang bins

CLI packages (e.g. `nest`, `tsc`) ship a bin with `#!/usr/bin/env node`. By default Bun runs that bin with the system Node. To force Bun:

```bash
bun --bun run start
bunx --bun tsx ./src/main.ts
```

## Node.js built-ins still work

```ts
import { readFileSync } from 'node:fs';
import { dirname, join } from 'node:path';
import { fileURLToPath } from 'node:url';

const here = dirname(fileURLToPath(import.meta.url));
console.log(readFileSync(join(here, 'x.json'), 'utf8'));

console.log(process.env.NODE_ENV);      // process works
console.log(typeof fetch);              // Web global works
```

## Serve HTTP with Bun (native, instead of a node server)

```ts
// server.ts
const server = Bun.serve({
  port: 3000,
  fetch(req) {
    const url = new URL(req.url);
    if (url.pathname === '/health') return Response.json({ ok: true });
    return new Response('Hello from Bun');
  },
});
console.log('listening on', server.port);
```

```bash
bun server.ts
curl localhost:3000/health
```

## If something unexpectedly fails

- Check whether you used a Node API known to be partial on Bun (see the SKILL rules list).
- Confirm the failure is real: run the same file with `node` for comparison.
- If it works on Node but not Bun, treat as an upstream Bun bug and report it.
