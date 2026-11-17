---
name: simplify-tests
description: "Test reduction: prune low-value tests, simplify fixtures and mocks, and reduce redundant test runs, or audit-only with grouped findings and an ordered plan. Use for bloated suites, test audits, or disproportionate testing in small projects."
---

# Simplify Tests

Reduce the cost of detecting useful failures. Fewer files or test names alone do not prove improvement. Work within the requested project or suite.

## Modes

- **Clean up** (default for reduce, prune, or clean requests): steps 1–4.
- **Audit-only**: the user asks for a review, audit, or plan, or says don't edit yet. Run steps 1–2 read-only and deliver the [audit report](#audit-report). No edits, no commits. Say so at the start. A later "go" runs steps 3–4 on the approved plan steps and reuses audit evidence that is still valid.

## 1. Find the cost and the contract

- Inspect Git state, project rules, test scripts, CI configuration, and the affected tests with their production callers. Follow an existing current code map when the repo requires it.
- Use existing logs and timings first. Identify duplicated commands, slow setup, unreliable tests, and assertions that churn with internal refactors. Do not start with a full-suite or coverage run merely to obtain a baseline.
- For a small project, start with its main behavior and reported problems. Use a short candidate list; no new scoring system, dashboard, coverage campaign, or test framework.
- Separate required release/CI gates from habitual local commands. Keep mandatory gates unless the user authorized changing that policy.
- Done: the bounded target, costly work, useful contracts, and required gates are clear.

## 2. Decide what earns its cost

For each candidate, ask: **Which plausible product failure does this detect, and where else is that same failure detected?** Read assertions and setup; filenames and coverage percentages are insufficient.

- **Keep** a unique check of supported behavior, a past bug that can recur, or a material boundary such as permissions, persistence, money, or recovery. Small projects can still have high-risk behavior.
- **Remove** an exact duplicate, a check of removed behavior, an assertion that only restates a constant/type/library guarantee, or a test that cannot fail when the claimed product behavior breaks. A constant or default that carries a real permissions, persistence, or protocol contract can still need protection.
- For a test claiming functional behavior, ask whether it still passes if the exercised callable only returns `undefined` and performs no work. Import-only success needs a specific packaging or import-side-effect contract; retain unique protection for that contract.
- **Consolidate** cases only when their setup, action, and failure class are equivalent. Keep distinct error causes and boundary conditions distinguishable. A giant test or a large parameter table is not a reduction in work.
- **Simplify** excessive mocks, fixture graphs, snapshots of implementation details, and test-only abstractions. Prefer a direct assertion at the cheapest existing public seam that observes the failure.
- A flaky or slow test may protect unique behavior. Fix its owning setup or retain it with the problem recorded; do not delete or skip it just to make the suite green. For a suite-only failure, compare the failing case alone and with its smallest known predecessor set. Inspect leaked mocks, global state, environment variables, shared files, timers, and cleanup before changing the test. Preserve the failing command and order; do not add retries to hide it.
- Check consumers before calling a fixture, helper, or snapshot unused: autouse and global setup, conftest or setup files, discovery config, snapshot files keyed by test name, shared factories, and scripts that select tests by name or tag.
- Done: each removal has evidence of duplication, obsolescence, or lack of useful signal. Retain uncertain cases and state the evidence gap.

## 3. Apply one coherent reduction

- Preserve unrelated work and production behavior. Consolidate supported candidates after checking consumers. Obtain explicit authority before deleting files, including unused fixtures, helpers, snapshots, or scripts.
- Reuse or improve a retained test before adding another. Add a replacement only when it preserves useful behavior coverage more simply; zero new tests is a valid result.
- Keep setup, action, and assertions together. Use existing helpers when they shorten the case; a little clear duplication can cost less than a generic test DSL or factory system.
- Reduce repeated local commands and overlapping test layers within scope. Choose one aggregate command or its relevant parts, not both. Changing CI, required coverage thresholds, or release gates needs explicit scope. Trace required-check names, downstream jobs and release consumers before changing a gate; do not weaken it to hide removed proof.
- Do not introduce a runner, dependency, fixture framework, production API, or architecture refactor to make this cleanup possible. Stop when further reduction would lose distinct protection or add complexity.
- Done: the diff removes maintenance or execution work and preserves each retained contract.

