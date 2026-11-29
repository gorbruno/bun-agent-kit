# bun-watch-mode - examples

## Dev server with auto-restart

```bash
# run a TS entrypoint and restart on any import change
bun --watch ./src/main.ts
```

## Watch a package.json script

```json
{
  "scripts": {
    "dev": "bun --watch ./src/main.ts"
  }
}
```

```bash
bun dev
```

## Test watch mode

```bash
bun test --watch
# re-runs tests when files change
```

## Watch with an env file

```bash
bun --env-file=.env --watch ./src/main.ts
```

## What actually reloads

Bun watches the resolved module graph, so edit a file that is imported and the process restarts. Files not part of the graph (e.g. plain runtime-paths) are not watched - restart manually or restructure imports if needed.
