<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Change types

There are twenty types in four categories, taken from the maintenance
categories of ISO/IEC 14764. Each type sets what the agent may change, what it
must not touch, a default risk level, and how success is proven. The full
contract for each type is in
[`skills/change-type/references/types.md`](../skills/change-type/references/types.md).

## All types

| Type | Category | Default risk | Pick it when you want to… |
| --- | --- | --- | --- |
| PATCH | Corrective | LOW | Fix one known defect with the smallest possible change |
| BUG-FIX | Corrective | LOW-MEDIUM | Fix a bug whose fix may span several files |
| HOTFIX | Corrective | MEDIUM | Stop a critical production issue fast; a temporary fix is allowed |
| ROLLBACK | Corrective | HIGH | Return the system to an earlier state or version after a bad change |
| UPDATE | Adaptive | LOW-MEDIUM | Bump dependencies, libraries or config within compatible versions |
| UPGRADE | Adaptive | HIGH | Move a platform or framework to a new major version |
| MIGRATION | Adaptive | HIGH | Move data or architecture to a different technology |
| PORTING | Adaptive | HIGH | Make the software run on another platform, OS or runtime |
| DEPLOYMENT | Adaptive | MEDIUM-HIGH | Deploy to an environment such as staging or production |
| RELEASE | Adaptive | MEDIUM | Version, changelog and package an official release, without code changes |
| MAINTENANCE | Preventive | LOW | Routine upkeep: dead code, docs, tidying, with behaviour unchanged |
| HARDENING | Preventive | MEDIUM | Close vulnerabilities and reduce the attack surface |
| INTEGRATION | Preventive | MEDIUM-HIGH | Connect components or services that were separate |
| REFACTOR | Preventive | HIGH | Improve structure without changing observable behaviour |
| ENHANCEMENT | Perfective | MEDIUM | Improve an existing feature without changing its purpose |
| OPTIMIZATION | Perfective | MEDIUM | Make it faster or leaner while results stay the same |
| REWORK | Perfective | MEDIUM-HIGH | Redo an implementation that didn't meet its requirements |
| FEATURE | Perfective | MEDIUM-HIGH | Build functionality that doesn't exist yet |
| MODERNIZATION | Perfective | HIGH | Move to current technology or patterns, behaviour unchanged |
| REWRITE | Perfective | VERY HIGH | Rewrite part or all of the code from scratch, with parity |

HIGH and VERY HIGH types must include a rollback plan in the brief. When in
doubt, the agent raises the risk level rather than lowering it.

## Choosing between similar types

**PATCH, BUG-FIX or HOTFIX?**

- One defect, one small spot: PATCH.
- The cause spreads over several files or needs a test harness: BUG-FIX.
- Production is down and speed beats polish: HOTFIX. It allows a temporary
  fix, and needs a rollback plan.

**UPDATE, UPGRADE or MIGRATION?**

- A compatible version bump (minor or patch): UPDATE.
- A major version with breaking changes (framework 4 → 5): UPGRADE.
- A different technology altogether (MySQL → PostgreSQL, REST → events): MIGRATION.

**REFACTOR, REWORK, MODERNIZATION or REWRITE?**

- Same behaviour, better structure: REFACTOR.
- Behaviour was wrong for the requirements, so redo it: REWORK.
- Same behaviour on newer technology or patterns: MODERNIZATION.
- Start over from scratch, keeping parity: REWRITE.

**ENHANCEMENT or FEATURE?**

- Making an existing feature better, such as UX or validation: ENHANCEMENT.
- Adding something users couldn't do before: FEATURE.

## What each category allows

| Question | Corrective | Adaptive | Preventive | Perfective |
| --- | --- | --- | --- | --- |
| May add features | No | No | No | Only FEATURE, and ENHANCEMENT in small ways |
| May change the public API | No | UPGRADE and MIGRATION; UPDATE depends | INTEGRATION depends | REWORK and FEATURE |
| Rollback plan | HOTFIX | UPGRADE, MIGRATION, PORTING, DEPLOYMENT | — | MODERNIZATION, REWRITE |

The per-type comparison tables are at the end of
[`types.md`](../skills/change-type/references/types.md#comparison-tables).