## 4. Verify once and report the limits

- Review existing coverage before choosing final checks. Run the smallest retained selection that observes the changed test setup and preserved behavior; check test discovery when files, names, or filters changed. Zero selected tests is not a pass.
- List without running to compare discovery before and after: `vitest list` (`--filesOnly`), `jest --listTests`, `pytest --collect-only -q`, `go test -list . ./...`, `cargo test -- --list`, `cargo nextest list`, `playwright test --list`. Go and Cargo filters that match nothing still exit 0, so compare the listed names, not the exit code.
- Use the full suite only for an explicit request, a mandatory gate, or a shared setup/runner change whose effects cannot be bounded. Reuse valid results; rerun only checks invalidated by a repair. Do not add coverage, mutation testing, shuffling, stress loops, or repeated benchmarks by default.
- Compare removed/retained behavior and setup complexity. Report counts when readily available. Claim a runtime gain only from comparable commands and environments; fewer tests alone is not timing evidence.
- Inspect the changed path for orphaned references and accidental coverage gaps. Report what was removed or simplified, what still protects the behavior, checks run or skipped, and any retained uncertainty.
- Done: reduction has evidence, discovery still works where changed, and the result states the limits of verification.

## Audit Report

Deliver findings in chat or the existing task record. Create a durable report or plan only when requested or required by the tracker contract; use simple English. If HTML is requested, render the findings with escaped content and evidence links.

Per finding:

- **ID and group:** `D` safe removal, `C` consolidate or simplify, `G` needs a gate or policy decision.
- **Exact paths:** test files, test names or line ranges, fixtures, helpers, snapshots, scripts, and the production behavior and caller each one claims to protect.
- **Why:** duplicate of which retained test, removed behavior, cannot fail, asserts only mocks or internals, churn shown in git history.
- **Change:** what to remove or simplify, and which retained test still catches the failure.
- **Risk:** the failure that could go undetected, and any flaky or slow history.
- **Confidence:** high when you read the assertions and setup on both sides and the retained test observes the same failure; medium when one gap remains (dynamic discovery, shared setup side effects, untraced production caller), named with its closing check; low is a lead only. Only high goes to `D`.
- **Estimate:** tests, files, and lines removed. Runtime saved only from existing comparable timings; otherwise "unknown".

Groups:

- **D:** exact duplicates, tests of removed behavior, assertions that cannot fail, fixtures and snapshots with no consumer.
- **C:** merge equivalent cases, simplify mocks and fixture graphs, move a check to a cheaper seam, drop repeated local commands.
- **G:** required CI gates, coverage thresholds, release checks, runner or config changes with shared effects. Needs that scope and an explicit plan for required-check settings and downstream consumers.

Include the relevant scope, coverage, evidence, retained protections, gaps, risks, and decisions. Use a table only when it helps compare findings or is requested.

Ordered plan: `D` first, then `C`, then `G`. One step is one reviewable change. Per step: tests and files touched, the retained test that keeps each protection, checks after the step (discovery check when files, names, or filters change; focused run of the retained selection with the exact command; zero selected tests is a failure), rollback, and any decision needed first.

## Ordinary work after cleanup

Default to **no new test** until there is a meaningful uncovered behavior or reproduced failure that is worth maintaining. Extend one nearby case before creating a new file. A focused manual or existing executable check can be enough for a small reversible change; it does not count as automated coverage. Use test-first cycles only for an explicit TDD request. Prefer the smallest useful check set at final integration, then stop.
