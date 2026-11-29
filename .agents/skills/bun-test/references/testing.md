# bun-test - examples

## package.json script

```json
{
  "scripts": {
    "test": "bun test"
  }
}
```

```bash
bun test
```

## A basic describe/test suite

```ts
import { describe, expect, test } from 'bun:test';

function add(a: number, b: number) {
  return a + b;
}

describe('add', () => {
  test('adds numbers', () => {
    expect(add(1, 2)).toBe(3);
  });
});
```

Run the file:

```bash
bun test ./src/add.test.ts
```

## Lifecycle hooks

```ts
import { afterEach, beforeEach, describe, expect, test } from 'bun:test';

let db: Array<string>;

beforeEach(() => {
  db = [];
});

afterEach(() => {
  db = [];
});

test('works', () => {
  db.push('x');
  expect(db).toHaveLength(1);
});
```

## Mocking

```ts
import { describe, expect, mock, test } from 'bun:test';

const getUser = mock((id: number) => ({ id }));

test('calls the mock', () => {
  getUser(7);
  expect(getUser).toHaveBeenCalledWith(7);
});
```

```ts
import { expect, spyOn, test } from 'bun:test';

const obj = { method: () => 'real' };
const spy = spyOn(obj, 'method').mockImplementation(() => 'mocked');

test('spy', () => {
  expect(obj.method()).toBe('mocked');
  expect(spy).toHaveBeenCalledTimes(1);
});
```

## Snapshots

```ts
import { expect, test } from 'bun:test';

test('snapshot', () => {
  expect({ a: 1, b: [2, 3] }).toMatchSnapshot();
});
```

```bash
bun test -u   # update snapshots
```

## Coverage & CI (JUnit for GitLab)

```bash
bun test --coverage
bun test --coverage --coverage-reporter text,lcov
bun test --reporter junit --reporter-outfile junit.xml   # GitLab-ready
```

```yaml
# .gitlab-ci.yml
image: oven/bun
script:
  - bun install --frozen-lockfile
  - bun test --reporter junit --reporter-outfile junit.xml
artifacts:
  reports:
    junit: junit.xml
```
