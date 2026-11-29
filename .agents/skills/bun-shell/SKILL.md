---
name: bun-shell
description: Run shell commands from Bun code with Bun.shell - the $ template-tag API - plus Bun.spawn for child processes. Replaces child_process, dotenv-shell helpers, and ad-hoc shell scripting in JS. Use whenever a task runs an external command from code.
license: MIT
metadata:
  author: bun-agent-kit
  version: '1.0'
  framework: bun
  frameworkVersion: '>=1.0'
---

# bun-shell (run commands with Bun)

Bun.shell lets you run system commands from JS/TS using a shell template tag: `$`cmd``. No more `child_process.exec` string-boilerplate or fragile quoting.

## Key facts

- **`import { $ } from "bun";`** then `await $`ls -la``.
- Interpolate values safely: `$`cat ${file}``; values with spaces are quoted for you.
- **Capture** stdout: `(await $`...`).text()`, error exit: `(await $`...`).exitCode`.
- Redirect with Bun APIs (e.g. run and send binary output into a `Bun.file`).
- `Bun.spawn` still exists for fine-grained control (which binary, argv, stdio) without a shell.

## Rules

- Prefer `Bun.shell` (`$`) over `child_process.exec`/`execSync` - it is statically analyzable and shell-safe.
- Add `.quiet()` to suppress output when you only care about success (`$`...`).quiet()`) and `.throws()` to turn a failing command into an exception.
- Don't build command strings by concatenation with untrusted input; use interpolation (values are shell-quoted).
- Use `Bun.spawn` when you need raw argv control or a long-running streaming parent/child setup.

See also: [references/shell.md](references/shell.md) for examples.
