# Repository-Scoped Coding Rules for Cursor, Copilot, Windsurf & Claude Code

Repository-Scoped Coding Rules for Cursor, Copilot, Windsurf & Claude Code — production Agent Skills (cursor-rules-hub, cursor, cursor-rules) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `MedicRecognize/cursor-copilot-agent-rules`
- **Skills**: 3 domain-native Agent Skills
- **Stacks**: Cursor IDE Rules (.cursor/rules/*.mdc) & MCP Governance (1), Cursor MDC / Glob-Scoped Agent Rules, Monorepo Boundaries & Verification Contracts (1), Node.js ESM / `.cursor/rules/*.mdc` Rule Authoring & CI Governance Linter (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add MedicRecognize/cursor-copilot-agent-rules
```

List available skills or install specific skills selectively:

```bash
npx skills add MedicRecognize/cursor-copilot-agent-rules --list
npx skills add MedicRecognize/cursor-copilot-agent-rules --skill cursor-rules-hub
npx skills add MedicRecognize/cursor-copilot-agent-rules --skill cursor-rules-hub --skill cursor
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md) | Cursor Rules Hub | AI Coding Workflows & Rules | Cursor MDC / Glob-Scoped Agent Rules, Monorepo Boundaries & Verification Contracts | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx skills add MedicRecognize/cursor-copilot-agent-rules --skill cursor-rules-hub` |
| 2 | [`cursor`](./skills/cursor/SKILL.md) | Cursor | AI Coding IDEs | Cursor IDE Rules (.cursor/rules/*.mdc) & MCP Governance | [`check-cursor.mjs`](./skills/cursor/scripts/check-cursor.mjs) | `npx skills add MedicRecognize/cursor-copilot-agent-rules --skill cursor` |
| 3 | [`cursor-rules`](./skills/cursor-rules/SKILL.md) | Cursor Rules | AI Coding IDEs | Node.js ESM / `.cursor/rules/*.mdc` Rule Authoring & CI Governance Linter | [`check-cursor-rules.mjs`](./skills/cursor-rules/scripts/check-cursor-rules.mjs) | `npx skills add MedicRecognize/cursor-copilot-agent-rules --skill cursor-rules` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md) | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enforceable architectural invariants, and deterministic post-edit verification gates. | [Architecture](./skills/cursor-rules-hub/references/architecture-rules.md) · [Checklist](./skills/cursor-rules-hub/references/verification-checklist.md) |
| [`cursor`](./skills/cursor/SKILL.md) | Production Cursor IDE agent architecture covering glob-scoped .cursor/rules/*.mdc files, .cursorignore context budgeting, read-only MCP tool policies, and deterministic verification loops. | [Architecture](./skills/cursor/references/architecture-rules.md) · [Checklist](./skills/cursor/references/verification-checklist.md) |
| [`cursor-rules`](./skills/cursor-rules/SKILL.md) | Production Cursor Rules engineering covering `.cursor/rules/*.mdc` frontmatter schemas, glob specificity, global rule budgets, conflict detection, and automated CI rule-suite linting. | [Architecture](./skills/cursor-rules/references/architecture-rules.md) · [Checklist](./skills/cursor-rules/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
cursor-copilot-agent-rules/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── cursor-rules-hub/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-cursor-rules-hub.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs
node skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json --cwd .
node skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Medic Recognize. See [LICENSE](./LICENSE).
