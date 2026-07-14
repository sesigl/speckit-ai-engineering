# speckit-ai-engineering

Spec Kit **preset + extension** pack for AI-native engineering workflows.

Extends Spec Kit **without editing core conventions** — install via `specify preset add` / `specify extension add`, remove cleanly, survive Spec Kit upgrades.

## Contents

| Component | Type | What it adds |
|-----------|------|--------------|
| `enhanced-clarify` | **Preset** | Replaces `/speckit.clarify` with DDD taxonomy, coach scoring, recommendations, 10-question budget (hooks + checklist re-validate preserved) |
| `workflow` | **Extension** | New commands: `go`, `ship`, `qa`, `review`, `verify-backend`, `simplify` |
| `speckit-clarify-coach` | Skill (optional) | Origin/Destination/Boundary scoring rubric used by enhanced clarify |

## Install (project already has `specify init`)

From the target project root (e.g. `code-review-learner`):

```bash
# 1. Better clarify (preset replaces stock clarify only)
specify preset add --dev /Users/sebastian.sigl/Private/Workspace/speckit-ai-engineering/presets/enhanced-clarify

# 2. Extra workflow commands
specify extension add --dev /Users/sebastian.sigl/Private/Workspace/speckit-ai-engineering/extensions/workflow
```

After install, agent command dirs (e.g. `.opencode/commands/`, `.claude/commands/`) receive the new/overridden files.

### Optional: coach skill for opencode/claude

Symlink or copy the skill into your agent skills path:

```bash
ln -sfn /Users/sebastian.sigl/Private/Workspace/speckit-ai-engineering/skills/speckit-clarify-coach \
  ~/.config/opencode/skills/speckit-clarify-coach
```

## Uninstall

```bash
specify preset remove enhanced-clarify
specify extension remove workflow
```

## Design principles

1. **Never edit** stock Spec Kit command files in a project by hand — they get overwritten on upgrade.
2. **Preset** = change *how* a core command works (`replace` / `append` / …).
3. **Extension** = *add* namespaced capabilities (`speckit.workflow.go`, `speckit.workflow.qa`, …).
4. Project-specific paths (ports, skills, app names) are **resolved from `AGENTS.md` / project scripts** at runtime where possible; commands document defaults for monorepo-style apps.

## Commands (extension)

| Slash command | Purpose |
|---------------|---------|
| `/speckit.workflow.go` | Fast-track: specify → clarify (≤3 Qs) → plan → BDD tasks |
| `/speckit.workflow.ship` | Implement → simplify → verify-backend → QA → learnings |
| `/speckit.workflow.qa` | Browser/E2E verification loop + TDD fix protocol |
| `/speckit.workflow.verify-backend` | Diff-driven backend / architecture / compliance checks |
| `/speckit.workflow.review` | Parallel security domain review |
| `/speckit.workflow.simplify` | Parallel reuse / quality / efficiency review + fixes |

## Development

```bash
# After editing commands, reinstall into a dogfood project
cd /path/to/your-project
specify preset remove enhanced-clarify   # then re-add
specify preset add --dev /Users/sebastian.sigl/Private/Workspace/speckit-ai-engineering/presets/enhanced-clarify
specify extension add --dev /Users/sebastian.sigl/Private/Workspace/speckit-ai-engineering/extensions/workflow --force
```

> **Note:** code-review-learner still has a legacy `.opencode/command` dir. Prefer `specify integration upgrade opencode` when ready so installs land in `.opencode/commands`.


## License

MIT
