---
name: simplify-repo
description: "Repo simplification: delete over-engineering, dead code, obsolete compat and migration support; land the smaller architecture and verify against baseline, or audit-only with grouped findings and an ordered cleanup plan."
disable-model-invocation: true
---

# Simplify Repo

Subtraction, implemented. Leave fewer concepts, states, branches, files, exports, dependencies, and maintenance obligations than you found, with real behavior, safety, and accessibility intact.

This is an implementation skill. Ending at an audit, proposal, or recommendation list is failure unless the user asked for audit-only mode or a stop condition below fired.

## Modes

- **Implement** (default): steps 1–9.
- **Audit-only**: the user says audit first, don't edit yet, report only, solo auditoría, or asks for a cleanup plan. Run steps 1–5 read-only, then present the audit report per [references/audit-report.md](references/audit-report.md). No product edits, no commits, no tracker writes unless asked. Say at the start that the pass runs in audit-only mode. A later "go" runs implement mode on the approved plan steps and reuses the audit evidence that is still valid.

Optimize for the product that exists today. Not for the platform someone imagined.

## When To Use

- "simplify this repo", "remove over-engineering", "repo-wide refactor", "make this maintainable again"
- flows nobody can trace: wrappers, registries, queues, retry state machines, lifecycle flags with no measured need
- parallel old and new implementations living side by side
- a repo where docs, tests, and tasks describe an architecture that no longer exists
- a rewrite request where the honest answer is deletion, not another layer
- a deep cleanup audit: dead or unreachable code, duplicate logic, obsolete compatibility layers, schema and migration support that may no longer be needed (audit-only mode)

For a narrow test, CI, interface, maintenance, or bug request, keep the work on that surface. Do not turn it into a repository-wide refactor. Repair failing checks before treating them as evidence for a deletion.

## Self-contained workflow

This folder includes the mapping, design, deletion, interface, reporting and verification guidance needed for the pass. No other skill is required.

- Start a keep-or-delete decision with the supported behavior and its consumers. Try deletion, direct calls and one clear owner before adding an abstraction.
- Reuse the project's working record. For long work, keep objective, decisions, changed paths, valid checks, blockers and next action in that record.
- Use the bundled references at the relevant process step. Keep one implementation workflow and one evidence record across slices.
- Consult official migration guides or platform documentation only when a concrete version or support question needs external evidence.
- Record work that cannot safely land in the existing tracker with exact paths, impact, missing evidence and next action. Remote tracker writes need authority.
- Use the operator's language. Keep reports concrete and preserve commands, paths, identifiers and uncertainty.

## Hard Rules

- Repo instructions win: `AGENTS.md`, `CONTRIBUTING.md`, `README`, package-level rules, lint/format/test/commit conventions, ADRs. If a convention is obsolete, change it in the same pass and say why.
- Start with `git status -sb` and the merge base. Preserve unrelated, user, and other-agent changes.
- No `reset --hard`, `clean`, `restore`, force-push, rebase, or history rewrite without explicit user consent.
- No repo-wide reformat, rename sweep, or unrelated cleanup. It hides the real diff.
- No deletion without the evidence bar below and the authority required for the exact action. File deletion requires explicit authorization.
- Avoid leaving redundant implementations after an authorized cutover. Retain supported paths when a staged migration or approval still requires them.
- Preserve supported public contracts. Do not add a compatibility wrapper for a merely hypothetical requirement.
- No new dependency to replace a few straightforward lines. No custom framework to avoid one dependency call.
- Never fake verification, commits, pushes, or pull requests. Never claim hardware, network, credential, or integration behavior was exercised when it was not.
- Secrets stay out of logs, diffs, reports, and commits.

## Safety Floor

Do not simplify these away. They are the behavior, not the ceremony.

