---
description: Run a full security review using parallel domain-specialist subagents.
---

## User Input

```text
$ARGUMENTS
```

If the user specified a scope (file path, module, or bounded context), limit the review to that scope.
Otherwise, review the full application.

---

## Step 1 — Load Skill & Gather Context (you, sequential)

Load the `security-review` skill if available; otherwise use a standard OWASP-oriented domain split (auth, data store, input validation, secrets, supply chain, injection/XSS).

Then run:

```bash
git branch --show-current
git ls-files | rg -e '\.(ts|tsx|js|jsx|py|go|java|kt|rs|astro)$' | head -500
```

Use the file list to understand the application structure. Group files into security domains. Apply scope filtering if the user requested one.

Do NOT launch any subagents yet.

---

## Step 2 — Parallel Domain Discovery (all 6 agents in one message)

Launch **one subagent per security domain** from the skill, all in a **single message**.
Use `subagent_type: explore` for each.

For each agent, construct a prompt that contains:
- The files relevant to that domain (derived from your Step 1 analysis)
- The security checks for that domain (from the skill)
- The false-positive hard exclusions and precedents (from the skill, verbatim)
- The output format: a JSON array of findings, each with `file`, `line`, `severity`,
  `category`, `description`, `exploit_scenario`, `recommendation`, `confidence`
- The instruction to return `[]` if nothing qualifies, and to only include findings
  with `confidence >= 0.8` and severity HIGH or MEDIUM

---

## Step 3 — Collect & Deduplicate (you, sequential)

Wait for all 6 agents. Merge their JSON arrays into one flat list.
Deduplicate: if two agents flagged the same file+line for the same category, keep the
higher-confidence entry.

---

## Step 4 — False-Positive Triage (one agent per finding, all in one message)

For each surviving finding, launch one triage subagent. All in a **single message**.
Use `subagent_type: explore` for each.

Each triage agent receives: the single finding (file, line, severity, category, description,
exploit scenario) and the full hard exclusions + precedents from the skill.
Its job: read the actual source file and confirm whether the finding is real.

Output per agent:
```json
{ "keep_finding": true|false, "confidence_score": 1-10, "justification": "...", "exclusion_reason": "..." }
```

---

## Step 5 — Final Report (you, sequential)

Discard findings where `keep_finding` is false or `confidence_score < 8`.
Compile the surviving findings using the report format from the skill.
If nothing survives, say so clearly.

---

## Execution Order

```
Step 1 (sequential) → Step 2 (parallel) → Step 3 (sequential) → Step 4 (parallel) → Step 5 (sequential)
```

Steps 2 and 4 **must** be launched as a single message each — never serially.
