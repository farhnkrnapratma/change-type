<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Change Types

This page lists all twenty Change Types: what each one is for, its default risk, and what it forbids. It also helps you choose between similar types. The full contract of each type, with constraints, success criteria and expected output, is in [`references/types.md`](../../skills/change-type/references/types.md).

## Prerequisites

- change-type installed ([Install change-type](../01-getting-started/01-install.md)).
- How a request names its type ([Ask for a change](../02-guides/01-ask-for-a-change.md)).

## Categories

The types are grouped in the four maintenance categories of ISO/IEC 14764:

| Category | Purpose | Types |
| --- | --- | --- |
| Corrective | Fix existing defects | PATCH, BUG-FIX, HOTFIX, ROLLBACK |
| Adaptive | Adapt to a new environment | UPDATE, UPGRADE, MIGRATION, PORTING, DEPLOYMENT, RELEASE |
| Preventive | Reduce the risk of future problems | MAINTENANCE, HARDENING, INTEGRATION, REFACTOR |
| Perfective | Improve quality, features or performance | ENHANCEMENT, OPTIMIZATION, REWORK, FEATURE, MODERNIZATION, REWRITE |

## All types

| Type | Default risk | Goal | Forbidden | Example request |
| --- | --- | --- | --- | --- |
| PATCH | LOW | Fix one known defect with the smallest possible change. | Refactoring unrelated code; new dependencies without a strong reason; file-wide formatting. | `PATCH: getUser(missingId) throws; return null instead.` |
| BUG-FIX | LOW-MEDIUM | Fix a bug that may span several interacting components. | Refactoring code not tied to the bug; changing unrelated features. | `BUG-FIX: orders after midnight UTC get yesterday's date.` |
| HOTFIX | MEDIUM | Resolve a critical production issue as fast as possible. | Architectural changes; changes that need a long review; migrations without a rollback. | `HOTFIX: checkout returns 500 for every card payment.` |
| ROLLBACK | HIGH | Return the system to an earlier state after a bad change. | Combining the rollback with a fix; partial rollbacks. | `ROLLBACK: revert release 0.2.0 in production.` |
| UPDATE | LOW-MEDIUM | Move dependencies or components to a newer compatible version. | New features that use the new version; business logic changes. | `UPDATE: bump all minor versions in package.json.` |
| UPGRADE | HIGH | Move a platform or framework to a new major version. | Feature work in the same change; skipping versions that need migration steps. | `UPGRADE: Svelte 4 to Svelte 5.` |
| MIGRATION | HIGH | Move to a different technology or architecture. | New features; business logic changes; one-way moves without a rollback path. | `MIGRATION: MySQL to PostgreSQL.` |
| PORTING | HIGH | Make the software run on another platform, OS or runtime. | Features that exist on one platform only; business logic changes. | `PORTING: make the CLI run on Windows.` |
| DEPLOYMENT | MEDIUM-HIGH | Deploy to an environment such as staging or production. | Application code changes; production without staging validation. | `DEPLOYMENT: ship the API to staging.` |
| RELEASE | MEDIUM | Version, changelog, tag and package an official release. | Last-minute features; skipping tests. | `RELEASE: prepare 0.2.0.` |
| MAINTENANCE | LOW | Routine upkeep: dead code, docs, config, deprecation warnings. | Removing code still in use; logic changes; new features. | `MAINTENANCE: remove the unused v1 helpers.` |
| HARDENING | MEDIUM | Close vulnerabilities and reduce the attack surface. | New features; functional regressions. | `HARDENING: validate upload file names.` |
| INTEGRATION | MEDIUM-HIGH | Connect separate components or services. | Changing the core logic of either side; new features. | `INTEGRATION: send order events to the billing service.` |
| REFACTOR | HIGH | Improve structure without changing observable behaviour. | Fixing bugs found on the way; adding functionality; changing test expectations. | `REFACTOR: split report.ts into one file per report.` |
| ENHANCEMENT | MEDIUM | Improve an existing feature without changing its purpose. | Changing a public API without versioning; a whole new feature. | `ENHANCEMENT: show inline errors on the signup form.` |
| OPTIMIZATION | MEDIUM | Make it faster or leaner with the same results. | Trading correctness for speed; optimizing without a benchmark. | `OPTIMIZATION: speed up GET /search.` |
| REWORK | MEDIUM-HIGH | Redo work that didn't meet its requirements. | New requirements; changing parts that are already acceptable. | `REWORK: the export ignores the date filter it was built for.` |
| FEATURE | MEDIUM-HIGH | Build functionality that doesn't exist yet. | Changing existing features; core infrastructure without approval; scope beyond the acceptance criteria. | `FEATURE: let users export invoices as PDF.` |
| MODERNIZATION | HIGH | Move to current technology or patterns, behaviour unchanged. | New features; business rule changes. | `MODERNIZATION: callbacks to async/await in src/io.` |
| REWRITE | VERY HIGH | Rewrite part or all of the code from scratch, with parity. | Changing requirements; dropping features silently; a one-shot rewrite without milestones. | `REWRITE: the parser, keeping every test green.` |

HIGH and VERY HIGH types must include a rollback plan in the brief. When in doubt, the agent raises the risk level rather than lowering it.

## Choosing between similar types

**PATCH, BUG-FIX or HOTFIX?**

- One defect in one small spot: PATCH.
- The cause spreads over several files, or needs a test harness: BUG-FIX.
- Production is down and speed beats polish: HOTFIX. A temporary fix is allowed, and a rollback plan is required.

**UPDATE, UPGRADE or MIGRATION?**

- A compatible version bump (minor or patch): UPDATE.
- A major version with breaking changes (framework 4 → 5): UPGRADE.
- A different technology altogether (MySQL → PostgreSQL, REST → events): MIGRATION.

**REFACTOR, REWORK, MODERNIZATION or REWRITE?**

- Same behaviour, better structure: REFACTOR.
- The behaviour was wrong for the requirements, so redo it: REWORK.
- Same behaviour on newer technology or patterns: MODERNIZATION.
- Start over from scratch, keeping parity: REWRITE.

**ENHANCEMENT or FEATURE?**

- Make an existing feature better, such as its UX or validation: ENHANCEMENT.
- Let users do something they couldn't do before: FEATURE.

## What each category allows

| Question | Corrective | Adaptive | Preventive | Perfective |
| --- | --- | --- | --- | --- |
| May add features | No | No | No | FEATURE; ENHANCEMENT in small ways |
| May change the public API | No | UPGRADE and MIGRATION; UPDATE depends | INTEGRATION depends | REWORK and FEATURE (ENHANCEMENT only with versioning) |
| Rollback plan required | HOTFIX | UPGRADE, MIGRATION, PORTING, DEPLOYMENT | — | MODERNIZATION, REWRITE |

The per-type comparison tables are at the end of [`types.md`](../../skills/change-type/references/types.md#comparison-tables).

## See also

- [The brief and the scope alert](02-brief-and-alert.md)
- [Ask for a change](../02-guides/01-ask-for-a-change.md)

---

[← Previous: Update or remove the skill](../02-guides/03-update-or-remove.md) · [Index](../README.md) · [Next: The brief and the scope alert →](02-brief-and-alert.md)
