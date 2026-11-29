# bun-bunfig - examples

## Minimal project config: install + registry

```toml
# bunfig.toml (project root)
[install]
registry = "https://registry.npmjs.org"   # default public registry
# exact = true                            # save exact versions (no ^)
# trustedDependencies = ["esbuild"]       # allow lifecycle scripts
# saveTextLockfile = true                 # human-readable bun.lock.text
```

## Private registry (and scoped)

Bun also reads registry config from `.npmrc`, so you can keep the same settings for both tools:

```toml
[install]
registry = "https://npm.example.com"
```

For scoped packages, keep the registry mapping in `.npmrc` (Bun is compatible with it):

```ini
# .npmrc
@mycorp:registry=https://npm.example.com
```

## Auto-preload setup before every run

```toml
# loaded before every entrypoint (and each bun test file)
preload = ["./src/polyfills.ts"]
```

```ts
// src/polyfills.ts
export {}; // side-effect only
```

## Test defaults

```toml
[test]
# coverage = true
# coverageIgnore = ["dist/**"]
# preload = ["./src/setup.ts"]
```

```bash
bun test   # picks up bunfig test defaults automatically
```

## Static file serving

For simple static hosting, hand a `static` routes map to `Bun.serve` via a script. Example with the runtime:

```ts
Bun.serve({
  static: { '/': './public/index.html' },
  fetch(_req) {
    return new Response('fallback');
  },
});
```

## Verify config is read

```bash
# run with a custom registry set and watch which host it hits:
bun install --verbose 2>&1 | grep -i registry
```
