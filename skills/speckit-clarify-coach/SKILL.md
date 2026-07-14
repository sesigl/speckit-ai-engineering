---
name: speckit-clarify-coach
description: Prompt quality scorer for speckit.clarify sessions. Rates how well-specified the user's request is on a 10-point scale using Origin/Destination/Boundary pillars, then gives targeted coaching before questions begin.
license: MIT
author: sebastian.sigl
version: 1.1.0
tags: speckit, clarify, prompt-quality, coaching, alignment
---

# Speckit Clarify Coach

Score how well the user's input to `/speckit.clarify` aligns with what the model needs to ask sharp, high-value questions. Run this check at the start of every clarify session.

## When to Use

Loaded by the enhanced-clarify preset (`/speckit.clarify`) at session start. Can also be loaded manually. Prefer the scoring block format below.

---

## Scoring Framework

### Three Pillars (each 0-3 points)

| Pillar | 0 | 1 | 2 | 3 |
|--------|---|---|---|---|
| **Origin** - What is the current state / problem? | Missing | Vague | Partial | Clear and specific |
| **Destination** - What is the desired outcome? | Missing | Vague | Partial | Clear and measurable |
| **Boundary** - What is explicitly in/out of scope? | Missing | Vague | Partial | Explicit |

Base: +1 point if all three pillars have at least a score of 1 (no completely blank pillar).

**Max score: 10** (base 1 + up to 9 from pillars).

### Score Tiers

| Score | Title | Meaning |
|-------|-------|---------|
| 10 | Architect | Full clarity - model can generate maximally useful questions |
| 9 | Commander | Near-perfect - minor implicit assumptions |
| 8 | Sharp | Strong - one pillar slightly thin |
| 7 | Focused | Good - model can work with this |
| 6 | On Track | Workable - questions will need to probe more broadly |
| 5 | Navigating | Partial - significant clarification surface |
| 4 | Wandering | Weak - questions will be foundational, not insightful |
| 3 | Foggy | Missing critical context |
| 2 | Guessing | Model is mostly guessing intent |
| 1 | Slot Machine | Essentially no specification |

### Penalty Patterns

| Pattern | Score Cap | When it applies |
|---------|-----------|-----------------|
| `vague_directive` | 4 | Input is a one-liner with no context (e.g. "make it better") |
| `missing_destination` | 5 | No indication of what success looks like |
| `no_scope` | 7 | Nothing excluded or bounded, even implicitly |

---

## Evaluation Steps

1. Read the user's `$ARGUMENTS` and the current spec file (already loaded in clarify flow).
2. Score each pillar 0-3. Apply any penalty pattern caps.
3. Compute total: `min(base + p1 + p2 + p3, penalty_cap)`.
4. Identify the **weakest pillar** (lowest score, ties broken: Origin > Destination > Boundary).

---

## Output Format

Show this block **once**, before the first clarification question:

```
Spec alignment: [score]/10 — [Title]

Origin       [score]/3  [one sentence on what is clear or missing]
Destination  [score]/3  [one sentence on what is clear or missing]
Boundary     [score]/3  [one sentence on what is clear or missing]

Weakest area: [pillar name] — [1-sentence coaching tip on how to improve it]
```

### Tone Rules

- Coach, do not judge.
- Keep each pillar line to one sentence.
- Keep the coaching tip concrete and actionable (e.g. "Add what you want the system to do when X happens" not "Improve clarity").
- Score of 7+ → brief encouragement (one phrase max), then proceed to questions without delay.
- Score of 4 or below → offer the user a chance to add context before continuing: "You can add more context now, or I'll proceed with broader questions."
- Never repeat the scoring block mid-session.

---

## Examples

### High-scoring input (8/10)

Input: "We need to clarify the spec for the domcat category enrichment feature. The model should fetch categories from Redis and fall back to Elasticsearch. Success = all active ads have at least one category within 5 minutes of indexing. Out of scope: UI changes and billing."

```
Spec alignment: 8/10 — Sharp

Origin       3/3  Current indexing flow and Redis/ES fallback pattern are clear.
Destination  3/3  Measurable success criterion stated (all active ads, 5-min SLA).
Boundary     2/3  Out-of-scope items listed but no mention of error/retry behavior scope.

Weakest area: Boundary — clarify whether error handling for Redis timeouts is in scope for this iteration.
```

### Low-scoring input (3/10)

Input: "clarify the auction spec"

```
Spec alignment: 3/10 — Foggy

Origin       1/3  Auction is mentioned but current problems or gaps are not described.
Destination  1/3  No indication of what a fully clarified spec should enable.
Boundary     1/3  No scope information provided.

Weakest area: Origin — describe what specific aspect of the auction is unclear or incomplete. You can add more context now, or I'll proceed with broader questions.
```
