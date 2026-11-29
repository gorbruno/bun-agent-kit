# bun-agent-kit

Installable agent skills for working with **Bun** — Bun's runtime, package manager, test runner, and native APIs. These skills encode when and how to use `bun` / `bunx` so you stop reaching for `node` / `npm`.

## Skills

| Skill | What it replaces | Package / feature |
| --- | --- | --- |
| [`bun-package-manager`](.agents/skills/bun-package-manager/SKILL.md) | `npm`, `npx`, `yarn`, `pnpm` | `bun install`, `bunx`, `bun add/rm/update` |
| [`bun-nodejs-compat`](.agents/skills/bun-nodejs-compat/SKILL.md) | `node` | run existing Node.js projects with Bun |
| [`bun-bunfig`](.agents/skills/bun-bunfig/SKILL.md) | `.npmrc` | `bunfig.toml` |
| [`bun-env-vars`](.agents/skills/bun-env-vars/SKILL.md) | `dotenv` | `Bun.env`, `.env` auto-load |
| [`bun-watch-mode`](.agents/skills/bun-watch-mode/SKILL.md) | `nodemon` | `bun --watch` |
| [`bun-shell`](.agents/skills/bun-shell/SKILL.md) | shell scripts, `child_process` | `Bun.shell` (`$`) |
| [`bun-test`](.agents/skills/bun-test/SKILL.md) | `vitest`, `jest` | `bun test` |
| [`bun-apis`](.agents/skills/bun-apis/SKILL.md) | many `node:*` utilities | `Bun.file`, `Bun.write`, `Bun.serve`, `Bun.CryptoHasher` |

## Installation

With the skills CLI (via Bun):

```bash
bunx skills add gorbruno/bun-agent-kit@bun-test -y
# one per skill, or install everything:
bunx skills add gorbruno/bun-agent-kit --all -y
```

## Layout

Each skill installs into `.agents/skills/<name>/`:

```
.agents/skills/
└── bun-test/
    ├── SKILL.md              # when to use, rules, decisions
    └── references/
        └── testing.md        # runnable code examples
```

## License

MIT
