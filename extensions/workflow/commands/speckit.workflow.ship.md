---
description: Full autonomous ship pipeline — implement → simplify → verify.backend → QA → self-learning. Fable 5 codes; Opus/Sonnet advisor subagents guide every phase. Captures lessons into persistent skill files. Requires spec, clarify, plan, and tasks to be complete.
---

ultracode: Run the full speckit ship pipeline for the current feature.

## Setup

Run `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks` from repo root. Parse `FEATURE_DIR`. Read `spec.md`, `plan.md`, `tasks.md` from FEATURE_DIR.

Also read `qa/pipeline-learnings.md` if it exists — this contains lessons from previous pipeline runs. Pass it to every advisor and implementer agent so the pipeline learns from its own history.

## Learning accumulator

Throughout the pipeline, accumulate a `learnings` list. Every phase appends to it using this format:

```
[PHASE] [TYPE: risk-materialized | fix-pattern | recurring-issue | good-pattern] — <what happened and why it matters for future runs>
```

Examples:
- `[Implement] [risk-materialized] — DDD advisor flagged missing domain event; it was needed in 2 places. Add domain events to preflight checklist.`
- `[Verify Backend] [fix-pattern] — async Zod validation inside SolidJS createEffect causes silent failures; always validate before reactive scope.`
- `[QA] [recurring-issue] — loading state missing on all new async buttons; frontend advisor should flag this by default.`
- `[Implement] [good-pattern] — wrapping repository in @Transactional at use-case level prevented 3 partial-write bugs.`

## Pipeline

Orchestrate a multi-phase workflow with the following structure. Use a strong coding model for implementation/fixes. Use a stronger reasoning model for architecture/risk analysis and synthesis. Use a faster model for reads, parsing, and test runs when available. (Model names are project-local; pick what the agent supports.)

### Phase 1 — Preflight Advisors

Spawn 4 parallel advisor agents (all read spec, plan, tasks, and `pipeline-learnings.md` before implementation starts):

- **DDD advisor**: aggregate boundary violations, missing domain events, use case/repository misplacement, invariant gaps — reference specific task IDs and file paths from plan.md
- **TypeScript + security advisor**: type safety gaps at domain boundaries, missing input validation, auth/authorization gaps — reference specific task IDs
- **TDD advisor**: use case tests missing acceptance criteria, integration scenarios not covered, fragile test patterns — reference specific task IDs
- **Frontend advisor**: SolidJS reactivity anti-patterns, missing loading/error states, mobile-first gaps, Tailwind design system misuse — reference specific tasks

Each advisor must also flag if any risk matches a known pattern from `pipeline-learnings.md` — if it does, mark it **KNOWN RISK** with higher priority.

Then: one **Synthesis agent** consolidates all advisor output into a **preflight briefing** (CRITICAL RISKS, MUST-DO patterns, HARD AVOID list) that all subsequent implementer agents receive. Append any "KNOWN RISK" items to the learnings accumulator as `[risk-materialized]`.

### Phase 2 — Implement

Process the task phases from tasks.md **sequentially** (each phase builds on the previous):

For each phase:
1. **Phase advisor**: reviews tasks for this phase + already-implemented context + preflight briefing + **live distilled learnings so far** → returns specific guidance (files/patterns to use, tests that must pass, biggest trap to avoid)
2. **Implementer**: receives spec, plan, tasks, preflight briefing, phase-advisor guidance, `pipeline-learnings.md`, and **live distilled learnings**. Loads language and engineering skills listed in `AGENTS.md`. Implements all tasks TDD-first, marks tasks `[X]` in tasks.md, runs `npm test -- --run` and fixes failures before returning. **Returns: what it implemented + any patterns it used or avoided that future runs should know.**
3. **Sonnet micro-synthesis** (runs immediately after each phase, before the next begins): receives the implementer's raw output (what was tried, what failed, what fix worked) and asks "what non-obvious rule does this imply for future phases?" Distills 1–3 short actionable rules and appends them to the **live distilled learnings** passed to the next phase. Haiku is not used here — root causes are often subtle (e.g. async validation inside a reactive scope, a DI token collision, a missing domain event) and require real reasoning to identify.

Append every non-obvious pattern, fix, or decision the implementer reports to the learnings accumulator.

After all phases, spawn a **parallel post-implementation review panel**:
- **Architecture reviewer**: reads source files, returns `FILE:LINE — issue` for any DDD violations or `PASS`
- **Language/security reviewer**: same format for type safety / auth issues
- **Test reviewer**: same format for test coverage gaps

If any reviewer returns issues (not PASS): one **Fix agent** addresses all flagged issues, runs tests to confirm. Append the root cause of each issue to learnings as `[recurring-issue]`.

### Phase 3 — Simplify

Spawn 3 parallel reviewers (reuse opportunities, over-engineering, naming quality — each returns `FILE:LINE — suggestion` or `PASS`). If findings exist: one **Implementer agent** applies them and confirms tests stay green. Append any non-obvious simplification pattern to learnings as `[good-pattern]`.

### Phase 4 — Verify Backend

Run `npm test -- --run` and `npm run lint`. On failure: **Analyzer** root causes → **Fixer** → re-run. Repeat up to 3 times. Append each failure's root cause to learnings as `[fix-pattern]`. Log final pass/fail status.

### Phase 5 — QA

One implementer agent runs `/speckit.workflow.qa` (or executes the same protocol):
- Uses available browser tools; navigates to the project's local app URL from AGENTS.md / scripts
- Tests all feature use cases end-to-end via the UI
- For each issue: TDD fix cycle, then re-verify
- Commits fixes: `git commit -m "fix: QA-identified issues — <feature-name>"`
- **Returns: every issue found with its root cause and fix pattern**

Append each QA issue's root cause to learnings as `[recurring-issue]` or `[fix-pattern]`.

### Phase 6 — Learning Synthesis

One **Learning agent** receives the full learnings accumulator and the existing `qa/pipeline-learnings.md`. It:

1. Deduplicates and groups the new learnings by theme (DDD patterns, TypeScript/async pitfalls, UI patterns, test patterns, etc.)
2. Distills each group into a 1–2 sentence actionable rule — specific enough for a future advisor or implementer to act on
3. Appends the new rules to `qa/pipeline-learnings.md` under a `## YYYY-MM-DD — <feature-name>` heading
4. For rules that are **broadly applicable** (not feature-specific): also append to the relevant project skill under `## Learned Patterns` (map themes to skills named in AGENTS.md).

Commits the updated learnings file and any updated skill files: `git commit -m "docs: pipeline learnings — <feature-name>"`

### Final Report

One **Report agent** writes a concise markdown ship report: overall PASS/FAIL, what was implemented, issues found and fixed, new patterns learned, next steps.
