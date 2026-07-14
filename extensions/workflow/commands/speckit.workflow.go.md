---
description: "All-in-one: specify, clarify, plan, and generate tasks from 1-2 bullet points of goals/reasons. Think deeply, ask questions, produce actionable BDD tasks."
handoffs:
  - label: Implement Project
    agent: speckit.implement
    prompt: Start the implementation in phases
    send: true
  - label: Analyze For Consistency
    agent: speckit.analyze
    prompt: Run a project analysis for consistency
    send: true
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

The text the user typed after `/speckit.workflow.go` is their feature description: 1-2 bullet points of tasks, goals, and reasons. This is all the input you will get. Do not ask the user to repeat it.

---

## Phase 1: Deep Context Collection (Think like /speckit.specify)

### 1.1 Understand the request

Parse the bullet points. Extract:
- **What** the user wants to build or change
- **Why** they want it (business goal, user need, technical reason)
- **Scope signals** (explicit boundaries, implied constraints)

### 1.2 Collect codebase context

Before writing anything, understand the existing system:

1. Read `AGENTS.md` (or `CLAUDE.md`) at repo root for project conventions, active technologies, skills list, and recent changes.
2. Load every skill that `AGENTS.md` says is required for planning/design (e.g. domain model, engineering best practices, language-specific skills).
3. Search the codebase for files related to the described feature:
   - Grep for key domain terms from the user's bullet points
   - Inspect module / package layout described in AGENTS.md
   - Read existing domain entities, use cases, repository interfaces, and shared contracts the feature would touch
4. Load additional skills only when the feature area matches their trigger (UI, DB, use cases, domain-specific modules).

### 1.3 Generate branch and spec scaffold

1. Generate a concise 2-4 word branch short name (action-noun format).
2. Check for existing branches across remote, local, and specs directories to determine the next feature number.
3. Run `.specify/scripts/bash/create-new-feature.sh --json "$ARGUMENTS" --json --number N --short-name "your-short-name" "Feature description"` to create branch and spec file.
4. Load `.specify/templates/spec-template.md` for required sections.

### 1.4 Write the specification

Write a business-focused spec to SPEC_FILE:
- Focus on WHAT and WHY, not HOW
- Extract actors, actions, data, constraints from the bullet points
- Make informed guesses for unclear aspects (document assumptions)
- Define measurable, technology-agnostic success criteria
- Identify key entities and map them to existing domain structures (aggregates/modules per AGENTS.md)
- Maximum 3 `[NEEDS CLARIFICATION]` markers (only for decisions that significantly impact scope)

---

## Phase 2: Targeted Clarification (Think like /speckit.clarify)

### 2.1 Ambiguity scan

Perform a structured scan of your just-written spec using this taxonomy (prioritized):

1. **Architecture / DDD** (HIGH priority when project uses DDD): aggregate roots, BC ownership, cross-BC contracts, trigger mechanisms, missing ports
2. **Functional Scope & Behavior**: core goals, out-of-scope, user roles
3. **Domain & Data Model**: entities, relationships, state transitions
4. **Edge Cases & Failure Handling**: negative scenarios, conflict resolution
5. **Non-Functional Quality Attributes**: performance, observability, security (only if feature-critical)

### 2.2 Ask up to 3 targeted questions

Present questions ONE at a time. Rules:
- Maximum 3 questions total (this is a fast-track command, not an exhaustive review)
- Each question: multiple-choice (2-5 options) with a **recommended option** and reasoning
- Format per question:

  **Recommended:** Option [X] - <1-2 sentence reasoning>

  | Option | Description |
  |--------|-------------|
  | A | ... |
  | B | ... |
  | C | ... |

  Reply with the option letter, "yes"/"recommended" to accept, or your own short answer.

- Skip questions where a reasonable default exists
- Architecture / DDD questions outrank UX/styling questions
- Stop early if no critical ambiguities remain

### 2.3 Integrate answers

After each answer:
- Update the spec file immediately (atomic overwrite)
- Add to `## Clarifications > ### Session YYYY-MM-DD` section
- Apply clarification to the appropriate spec section
- Replace any `[NEEDS CLARIFICATION]` markers resolved by the answer

