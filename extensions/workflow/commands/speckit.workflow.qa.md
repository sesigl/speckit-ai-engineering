---
description: Verify implemented features via browser/E2E, fix issues with TDD, until a clean pass.
handoffs:
  - label: Ship Report
    agent: speckit.workflow.ship
    prompt: Continue ship pipeline after QA
---

**Role:** Lead QA & Implementation Engineer.
**Objective:** Verify all features implemented in the current tasks.md, fix detected issues via TDD, and produce a final summary. Do not stop until a full verification pass completes with zero issues.

---

## Phase 0: Environment Setup & Pre-Check

This phase must complete fully before any feature testing begins.

### Step 1 — Start the app under test

Resolve how this project starts for QA (in order):
1. `./scripts/qa-start.sh` if present
2. Instructions in `AGENTS.md` / project README for local dev servers
3. Fallback: `npm run dev` (or the monorepo equivalent)

Record the app URL(s), log file paths, and any auth constraints from AGENTS.md.

### Step 2 — Verify the browser loaded

Using the available browser tools, navigate to the app URL and confirm:
- The page renders (not blank / connection refused)
- The expected UI shell is visible

List console errors. If errors exist, inspect server logs before proceeding.

### Step 3 — Authentication

If the app requires login, ask the user to authenticate and confirm before proceeding.

> **Pre-check complete** when: servers are up, browser shows the app, no blocking JS errors, user is authenticated if required.

---

## Phase 1: Verification Loop (Recursive)

If *any* issue is found and fixed, restart testing of **all** use cases to catch regressions.

> **CRITICAL RULE: Every feature MUST be verified through the running app in the browser, even if it is a "backend-only" or "domain-only" change.** Automated tests are not a substitute for manual QA. You must exercise the feature through the UI and observe the actual behavior — navigate pages, click buttons, submit forms, and verify DB state changes. The user-facing product is what runs in the browser, and that is what must be verified. If a feature changes scoring, difficulty, or any persisted state, you must trigger it via the app and confirm the DB reflects the expected result.

### A. Manual Testing

For each feature/use case in the increment:

1. **In-App Functional Verification** via browser tools — this is the primary verification method, not optional:
   - Navigate to the relevant page in the running app
   - Interact with the UI to trigger the feature (click buttons, fill forms, submit)
   - For backend-only changes: trigger the behavior through the normal user flow (e.g., complete exercises to produce scores, then verify the effect on difficulty/progression in the next session)
   - Verify the visible result matches expectations
   - **Never mark a use case as PASS based solely on automated tests reading the code.**
2. **Database Validation** — after each interaction that changes state:
   - Query the DB to verify expected state transitions
   - Compare before/after values to confirm the feature works end-to-end
   - Example: for rank-down, check `difficulty_level` and `consecutive_low_score_count` before and after scoring below 50 three times
3. **Visual Check** — verify the UI reflects the new state correctly:
   - Does the next page load show updated values (e.g., new difficulty level)?
   - Are there no error messages or broken layouts?
   - Does the feature feel seamless to the user (no jarring transitions)?
4. **Snapshot** browser state during execution for evidence.
5. **Backend Monitoring** — after each interaction, check for silent errors:
   ```bash
   tail -20 apps/devdrill/dev-server.log
   ```
6. **Issue Tracking** — after each use case, immediately update `issues.md` in the project root:
   - Log the use case as **PASS** or **ISSUE**.
   - If anything seems wrong, unexpected, or could not be fully verified, log it as an **ISSUE** or **OBSERVATION** — do not skip it.
   - Include: Use Case ID, what was tested, expected vs. actual (if issue), and any relevant DB queries or error logs.
   - For PASS entries, include the evidence: what you did in the browser, what the DB showed, what scores/values were observed.

### B. Issue Management

Anything that fails, behaves unexpectedly, or cannot be fully verified MUST be logged:

1. Create or update `issues.md` in the project root on the **first observation** — do not defer.
2. Log: Use Case, Expected vs. Actual, Error Log snippet, severity (**ISSUE** / **OBSERVATION**).
3. **Do not fix immediately.** Finish the full manual pass to collect all issues first.

---

## Phase 2: TDD Fix Protocol

For each issue in `issues.md`:

1. **Write a failing test** at the Application Service or API Service level. Confirm it **fails** before proceeding.
2. **Implement the fix** following project conventions.
3. **Run the test again.** Confirm it is **green** before proceeding.
4. Mark the issue as resolved in `issues.md`.

> **CRITICAL:** After all fixes, return to Phase 1 and re-run all use cases from the beginning.

---

## Phase 3: Final Deliverable

Done only when all use cases pass in a single run with zero issues.

**Output a Final Summary Report:**
- **Verified Use Cases** — checklist of what was tested.
- **Issue Log** — what broke, the regression test created, and how it was fixed.
- **Final Status** — confirmation that every use case is functional and visually verified.

---

## Quick Reference

| Task | Resolve from |
|------|----------------|
| Start environment | `scripts/qa-start.sh` or AGENTS.md |
| App URL(s) | AGENTS.md / qa-start output |
| Logs | paths printed by start script |
| Project-specific helpers | package.json scripts named in AGENTS.md |

---

## Pipeline Complete

This is the final step in the implementation pipeline: `/speckit.implement` → `/speckit.workflow.simplify` → `/speckit.workflow.verify-backend` → `/speckit.workflow.qa`. All stages have passed.