- Validation at trust boundaries, and parsing of untrusted input or protocol messages
- Authentication, authorization, credential redaction, secret handling
- Atomic writes where interruption corrupts data, and restrictive permissions on sensitive files
- Data-loss protection, and migration history still needed by existing databases or supported versions ([references/migrations.md](references/migrations.md))
- Accessibility behavior and explicitly supported user behavior
- Errors and recovery paths that let a caller or user decide something

Internal layers do not need to re-defend values already validated at a clear boundary. That duplication is fair game.

## Process

1. Frame and protect.
   - Confirm scope (whole repo or named surface), mode (implement, default; audit-only on request), and any blocking repo convention.
   - `git status -sb`, current branch, merge base, pre-existing modified and untracked files.
   - Reuse the existing working record when the work needs tracking. Create a durable plan or ticket only when requested or required by the tracker contract; use simple English.
   - Done: scope, mode, protected pre-existing changes, and any required working record are clear.

2. Map product and ownership.
   - Product purpose, main user flows, entry points, routes and how they are mounted, runtime targets, packages, public APIs, dependencies, state and persistence owners, database schema source and migration runner, UI entry points, design tokens, tests, build, CI, scripts, docs, ADRs, open issues touching the area.
   - For a large repo, use an existing current code map or search entry points, imports, callers, tests and configuration with the repo's search tools. Record each affected flow and its state owner, then read only those paths.
   - Which files are authoritative and which only restate them.
   - Done: you can name every real flow and who owns its state.

3. Baseline.
   - Reuse current baseline results and inspect the relevant contracts. Run a baseline probe only when before/after behavior cannot otherwise be established or its answer determines the next edit. Do not run every available gate before editing.
   - Classify every failure: pre-existing, environment, missing credential, hardware, network, or reproducible product bug.
   - Done: relevant baseline evidence is available where comparison is needed; gaps are explicit. Never blame pre-existing failures on this pass.

4. Trace flows, then audit for deletion.
   - Per flow: entry point, domain operation, state transitions, validation boundary, persistence, network, protocol mapping, error path, recovery path, user-visible feedback.
   - Find authoritative state versus mirrored state, uncalled or unreachable code, unconsumed exports, duplicate logic, abstractions with one implementation, checks that repeat prior validation, obsolete compatibility layers, machinery serving a hypothetical.
   - Find hidden and needless coupling and list every special case before fixing any. Group special cases under the one ownership fix that removes them.
   - When the repo has a database, trace schema, migrations, applied-state, and migration support code per [references/migrations.md](references/migrations.md). Keep history still needed by existing databases apart from support code that is obsolete.
   - Check usage before you call anything dead. Record false positives as "checked and kept" with their evidence.
   - Rank candidates by deletion value against behavioral risk. Read [references/deletion-audit.md](references/deletion-audit.md) for the smell catalog, per-finding record, confidence scale, grouping, and line estimate.
   - Done: a ranked candidate ledger where each entry names exact paths, evidence, confidence, group, and its smallest replacement.

5. Choose the target shape.
   - Smallest architecture that serves today's domain operations: domain verbs, one implementation per real backend, one persistence owner, thin entry points, honest concurrency, platform cancellation, a small decision-oriented error model.
   - Read [references/target-shape.md](references/target-shape.md) before designing replacements.
   - Name breaking changes now, before implementing them.
   - In audit-only mode, turn the target into the ordered cleanup plan per [references/audit-report.md](references/audit-report.md) and stop.
   - Done: target described in terms of current product behavior, with breaking changes listed.

6. Land deletion slices.
   - One slice = one coherent behavior: replacement in, machinery out, tests moved to the retained behavior, docs and comments for the deleted design removed.
   - Fix at the ownership point, not per caller. Finish half-built behavior when callers, tests, UI, docs, or siblings make the intent inferable.
   - During the batch, inspect diffs and record meaningful decisions. Add only missing behavior coverage; hold test runs and full validation for final integration.
   - Keep changes coherent and remove obsolete paths within the requested cutover. Use an early diagnostic only if its answer blocks the next edit.
   - Done: the source batch has no dead remainder and is ready for final proof. Commits require authorization.

