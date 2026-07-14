# Enhanced Clarify Preset

Replaces stock `/speckit.clarify` with a higher-signal clarification loop while **keeping Spec Kit conventions intact** (extension hooks, checklist re-validation, clarifications session format).

## What changes

| Area | Stock | Enhanced |
|------|-------|----------|
| Question budget | 5 | 10 (stop early when critical ambiguities clear) |
| Taxonomy | Generic | Generic + **DDD Architecture** (high priority) |
| Prompt quality | None | **Coach score** (Origin / Destination / Boundary) before Q1 |
| Recommendations | Yes | Yes (recommended option + "yes" accept) |
| Hooks | before/after_clarify | Preserved |
| Checklist re-validate | Yes | Preserved |
| Spec write-back | Clarifications + section updates | + `## Bounded Context Architecture Decision` when DDD answers land |

## Install

```bash
specify preset add --dev /Users/sebastian.sigl/Private/Workspace/speckit-ai-engineering/presets/enhanced-clarify
```

## Uninstall

```bash
specify preset remove enhanced-clarify
```
