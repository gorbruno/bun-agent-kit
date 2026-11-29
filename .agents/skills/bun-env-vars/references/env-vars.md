# bun-env-vars - examples

## Auto-loaded .env (no dotenv)

```bash
# project root
bun ./src/main.ts
# Bun automatically loads .env, .env.local, .env.{NODE_ENV} ...
```

```ts
// src/main.ts
console.log(Bun.env.API_KEY);      // Bun-native access
console.log(process.env.DATABASE_URL); // still works (Node compat)
```

## Explicit env file

```bash
bun --env-file=.env.production ./src/main.ts
# non-fatal if the file is missing:
bun --env-file-if-exists=.env.production ./src/main.ts
```

## Precedence (lowest to highest)

1. `.env`
2. `.env.{mode}` (e.g. `.env.production`)
3. shell / process environment variables (highest)

So a var exported in your shell overrides the same var in `.env`.

## Environment-specific files

```bash
NODE_ENV=production bun ./src/main.ts
# loads .env.production
```

## Typed env helper (small utility, no framework)

```ts
// src/config.ts
export function required(name: string): string {
  const v = Bun.env[name] ?? process.env[name];
  if (v == null || v === '') {
    throw new Error(`Missing required env var: ${name}`);
  }
  return v;
}

export const config = {
  port: Number(Bun.env.PORT ?? 3000),
  databaseUrl: required('DATABASE_URL'),
};
```
