---
name: bun-test
description: Write and run unit tests with bun test - Bun's built-in Jest-compatible runner. Replace vitest/jest with bun test, write tests, use mocks/snapshots/coverage. Use whenever a task asks to run or write tests in a Bun/JS/TS project.
license: MIT
metadata:
  author: bun-agent-kit
  version: '1.0'
  framework: bun
  frameworkVersion: '>=1.0'
---

# bun-test (bun test instead of vitest / jest)

Bun ships a fast, built-in, Jest-compatible test runner. Prefer it over wiring up vitest/jest.

## Run

```bash
bun test            # runs *.{test,spec}.{js,jsx,ts,tsx} recursively
bun test --watch
bun test --coverage
bun test ./src/x.test.ts
```

## Write

```ts
import { describe, test, expect, beforeEach, mock, spyOn } from 'bun:test';
```

- Globals (`describe`, `test`, `expect`) are available; importing from `bun:test` is also fine.
- Lifecycle: `beforeAll/afterAll/beforeEach/afterEach`.
- Mocking: `mock()`, `spyOn()`, `expect(...).toHaveBeenCalled()` etc.
- Snapshots: `expect(value).toMatchSnapshot()`, update with `bun test -u`.
- DOM: tests with `happy-dom` can provide `window`/`document`.

## Rules

- For scripts, set `"test": "bun test"` in package.json instead of `"vitest run"`.
- Prefer importing from `bun:test` for clarity, but globals work if the codebase uses them.
- `bun test` searches for `*.test.*` / `*_test.*` / `*.spec.*` / `*_spec.*`.
- Coverage: `bun test --coverage` (text/lcov; CI-friendly). Use `--reporter junit --reporter-outfile` for JUnit XML in GitLab.
- Timeout default 5s; tune with `--timeout` or per-test `{ timeout }`.

See also: [references/testing.md](references/testing.md) for examples.
