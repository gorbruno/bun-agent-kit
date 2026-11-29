---
name: bun-apis
description: Use Bun's native APIs - Bun.file/Bun.write for file I/O, Bun.serve for HTTP, Bun.CryptoHasher for hashing, Bun.shell, Bun.spawn. Replaces many node:* utilities with faster built-ins. Use whenever file I/O, HTTP, hashing, or child processes are needed in a Bun project.
license: MIT
metadata:
  author: bun-agent-kit
  version: '1.0'
  framework: bun
  frameworkVersion: '>=1.0'
---

# bun-apis (native Bun APIs)

Bun provides fast native APIs on the global `Bun` object and via built-in modules. They are the canonical, Bun-optimized way to do common things.

## The big ones

| Need | Use | Instead of |
| --- | --- | --- |
| Read a file | `Bun.file(path).text()` / `.json()` | `fs.readFileSync` |
| Write a file | `await Bun.write(path, data)` | `fs.writeFileSync` |
| HTTP server | `Bun.serve({ fetch })` | `node:http`/express |
| Hash / crypto | `Bun.CryptoHasher` / `Bun.hash` | node crypto incantations |
| Shell commands | `$`cmd`` (from `bun`) | child_process |
| Child process | `Bun.spawn` | child_process.spawn |
| Streaming helpers | `Bun.readableStreamToText/JSON/Array` | manual stream plumbing |

## Rules

- Prefer `Bun.file`/`Bun.write` for straightforward file I/O; they handle encoding and buffer pooling.
- Use `Bun.CryptoHasher` (`'sha256'`, `'md5'`, `'sha1'`) for hashing - simpler than juggling node:crypto buffers.
- `Bun.serve` is great for small services; for a NestJS app you still run the framework - Bun.serve is for standalone/edge-ish handlers.
- `Bun.file` is lazy: actual reads happen on `.text()`, `.json()`, `.bytes()`, or `.stream()`.

See also: [references/apis.md](references/apis.md) for examples.
