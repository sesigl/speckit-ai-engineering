---
description: Diff-driven verification of backend, architecture, tests, and compliance for the current branch.
---

## User Input

```text
$ARGUMENTS
```

## Preparation

Load skills required by `AGENTS.md` for code review / architecture (domain model, language expert, engineering best practices, etc.).

Before proceeding, get all changes made in the current git branch compared to the main branch by running:

```bash
git diff HEAD
```

## Requirements to verify

The following list is a **catalog of checks**. Apply only those that match the current project and the current diff. Paths and table names below are examples from a DDD monorepo — map them to this repo via AGENTS.md.

The following list of conditions **MUST** be checked. If the condition is true, the rule is added to a list to be verified to finalize the implementation of the current task(s).

### If any real code changes
- Run the project's full verification command (prefer `npm run verify`, else `npm test` + lint/typecheck from AGENTS.md). All checks **MUST** pass before proceeding.
- review all code like uncle bob and kent beck would do in a pair programming session. Ensure clean code principles (let the code speak, not comments). Ensure things are not unnecessarily complex, simplicity is paramount. Ensure code is idiomatic for the used programming language. Ensure no code smells are present.

### If domain (business) logic changes
- ensure you follow DDD principles. Ensure domain logic is in the domain layer, application logic (glue) in the application layer (use cases classes), and infrastructure concerns in the infrastructure layer. 
- There should be no real logic in the application layer (use cases classes). You **MUST** prefer rich domain classes, over domain services. You **MUST** use DDD tactical design patterns.
- to cover business logic application layer (use cases classes) are the best place to test domain behavior. These tests are the most common and enable refactoring and guarantee expected behavior without depending on impl details.
- only a few classes must be covered with unit tests. these are usually tests with a lot of edge cases and logic that has a low probability to be further refactored, like a validation class, for a formatter. You do not need to unit test everything due to the broad coverage of use cases tests.