7. Interface pass.
   - Only when the repo ships a UI. Flow completeness, token and theme use, layout and overflow, accessibility, feedback states, animation lifecycles, gallery coverage.
   - Follow [references/interface-pass.md](references/interface-pass.md) for layout, accessibility, feedback and animation checks in the running application.
   - Done: every reviewed screen and state either fixed or recorded with a reason.

8. Verify against baseline, then re-review for maintainability.
   - Select the applicable final gate or focused checks for changed risks. Avoid commands already covered by an aggregate gate. Inspect the final scoped diff and follow [references/verification.md](references/verification.md).
   - Second critical pass on your own result: new abstraction that can go, split ownership you introduced, one-caller wrapper, one-implementation interface, duplicated state, impossible branch, config that never varies, leaked lifecycle, ceremony test, surviving compat layer or placeholder, special case the redesign should have absorbed, import of more volatile code, typical change that still touches several places.
   - Resolve findings now when it is safe. Record the rest.
   - Done: results separated into fixed baseline failures, remaining baseline failures, new failures, and manual checks still owed.

9. Close out.
   - Update docs, specs, tickets, and ADRs to the implemented system. Archive or mark superseded plans without rewriting their history.
   - Commit, push, or update a PR only within explicit authorization. Credentials establish capability, not consent. Keep authorized commits independently reviewable.
   - Final report per [references/report.md](references/report.md), limited to the changes, evidence, and remaining decisions that matter.
   - Done: docs match code, tracker matches reality, report states truthfully what ran and what did not.

## Deletion Evidence Bar

After obtaining any required authority, delete only when at least one condition holds and the evidence is in the working context:

- No caller: symbol and string search across source, tests, config, scripts, docs, and generated call sites, plus dynamic-access patterns for the language.
- Export with no consumer inside or outside the repo, and not a supported public API.
- Behavior fully covered by a retained path you traced end to end.
- Generated file with established ownership and a verified regeneration path, after checking that it contains no protected or unique data. Git ignore status alone is not proof that deletion is safe.
- Doc, test, or fixture that only preserves machinery this pass removed.
- Schema or migration support code that meets the database bar in [references/migrations.md](references/migrations.md).

Dead-code tools (unused exports, unused dependencies, coverage, reachability) give candidates, not evidence. Confirm each hit with the search above. Use tools the repo already has; a one-off download needs the user's consent.

Stop and ask when the target may be a supported public API, a release artifact, security evidence, user notes, migration history, or when ownership cannot be established.

Age, naming, and vibes are not evidence.

## Stop Conditions

Continue through routine phases without asking. Pause only for: destructive or irreversible action, two equally plausible product behaviors, a breaking change to a supported public contract with unclear intent, missing credentials or hardware or services, or a repo instruction that requires approval.

When blocked: finish independent work, record the blocker and missing evidence in the existing working record, name the smallest decision needed, and never fabricate the result. Update a tracker only within its contract and authorized scope.

## Anti-Goals

- Line-count targets. Deletion of concepts is the metric, not lines. Report a line estimate when asked or useful; never shape findings to grow it.
- Abstractions added only to satisfy DRY or SOLID. See the principles in [references/target-shape.md](references/target-shape.md).
- Moving files to look organized.
- Replacing machinery with fashionable machinery.
- Deferring to a ticket what could land in this pass.
- Weakening tests to turn the suite green.

## Output Shape

Audit-only mode: the audit report per [references/audit-report.md](references/audit-report.md): scope and coverage; findings grouped into safe deletions, refactors, and changes that need a migration plan; checked and kept; line estimate; ordered cleanup plan with checks per step; decisions owed.

Implement mode: a concise report per [references/report.md](references/report.md) covering changes, relevant proof, skipped checks, and material risks.
