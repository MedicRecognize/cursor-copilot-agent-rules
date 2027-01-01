# cursor-copilot-agent-rules — Workspace Agent Instructions

## Step 1 — Mandatory Workspace Baseline Check

Before generating, editing, or reviewing code in this workspace, run the bundled baseline verification script:

```console
node skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json
```

If installed via `npx skills add MedicRecognize/cursor-copilot-agent-rules`, run:

```console
node .agents/skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json
```
