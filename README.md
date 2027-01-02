# Cursor Copilot Agent Rules

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-MedicRecognize%2Fcursor-copilot-agent-rules-0A66C2?logo=github)](https://skills.sh/MedicRecognize/cursor-copilot-agent-rules)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/MedicRecognize/cursor-copilot-agent-rules)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/MedicRecognize/cursor-copilot-agent-rules)

Production-ready AI coding agent skills for **Cursor Copilot Agent Rules** (`cursor-rules-hub`, `cursor`, `cursor-rules`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add MedicRecognize/cursor-copilot-agent-rules@cursor-rules-hub -y && node .agents/skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add MedicRecognize/cursor-copilot-agent-rules -y && node .agents/skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json
npx -y skills add MedicRecognize/cursor-copilot-agent-rules --skill cursor-rules-hub --skill cursor -y && node .agents/skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json
```

## Included Skills (3)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md)** | AI Coding Workflows & Rules | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx -y skills add MedicRecognize/cursor-copilot-agent-rules@cursor-rules-hub -y && node .agents/skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json` | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enfo... |
| 2 | **[`cursor`](./skills/cursor/SKILL.md)** | AI Coding IDEs | [`check-cursor.mjs`](./skills/cursor/scripts/check-cursor.mjs) | `npx -y skills add MedicRecognize/cursor-copilot-agent-rules@cursor -y && node .agents/skills/cursor/scripts/check-cursor.mjs --json` | Production Cursor IDE agent architecture covering glob-scoped .cursor/rules/*.mdc files, .cursorignore context budg... |
| 3 | **[`cursor-rules`](./skills/cursor-rules/SKILL.md)** | AI Coding IDEs | [`check-cursor-rules.mjs`](./skills/cursor-rules/scripts/check-cursor-rules.mjs) | `npx -y skills add MedicRecognize/cursor-copilot-agent-rules@cursor-rules -y && node .agents/skills/cursor-rules/scripts/check-cursor-rules.mjs --json` | Production Cursor Rules engineering covering `.cursor/rules/*.mdc` frontmatter schemas, glob specificity, global ru... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json
node skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