---

## Phase 3: Technical Planning (Think like /speckit.plan)

### 3.1 Setup

Run `.specify/scripts/bash/setup-plan.sh --json` to get IMPL_PLAN, SPECS_DIR, BRANCH paths.
Load `.specify/memory/constitution.md` and the plan template.

### 3.2 Research (Phase 0)

- Extract unknowns from the spec and codebase analysis
- For each unknown, research best practices in the codebase context
- Consolidate findings into `research.md`: Decision / Rationale / Alternatives

### 3.3 Design (Phase 1)

1. **Data model**: Extract entities from spec; cross-reference project domain model / modules to confirm ownership. Write `data-model.md`.
2. **API contracts**: Generate endpoint definitions from functional requirements into `/contracts/`.
3. **Agent context update**: If present, run the project's agent-context update script (e.g. `.specify/scripts/bash/update-agent-context.sh <integration>` or `/speckit.agent-context.update`).

### 3.4 Constitution check

Evaluate the plan against `.specify/memory/constitution.md`. Flag any violations as CRITICAL.

---

## Phase 4: Task Generation (Think like /speckit.tasks)

### 4.1 Setup

Run `.specify/scripts/bash/check-prerequisites.sh --json` to get FEATURE_DIR and AVAILABLE_DOCS.
Load `.specify/templates/tasks-template.md`.

### 4.2 Generate BDD-driven tasks

**CRITICAL CONVENTION**: Every user story follows test-first structure:

1. **Write the use case test FIRST** (BDD: given/when/then from acceptance scenarios)
2. **Follow with implementation tasks that make the test green** (domain interfaces, infrastructure, DI, use case class)
3. **One group per use case**: test task, then implementation tasks

Test level priority:
- **Preferred**: Use case level (application layer) - tests the behavior from the outside
- **If not possible**: Integration test (infrastructure layer) for repository/adapter behavior
- **Last resort**: Unit test for isolated domain logic with complex invariants

### 4.3 Task structure

Use strict checklist format:
```
- [ ] [TaskID] [P?] [Story?] Description with file path
```

Phase structure:
- **Phase 1**: Setup (migrations, project scaffolding only — no logic, no tests)
- **Phase 2+**: One phase per user story in priority order. Per use case within each story:
  1. Test task (FIRST)
  2. Implementation tasks to make the test green
- **Final Phase**: Polish & cross-cutting concerns

No separate "Foundational" phase — domain interfaces, repositories, DI wiring are implementation details driven by tests, not setup.

### 4.4 Write tasks.md

Write the full tasks.md to FEATURE_DIR using the template structure. Include:
- Dependency graph showing story completion order
- Parallel execution opportunities marked with [P]
- MVP scope suggestion (typically User Story 1)

### 4.5 Create TodoList

After writing tasks.md, create a TodoWrite todo list with the first 5-8 tasks from Phase 1 and the beginning of Phase 2. Mark the first task as `in_progress` so the user can immediately start working.

---

## Phase 5: Report

Output a compact summary:

```
Branch: <branch-name>
Spec: <path-to-spec.md>
Plan: <path-to-plan.md>
Tasks: <path-to-tasks.md>

Clarifications asked: N
Tasks generated: N (N per story)
Parallel opportunities: N
MVP scope: User Story 1 — <description>

Skills loaded: [from AGENTS.md]
```

Suggest next step: `/speckit.implement` to begin execution or `/speckit.analyze` to verify consistency.

---

## Behavior Rules

- If `$ARGUMENTS` is empty: ERROR "Provide 1-2 bullet points of what you want to build and why."
- If spec file creation fails: abort and report the error
- Maximum 3 clarification questions (fast-track, not exhaustive)
- Use absolute paths everywhere
- Load skills before the phase that needs them, not all at once
- Follow all conventions from AGENTS.md (no comments unless explaining WHY, precise naming, DDD folder structure, etc.)
- Never skip the test-first task structure — tests are not optional extras
