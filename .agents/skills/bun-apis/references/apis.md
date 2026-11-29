# bun-apis - examples

## Read a file

```ts
const file = Bun.file('./data.json');
const json = await file.json();
const text = await file.text();
const bytes = await file.bytes(); // Uint8Array
```

## Write a file

```ts
await Bun.write('./out.txt', 'hello');
await Bun.write('./data.json', JSON.stringify({ a: 1 }, null, 2));
await Bun.write('./pic.png', someUint8Array);
```

## HTTP server via Bun.serve

```ts
const server = Bun.serve({
  port: 3000,
  fetch(req) {
    const url = new URL(req.url);
    if (url.pathname === '/api/ping') return Response.json({ pong: true });
    return new Response('Bun server');
  },
});
console.log(`listening on ${server.port}`);
```

## Hashing

```ts
import { CryptoHasher } from 'bun';

const h = new CryptoHasher('sha256');
h.update('secret');
console.log(h.digest('hex'));

// fast non-cryptographic hash:
// Bun.hash('string');
```

## Shell + spawn

```ts
import { $ } from 'bun';

const out = await $`ls`.text();
console.log(out);

// fine-grained child process:
const proc = Bun.spawn({ cmd: ['echo', 'hi'], stdout: 'pipe' });
console.log(await new Response(proc.stdout).text());
```

## Stream helpers

```ts
const res = await fetch('https://example.com');
const text = await Bun.readableStreamToText(res.body);
const arr = await Bun.readableStreamToArray(res.body);
```
