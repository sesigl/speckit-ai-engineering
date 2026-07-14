# AI Engineering Workflow Extension

Adds six Spec Kit commands for delivery after specify/plan/tasks:

| Command | Role |
|---------|------|
| `/speckit.go` | Fast-track specify → clarify → plan → tasks |
| `/speckit.ship` | Full implement → simplify → verify → QA pipeline |
| `/speckit.qa` | Browser/E2E verification + TDD fix loop |
| `/speckit.verify-backend` | Diff-based architecture & test verification |
| `/speckit.review` | Parallel security domain review |
| `/speckit.simplify` | Reuse / quality / efficiency cleanup |

## Install

```bash
specify extension add --dev /Users/sebastian.sigl/Private/Workspace/speckit-ai-engineering/extensions/workflow
```

## Project adaptation

Commands read **project context at runtime**:

1. `AGENTS.md` / `CLAUDE.md` — conventions, skills to load
2. `.specify/memory/constitution.md` — principles
3. Scripts under `scripts/` if present (e.g. `qa-start.sh`)
4. Fallback: `npm test` / `npm run verify` / `npm run lint`

They are **not** hard-wired to a single app name. Where examples use monorepo paths, treat them as templates and resolve against the current repo.

## Recommended pipeline

```
/speckit.specify  →  /speckit.clarify  →  /speckit.plan  →  /speckit.tasks
       └────────────── /speckit.go (fast-track) ──────────────┘
/speckit.implement  →  /speckit.simplify  →  /speckit.verify-backend  →  /speckit.qa
       └──────────────────────── /speckit.ship ────────────────────────┘
```

Pair with the **enhanced-clarify** preset from this repo for better clarification quality.
