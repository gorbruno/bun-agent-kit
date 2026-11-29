# bun-shell - examples

## Run a command and capture stdout

```ts
import { $ } from 'bun';

const result = await $`git log --oneline -1`;
console.log(result.text().trim()); // e.g. 'abc1234 fix: thing'
console.log(result.exitCode);      // 0
```

## Interpolate values safely (auto-quoting)

```ts
import { $ } from 'bun';

const file = 'my dir/file name.txt';
const ok = await $`test -f ${file}`;
console.log(ok.exitCode === 0); // handles the spaces for you
```

## Quiet run / fail fast

```ts
import { $ } from 'bun';

// no stdout noise:
await $`cp a.txt b.txt`.quiet();

// throw when the command fails:
try {
  await $`false`.throws();
} catch (e) {
  console.log('command failed as expected');
}
```

## Stream binary output to a file

```ts
import { $ } from 'bun';

await $`cat big.bin > ${Bun.file('out.bin')}`;
```

## Spawn without a shell (fine-grained)

```ts
const proc = Bun.spawn({ cmd: ['ls', '-la'], stdout: 'pipe' });
const out = await new Response(proc.stdout).text();
console.log(out);
```