### If any repository or infrastructure persistence changes
- **Bounded context table ownership**: each Postgres repository **MUST** only access tables owned by its own bounded context. A repository in `src/modules/<ContextA>/infrastructure/` must **NEVER** write SQL that touches tables owned by another bounded context. Run `npm run verify` to confirm no violations (this includes the architecture check in `scripts/checks/architecture.ts` which scans all `Postgres*.ts` files and flags any table accessed by more than one BC).
- **Cross-BC data access must go through shared contracts**: if a bounded context needs data owned by another BC, it **MUST NOT** query that BC's tables directly. Instead, follow this pattern:
  1. The supplier BC exposes a narrow interface in `src/shared/contract/<supplier-bc>/` (e.g., a query service interface with plain data types).
  2. The consumer BC defines its own domain port interface using its own domain language (in the consumer's `domain/ports/` folder).
  3. An ACL (Anti-Corruption Layer) adapter in the consumer's `infrastructure/adapters/` implements the domain port by delegating to the shared contract interface, translating types into the consumer's domain vocabulary (e.g., raw `number` to `DifficultyLevel` value object).
  4. The consumer's `di.ts` imports **only** the supplier's `di.ts` to get the concrete instance. This is the **only** allowed cross-BC import at the infrastructure level, enforced by dependency-cruiser.
  5. If a new cross-BC relationship is introduced, the dependency-cruiser rules in `.dependency-cruiser.cjs` **MUST** be updated: add a `di.ts` exception to the blocking rule, add a companion `di-only` rule restricting what the consumer's `di.ts` can import from the supplier BC, and update circular dependency exceptions if needed.
- Refer to existing cross-BC integrations as reference implementations (e.g., Training consuming Progress's `DifficultyQueryService` via `ProgressDifficultyAdapter`, or Progress consuming Training's `TrainingOutcomeService` via `TrainingOutcomeAdapter`).

### If any application layer changes (use cases classes)
- ensure use cases does not contain any real logic. Use cases are only responsible to orchestrate domain layer calls and infrastructure calls.
- ensure use cases are the glue between domain and infrastructure layers. They usually call a repository (interface in domain layer, implemented by infrastructure layer) to load or persist domain entities, and call methods on domain entities to execute business logic.
- ensure there is no sql or http calls in the application layer, this is an infrastructure concern.
- there are rare cases where infrastructure calls are needed in the application layer, e.g. for transaction handling. In such pure technical concerns, there DOES NOT need to be an interface in the domain layer.

### If any test code changes
- ensure test code is clean and easy to read. the follow the same quality standards as production code. Fixtures must be used to encapsulate complex logic. Asserters must be used to encapsulate complex assertions. Test code duplication must be avoided.
- ensure tests are reliable and deterministic. There must be no flaky tests.
- ensure test locations fit the project conventions.
- do not use mocks or stubs unless absolutely necessary. prefer use testcontainers or in-memory implementations (fakes) or test doubles that have the same behavior as the real implementation.
- leverage typescript default parameters which allow providing a default implementation that is used in most tests (and production), but can be overridden in specific tests.

### If a new interfaces layer (API, Astro page, cli command, ... ) is added or changed
- ensure there are only a few tests that test the whole execution chain from the interface layer down to the domain layer. These tests are usually integration tests that ensure the wiring and integration works as expected and the overarching behavior is covered (e.g. a testing 1 good case returning 200, and a few bad cases returning 4xx/5xx).

### If any user-visible text (content, copy, marketing) is added or changed

- **No AI slop markers**: scan all added/changed user-visible text for AI-generated content tells. Fix any found:
  - **Em dashes (—)**: for marketing/copy content (components, page templates, data files): limit to 1-2 per page maximum. Replace overuse with commas, colons, periods, or sentence splits. For blog posts (long-form): review each em dash — they are a natural writing tool but still overused by AI. If a blog post has >4 em dashes, flag it. Legal documents and `&mdash;` used as bullet markers in UI components are exempt.
  - **Banned phrases**: `delve`, `tapestry`, `game-changer`, `unleash`, `harness`, `elevate`, `transform`, `revolutionize`, `disrupt`, `cutting-edge`, `best-in-class`, `world-class`, `next-level`, `synerg`, `holistic`, `frictionless`, `seamless`, `bespoke`, `curated`, `thought-leader`, `groundbreaking`, `state-of-the-art`, `mission-critical`, `in today's world`, `in today's landscape`, `dive deep`, `unlock the power`, `unlock the secrets`, `master the art`, `take your.*to the next level`.
  - **Marketing cliché openings**: `Imagine if`, `Picture this`, `What if I told you`, `Sound familiar`, `We've all been there`, `Let's face it`, `The best part`, `But wait`, `Here's the secret`, `Game over`, `Level up`, `Supercharge`.
  - **Forced transitions**: `Moreover,`, `Furthermore,`, `In conclusion,`, `To summarize,`, `In summary,`, `It's worth noting`, `Think of it as`, `In other words`.
  - Scan command (copy): `rg -in '—|delve|tapestry|game-changer|unleash|harness|elevate|revolutionize|disrupt|cutting-edge|best-in-class|world-class|next-level|synerg|holistic|frictionless|seamless|bespoke|curated|thought-leader|groundbreaking|state-of-the-art|mission-critical|in today.s world|dive deep|unlock the power|master the art|take your.*to the next level|Imagine if|Picture this|What if I told|Sound familiar|We.ve all been|Let.s face it|The best part|But wait|Here.s the secret|Game over|Level up|Supercharge|Moreover,|Furthermore,|In conclusion,|To summarize,|In summary,|It.s worth noting|Think of it as|In other words' apps/landing-page/src/components/ apps/landing-page/src/pages/ apps/landing-page/src/data/ apps/landing-page/src/layouts/` — exclude `privacy-policy.astro`, `legal-notice.astro`, `terms-of-service.astro`. Zero matches expected.
  - Scan command (blog): `rg -in '—|delve|tapestry|game-changer|unleash|harness|elevate|revolutionize|cutting-edge|best-in-class|world-class|next-level|synerg|holistic|frictionless|seamless|bespoke|curated|thought-leader|groundbreaking|state-of-the-art|mission-critical|in today.s world|dive deep|unlock the power|master the art|take your.*to the next level|Imagine if|Picture this|What if I told|Sound familiar|We.ve all been|Let.s face it|The best part|But wait|Here.s the secret|Game over|Level up|Supercharge|Moreover,|Furthermore,|In conclusion,|To summarize,|In summary,|It.s worth noting|Think of it as|In other words' apps/landing-page/src/content/blog/`. Flag any post with >4 em dashes or any banned phrase hits.

### If any changes touch data that contains personal data (PII)

The following tables contain personal data and have GDPR implications. If any of these tables are modified, or if new tables/columns that store PII are introduced, these rules apply:

- **Personal data inventory**: every column that stores PII (email, name, IP, user-agent, GitHub ID, token, user-generated text) **MUST** be documented in the privacy policy. If a new PII column is added, the privacy policy page (`apps/landing-page/src/pages/privacy-policy.astro`) **MUST** be updated to disclose it.
- **Retention policy alignment**: every new table that stores personal data **MUST** have a defined retention period in the retention cron (`src/lib/shared/retention/RetentionCleanupJob.ts` or equivalent). If no retention is appropriate (e.g., data needed until account deletion), this **MUST** be documented in `data-model.md` under the retention schedule.
- **Account deletion coverage**: if a new table with an `account_id` or `developer_profile_id` FK is added, it **MUST** be included in the account deletion cascade in `DeveloperProfileUseCases.deleteAccount()` — either via FK `ON DELETE CASCADE`, explicit DELETE, or `ON DELETE SET NULL` (for anonymized retention). If the table is missed, account deletion will fail with a FK violation.
- **Data export coverage**: if a new table stores user-created or user-provided data (answers, feedback, preferences), it **MUST** be included in the `AccountDataExportService` JSON export. Verify by checking the export JSON structure covers all tables with user data.
- **Consent gating**: if a new analytics/tracking event is added that stores visitor data before they have consented, it **MUST** be gated behind the consent check (for landing page: `hasAnalyticsConsent()` in middleware; for app: only for authenticated users via terms acceptance).
- **Third-party transfer disclosure**: if any new data is sent to a third party (email provider, LLM provider, payment provider, analytics tool), the privacy policy **MUST** be updated to disclose the third party, what data is sent, and the legal basis.

### If any changes touch the account deletion flow

- **Deletion completeness**: verify the deletion covers ALL tables that reference the user. Run the migration SQL for the deletion manually in a test environment and confirm no FK violations occur. The checklist of tables to verify: `developer_profiles`, `auth_sessions`, `learner_training_states` (cascade), `sessions` (cascade), `slots` (cascade), `attempts` (cascade), `exercise_type_difficulties` (SET NULL), `llm_call_logs`, `deep_dive_courses`, `deep_dive_llm_call_logs`, `exercise_feedback`, `general_feedback`, `announcement_served_records`, `user_exercise_servings` (cascade), `earned_achievements` (cascade), `analytics_events` (SET NULL), `subscriptions`, `trial_records`, `premium_allowlist`, `cached_exercises` (if user-linked).
- **Anonymization correctness**: verify that anonymized tables (exercise_type_difficulties, analytics_events) produce valid data after account_id is set to NULL. Queries that aggregate by account_id should gracefully exclude NULL rows.
- **Post-deletion verification**: confirm the user cannot log in after deletion (session cleared, profile gone). Confirm a re-signup creates a fresh profile with no residual data.

### If any changes touch the data export flow

- **Export completeness**: the JSON export **MUST** include data from ALL tables that store user-provided or user-generated content. Cross-reference the export structure against the personal data inventory. Current expected sections: profile, trainingPreferences, sessions (with slots and attempts), exerciseTypeDifficulties, deepDiveCourses, feedback (exercise + general), subscription, achievements.
- **Export format**: the JSON **MUST** be valid, parseable, and contain ISO-8601 dates. No internal IDs that require backend knowledge to interpret — use human-readable field names.

### If any changes touch terms acceptance or consent flows

- **Terms version tracking**: if the Terms of Service or Privacy Policy content changes, the version string on the legal page **MUST** be bumped (e.g., `v1.0` → `v1.1`). The version constant in the terms-acceptance page **MUST** be updated to match. Existing users who already accepted a previous version are grandfathered; new users see the new version.
- **Consent cookie schema**: if the consent cookie format changes, ensure backward compatibility — old cookies should either be parsed correctly or treated as "no consent" (forcing re-prompt).
- **Legal page links**: every form that collects personal data (early-access, feedback, contact) **MUST** have a visible link to the privacy policy near the submit button. Verify by rendering the page and checking the link is present and functional.

### If any changes touch the retention/deletion automation

- **Idempotency**: the retention cron **MUST** be safe to run multiple times. Re-running should affect zero rows on the second pass. Verify by running `?dry-run=true` twice.
- **Aggregation before deletion**: if raw events are deleted, verify that aggregation to summary tables happens first (within the same transaction). No data loss should occur — raw events are replaced by daily counts.
- **Landing page events**: if the `landing_page_events` table schema changes, update both the insertion code (middleware) and the aggregation SQL in the retention cron.

### If new third-party integrations are added

- **Vendor disclosure**: the privacy policy **MUST** be updated with the new vendor: name, purpose, role (processor/controller), what data is shared, and transfer mechanism (EU/US/other).
- **DPA requirement**: if the vendor acts as a data processor, a Data Processing Agreement (DPA) **MUST** be in place before production use. Flag this as a "needs legal review" item.
- **Subprocessor list**: the privacy policy's subprocessor table **MUST** be updated.
- **Environment variable**: new API keys/secrets **MUST** be added to `.env.example` (without actual values) and documented in the spec's technology list.

### If any changes touch legal page content

- **Version bump**: content changes to privacy-policy, terms-of-service, or legal-notice **MUST** update the version string and "Last updated" date at the bottom of the page.
- **Link integrity**: all cross-links between legal pages (e.g., Terms referencing Privacy Policy, checkout referencing Refund section) **MUST** be verified as functional after any rename or restructure.
- **Footer links**: both the landing page footer (`apps/landing-page/src/components/Footer.astro`) and the app footer (in `AppShell.astro`) **MUST** link to all legal pages. If a new legal page is added, it **MUST** be linked from both footers.

## Execution 

1. you get the content / changes to review
2. you check which of the above requirements apply to the current changes
3. you send me the list of requirements that apply and need to be checked and why, and ask for confirmation
4. after confirmation, you verify each requirement one by one

## Next Step

Once backend verification passes, recommend running `/speckit.workflow.qa` for end-to-end browser verification.
