<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Change Type Definitions

Each Change Type defines a **behavior contract** for the agent: what it may
touch, what is forbidden, and how success is proven. Read only the section for
the Change Type in use.

## Contents

- [Taxonomy](#taxonomy)
- Corrective: [PATCH](#patch) · [BUG-FIX](#bug-fix) · [HOTFIX](#hotfix) ·
  [ROLLBACK](#rollback)
- Adaptive: [UPDATE](#update) · [UPGRADE](#upgrade) ·
  [MIGRATION](#migration) · [PORTING](#porting) ·
  [DEPLOYMENT](#deployment) · [RELEASE](#release)
- Preventive: [MAINTENANCE](#maintenance) · [HARDENING](#hardening) ·
  [INTEGRATION](#integration) · [REFACTOR](#refactor)
- Perfective: [ENHANCEMENT](#enhancement) · [OPTIMIZATION](#optimization) ·
  [REWORK](#rework) · [FEATURE](#feature) ·
  [MODERNIZATION](#modernization) · [REWRITE](#rewrite)
- [Comparison tables](#comparison-tables)

---

## Taxonomy

Every Change Type belongs to one of the four maintenance categories of
ISO/IEC 14764:

| Category       | Purpose                                     | Change Types                                                       |
| :------------- | :------------------------------------------ | :----------------------------------------------------------------- |
| **Corrective** | Fix existing defects                        | PATCH, BUG-FIX, HOTFIX, ROLLBACK                                   |
| **Adaptive**   | Adapt to a new environment                  | UPDATE, UPGRADE, MIGRATION, PORTING, DEPLOYMENT, RELEASE           |
| **Preventive** | Reduce the risk of future problems          | MAINTENANCE, HARDENING, INTEGRATION, REFACTOR                      |
| **Perfective** | Improve quality, features, or performance   | ENHANCEMENT, OPTIMIZATION, REWORK, FEATURE, MODERNIZATION, REWRITE |

Use the category to decide when a Change Type feels ambiguous.

---

## PATCH

```text
Change Type : PATCH
Risk Level  : LOW
Category    : Corrective
Goal        : Fix an identified defect with the smallest possible change.
```

**Constraints:**

- No new features.
- No public API changes (signatures, endpoints, contracts).
- No database schema changes.
- No business logic changes outside the defect.
- Touch as few files as possible.
- Keep backward compatibility.

**Forbidden changes:**

- Refactoring unrelated code.
- New dependencies without a strong reason.
- File-wide formatting or style changes.

**Success criteria:**

- The reported bug is resolved.
- The existing test suite passes without test changes.
- No behavior change outside the affected area.
- The smallest possible diff.

**Expected output:**

- A short root cause analysis.
- The modified files, each with a reason.
- Why this is a valid minimal fix.

---

## BUG-FIX

```text
Change Type : BUG-FIX
Risk Level  : LOW-MEDIUM
Category    : Corrective
Goal        : Fix an identified bug. Broader than PATCH: it may touch several
              areas when the bug involves interacting components.
```

**Constraints:**

- Fix the bug; do not improve things around it.
- No new features.
- Changes stay in areas relevant to the bug.

**Forbidden changes:**

- Refactoring code not directly tied to the bug.
- Changing the behavior of unrelated features.

**Success criteria:**

- The bug can no longer be reproduced.
- A regression test covers it.
- Other features are unaffected.

**Expected output:**

- Bug description and reproduction steps.
- Root cause analysis.
- The fix plus a regression test.

**PATCH vs BUG-FIX:** a PATCH is the absolute minimum change, often one or two
lines. A BUG-FIX may span several files when the bug is complex.

---

## HOTFIX

```text
Change Type : HOTFIX
Risk Level  : MEDIUM
Category    : Corrective
Goal        : Resolve a critical production issue as fast as possible. Speed
              and stability come first.
```

**Constraints:**

- Favor speed and stability over perfection.
- Temporary solutions are allowed if marked with TODO or FIXME.
- Avoid broad refactoring.
- Change only the affected production path.
- No new dependencies unless clearly urgent.

**Forbidden changes:**

- Architectural changes.
- Changes that need a long review.
- Database migrations without a rollback strategy.

**Success criteria:**

- Production works again.
- Production risk is minimized.
- The technical debt created is documented.
- A rollback path exists.

**Expected output:**

- A deploy-ready emergency fix.
- A short risk assessment.
- TODO or FIXME notes for the permanent solution.
- The permanent solution proposed as a separate task.

---

## ROLLBACK

```text
Change Type : ROLLBACK
Risk Level  : HIGH
Category    : Corrective
Goal        : Return the system to a previous state or version because a
              recent deployment or change caused problems.
```

**Constraints:**

- The rollback must be fast and predictable.
- Add no new code; return to a known-good state.
- Record the root cause for a post-mortem.

**Forbidden changes:**

- Combining the rollback with a fix. Roll back first, fix later.
- Partial rollbacks that leave the system inconsistent.

**Success criteria:**

- The system is back in a known, stable state.
- Data integrity is preserved.
- A post-mortem is planned.

**Expected output:**

- The rollback steps taken.
- Proof that the system is back to normal.
- A root cause summary for follow-up.

---

## UPDATE

```text
Change Type : UPDATE
Risk Level  : LOW-MEDIUM
Category    : Adaptive
Goal        : Move dependencies, libraries, configuration, or system
              components to a newer version.
```

**Constraints:**

- Keep API compatibility where possible.
- Document any breaking change clearly.
- Run the test suite after updating.

**Forbidden changes:**

- New features that use the new version (make a separate ENHANCEMENT).
- Business logic changes during the update.

**Success criteria:**

- The dependency or component is updated.
- All tests pass.
- No functional regressions.
- The changelog or dependency manifest is updated.

**Expected output:**

- What was updated, with old and new versions.
- Breaking changes found and how they were handled.
- Test results.

---

## UPGRADE

```text
Change Type : UPGRADE
Risk Level  : HIGH
Category    : Adaptive
Goal        : Move a platform, framework, or infrastructure to a significantly
              newer version (a major version bump).
```

**Constraints:**

- Use a separate branch or environment.
- Run the full regression suite.
- Provide a rollback plan.
- Document every breaking change.

**Forbidden changes:**

- Combining the upgrade with feature work.
- Skipping intermediate versions that need migration steps.

**Success criteria:**

- The system runs stably on the new version.
- All tests pass.
- A rollback plan exists.
- Dependency documentation is updated.

**Expected output:**

- An upgrade plan with checkpoints.
- Breaking changes and the adaptations made.
- Test results before and after.
- Rollback steps.

---

## MIGRATION

```text
Change Type : MIGRATION
Risk Level  : HIGH
Category    : Adaptive
Goal        : Move the system from its current technology or architecture to a
              target platform or structure.
```

**Constraints:**

- Preserve business functionality.
- Preserve data integrity (no unintended data loss).
- Provide a clear, tested rollback strategy.
- Run parallel tests before cutover.

**Forbidden changes:**

- New features during the migration.
- Business logic changes during the migration (make a separate task).
- One-way migrations without a rollback path, unless explicitly agreed.

**Success criteria:**

- The system works correctly on the target platform.
- Data is intact (validated before and after).
- Migration steps are documented and reproducible.
- The rollback plan exists and was tested (dry run where possible).
- No performance degradation on the target platform.

**Expected output:**

- A migration plan with checkpoints.
- A risk assessment and mitigation plan.
- A validation checklist for before, during, and after the migration.
- Rollback steps.

---

## PORTING

```text
Change Type : PORTING
Risk Level  : HIGH
Category    : Adaptive
Goal        : Make the software run on a different platform, OS, or runtime.
```

**Constraints:**

- Keep the same behavior on every target platform.
- Isolate platform-specific code paths behind abstractions.
- Test on every target platform before finishing.

**Forbidden changes:**

- New features that exist on only one platform.
- Business logic changes during porting.

**Success criteria:**

- The software works correctly on the target platform.
- Feature parity with the original platform.
- The test suite passes on every target platform.

**Expected output:**

- The platform-specific changes made.
- Test results for each platform.
- Known limitations or differences.

---

## DEPLOYMENT

```text
Change Type : DEPLOYMENT
Risk Level  : MEDIUM-HIGH
Category    : Adaptive
Goal        : Deploy the application to an environment such as staging or
              production. Focus on configuration, infrastructure, and the
              release process.
```

**Constraints:**

- No application code changes.
- Make sure the target environment is ready.
- Provide a rollback plan.
- Check health after deploying.

**Forbidden changes:**

- Application code changes (make a separate task).
- Deploying to production without staging validation.

**Success criteria:**

- The application works correctly in the target environment.
- Health checks pass.
- Monitoring is active.
- Rollback is available.

**Expected output:**

- The completed deployment checklist.
- Post-deployment verification results.
- Rollback steps.

---

## RELEASE

```text
Change Type : RELEASE
Risk Level  : MEDIUM
Category    : Adaptive
Goal        : Prepare and publish an official version: versioning, changelog,
              tagging, and packaging.
```

**Constraints:**

- No functional code changes in the release commit.
- The version follows semantic versioning or the agreed convention.
- The changelog is accurate and complete.

**Forbidden changes:**

- Last-minute features that skipped review.
- Skipping tests before the release.

**Success criteria:**

- The release artifact is built and available.
- The changelog is accurate.
- The version tag exists.
- Release notes are published.

**Expected output:**

- The completed release checklist.
- The changelog entry.
- The version tag and artifact.

---

## MAINTENANCE

```text
Change Type : MAINTENANCE
Risk Level  : LOW
Category    : Preventive
Goal        : Routine upkeep: remove dead code, update documentation, tidy
              configuration, clear deprecation warnings.
```

**Constraints:**

- No functional changes.
- Changes must be safe and low risk.
- Document what was removed and why.

**Forbidden changes:**

- Removing code that is still used.
- Changing logic in the name of "cleanup".
- New features.

**Success criteria:**

- The codebase is cleaner and easier to maintain.
- No functionality is lost.
- The test suite still passes.

**Expected output:**

- What was cleaned up or updated.
- Proof that nothing regressed.

---

## HARDENING

```text
Change Type : HARDENING
Risk Level  : MEDIUM
Category    : Preventive
Goal        : Improve security by closing vulnerabilities, reducing the attack
              surface, or tightening configuration.
```

**Constraints:**

- No user-facing changes, unless needed to close a vulnerability.
- Document every security change.
- Test that legitimate use cases still work.

**Forbidden changes:**

- New features alongside the hardening.
- Changes that cause functional regressions.

**Success criteria:**

- The targeted vulnerability or attack surface is closed.
- A security scan or audit shows the improvement.
- Legitimate functionality still works.

**Expected output:**

- The vulnerability closed.
- The configuration or code changes made.
- Verification through a security test or audit.

---

## INTEGRATION

```text
Change Type : INTEGRATION
Risk Level  : MEDIUM-HIGH
Category    : Preventive
Goal        : Connect components, systems, or services that were separate so
              they work together.
```

**Constraints:**

- Define the interface or contract between components before implementing.
- Change component internals only as far as the integration requires.
- Make error handling between components explicit.

**Forbidden changes:**

- Changing the core logic of the integrated components.
- New features inside the integration task.

**Success criteria:**

- The components work together according to the agreed contract.
- Error cases between components are handled.
- Integration tests pass.

**Expected output:**

- The interface or contract defined.
- The integration implementation.
- An integration test suite.

---

## REFACTOR

```text
Change Type : REFACTOR
Risk Level  : HIGH
Category    : Preventive
Goal        : Improve code structure without changing observable behavior.
              A purely internal improvement.
```

**Constraints:**

- No new features.
- No business logic changes.
- External behavior stays identical (same inputs, same outputs).
- No public API changes.

**Forbidden changes:**

- Fixing bugs found during the refactor (make a separate PATCH).
- Adding functionality "while I'm here".
- Changing test expectations, unless the test itself is wrong.

**Success criteria:**

- All existing tests pass unchanged.
- Readability, maintainability, or performance improves, with evidence.
- Code metrics improve (complexity, coupling, and so on, where relevant).
- No detectable behavior change.

**Expected output:**

- Why the refactor is needed now.
- The structural improvements made.
- Proof of preserved behavior (test results, before and after comparison).

---

## ENHANCEMENT

```text
Change Type : ENHANCEMENT
Risk Level  : MEDIUM
Category    : Perfective
Goal        : Improve an existing feature without changing its purpose. UX,
              performance, or maintainability may improve.
```

**Constraints:**

- Existing functionality keeps working.
- Backward compatibility is kept, or a migration path is provided.
- Touch only the relevant feature; no global refactoring.

**Forbidden changes:**

- Changing a public API contract without versioning.
- Adding an entirely new feature (that is a FEATURE).
- Changing fundamental behavior users rely on.

**Success criteria:**

- The feature is more useful, efficient, or maintainable.
- No regressions in existing tests.
- Documentation is updated if behavior changed.
- Benchmarks do not regress (where relevant).

**Expected output:**

- The enhancement and its justification.
- An impact analysis (what changed, who is affected).
- The implementation, plus tests if behavior changed.

---

## OPTIMIZATION

```text
Change Type : OPTIMIZATION
Risk Level  : MEDIUM
Category    : Perfective
Goal        : Improve performance, resource efficiency, or response time
              without changing functional behavior.
```

**Constraints:**

- External behavior stays identical: equally correct, only faster or leaner.
- Measure before and after (a benchmark is required).
- No public API changes.

**Forbidden changes:**

- Changing output or behavior for performance (trading away correctness).
- Optimizing without a benchmark that proves a bottleneck.

**Success criteria:**

- The target metric is reached (latency, throughput, memory, CPU).
- No functional regressions.
- Before and after benchmarks are documented.

**Expected output:**

- A profiling report that identifies the bottleneck.
- Benchmarks before and after.
- The optimization techniques used.

---

## REWORK

```text
Change Type : REWORK
Risk Level  : MEDIUM-HIGH
Category    : Perfective
Goal        : Redo work because the previous implementation did not meet the
              requirements or the expected quality.
```

**Constraints:**

- State clearly why the old implementation was inadequate.
- Make sure the requirements are clear before starting.
- Rework only the inadequate areas.

**Forbidden changes:**

- Adding requirements that were not in the previous version (that is a
  FEATURE).
- Changing areas that are already acceptable.

**Success criteria:**

- The reworked area meets the requirements it previously missed.
- No regressions elsewhere.
- Previously failing acceptance criteria now pass.

**Expected output:**

- The gap between the old implementation and the requirements.
- The new implementation.
- Proof that the requirements are met.

---

## FEATURE

```text
Change Type : FEATURE
Risk Level  : MEDIUM-HIGH
Category    : Perfective
Goal        : Implement new functionality that does not exist yet.
```

**Constraints:**

- The design fits the existing architecture.
- Include tests and documentation.
- Plan for extension; do not hardcode assumptions.
- Do not change the behavior of existing features.

**Forbidden changes:**

- Changing existing feature behavior (make a separate ENHANCEMENT).
- Changing core infrastructure without explicit approval.
- Adding scope beyond the agreed acceptance criteria.

**Success criteria:**

- The new capability is available and usable.
- Existing functionality is intact.
- All acceptance criteria are met.
- Tests cover the happy path and edge cases.
- Documentation or the changelog is updated.

**Expected output:**

- A design summary (how it fits the existing architecture).
- The implementation with tests.
- The acceptance criteria met.

---

## MODERNIZATION

```text
Change Type : MODERNIZATION
Risk Level  : HIGH
Category    : Perfective
Goal        : Move technology, architecture, or design patterns to a more
              modern standard with no (or minimal) business logic change.
```

**Constraints:**

- Business functionality is preserved.
- Work incrementally, not as a big bang.
- Keep API compatibility.

**Forbidden changes:**

- New features during modernization.
- Business rule or logic changes.

**Success criteria:**

- The system uses more modern technology or patterns.
- Existing behavior is preserved.
- Developer experience improves (build time, tooling, maintainability).

**Expected output:**

- A before and after stack comparison.
- The migration steps taken.
- Proof that behavior did not change.

---

## REWRITE

```text
Change Type : REWRITE
Risk Level  : VERY HIGH
Category    : Perfective
Goal        : Rewrite part or all of the code from scratch, usually because
              the old code is no longer maintainable or the stack must change.
```

**Constraints:**

- Define the rewrite scope clearly (partial or full).
- Preserve all documented behavior.
- Run old and new code in parallel to validate, where possible.
- Provide a rollback or fallback to the old code.

**Forbidden changes:**

- Changing business requirements during the rewrite.
- Dropping features without an explicit decision.
- A one-shot rewrite without milestones or checkpoints.

**Success criteria:**

- All existing behavior is preserved, proven by test parity.
- The new code is more maintainable, faster, or more modern.
- Rolling back to the old code is still possible.

**Expected output:**

- The rewrite scope and justification.
- A comparison matrix of old and new features.
- A test parity report.
- The rollback strategy.

---

## Comparison tables

Legend: ✅ yes · ❌ no · ⚠️ depends or limited · N/A not applicable

### Corrective

| Question                   | PATCH | BUG-FIX | HOTFIX |  ROLLBACK   |
| :------------------------- | :---: | :-----: | :----: | :---------: |
| May add features           |  ❌   |   ❌    |   ❌   |     ❌      |
| May change public API      |  ❌   |   ❌    |   ❌   |     ❌      |
| Temporary solution allowed |  ❌   |   ❌    |   ✅   | ✅ interim  |
| Rollback plan required     |  ❌   |   ❌    |   ✅   |     N/A     |
| Speed over perfection      |  ❌   |   ❌    |   ✅   |     ✅      |
| Existing tests must pass   |  ✅   |   ✅    |   ⚠️   |     ✅      |

### Adaptive

| Question                 | UPDATE | UPGRADE | MIGRATION | PORTING | DEPLOYMENT | RELEASE |
| :----------------------- | :----: | :-----: | :-------: | :-----: | :--------: | :-----: |
| May change schema        |   ⚠️   |   ⚠️    |    ✅     |   ❌    |     ❌     |   ❌    |
| May change public API    |   ⚠️   |   ✅    |    ✅     |   ❌    |     ❌     |   ❌    |
| Rollback plan required   |   ⚠️   |   ✅    |    ✅     |   ✅    |     ✅     |   ⚠️    |
| Needs a new environment  |   ❌   |   ⚠️    |    ⚠️     |   ✅    |     ✅     |   ❌    |

### Preventive

| Question                     | MAINTENANCE | HARDENING  | INTEGRATION | REFACTOR |
| :--------------------------- | :---------: | :--------: | :---------: | :------: |
| May change behavior          |     ❌      | ⚠️ security |     ⚠️      |    ❌    |
| May change public API        |     ❌      |     ❌     |     ⚠️      |    ❌    |
| May add features             |     ❌      |     ❌     |     ❌      |    ❌    |
| Integration tests required   |     ❌      |     ❌     |     ✅      |    ❌    |

### Perfective

| Question                 | ENHANCEMENT | OPTIMIZATION | REWORK | FEATURE | MODERNIZATION | REWRITE |
| :----------------------- | :---------: | :----------: | :----: | :-----: | :-----------: | :-----: |
| May add features         |  ⚠️ minor   |      ❌      |   ❌   |   ✅    |      ❌       |   ❌    |
| May change behavior      |  ⚠️ minor   |      ❌      |   ✅   |   ✅    |      ❌       |   ❌    |
| New tests required       |     ⚠️      | ✅ benchmark |   ✅   |   ✅    |      ⚠️       |   ✅    |
| Rollback plan required   |     ❌      |      ❌      |   ❌   |   ❌    |      ✅       |   ✅    |
