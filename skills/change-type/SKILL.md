---
name: change-type
description: >-
  Declares an explicit Change Type before any code change, then holds the work
  to that type's scope, forbidden changes, risk level, and success criteria.
  Covers PATCH, BUG-FIX, HOTFIX, ROLLBACK, UPDATE, UPGRADE, MIGRATION, PORTING,
  DEPLOYMENT, RELEASE, MAINTENANCE, HARDENING, INTEGRATION, REFACTOR,
  ENHANCEMENT, OPTIMIZATION, REWORK, FEATURE, MODERNIZATION, and REWRITE. Use
  when the user names one of these types, or asks to fix a bug, add a feature,
  refactor, migrate, update, upgrade, deploy, release, or maintain code. Keeps
  changes in scope and prevents over-engineering.
license: MIT OR Apache-2.0
---

<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Change Type Framework

Every coding request starts by declaring a **Change Type**. It is an
operating contract between the user and the agent: what may change, what must
not, and how success is proven.

## Workflow

1. **Identify the Change Type** from the request. If it is ambiguous, ask
   before starting.
2. **Read only that type's section** in
   [references/types.md](references/types.md).
3. **Show a Change Brief** at the start of the response.
4. **Execute** within the declared boundaries.
5. **Verify** against the success criteria before handing off.

## Change Brief

Show this before executing:

```text
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CHANGE TYPE : <TYPE>
SCOPE       : <files, modules, or components that may change>
FORBIDDEN   : <what must not be touched>
RISK LEVEL  : LOW | LOW-MEDIUM | MEDIUM | MEDIUM-HIGH | HIGH | VERY HIGH
SUCCESS     : <measurable success criteria>
ROLLBACK    : <how to revert; required for HIGH and VERY HIGH>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Risk Levels

| Change Type   | Category   | Default risk | Why                                          |
| :------------ | :--------- | :----------- | :------------------------------------------- |
| PATCH         | Corrective | LOW          | Minimal, isolated change                     |
| BUG-FIX       | Corrective | LOW-MEDIUM   | May span several files for complex bugs      |
| HOTFIX        | Corrective | MEDIUM       | Speed first; temporary fixes may remain      |
| ROLLBACK      | Corrective | HIGH         | State reversion; data integrity is critical  |
| UPDATE        | Adaptive   | LOW-MEDIUM   | Dependency bump; breaking changes possible   |
| RELEASE       | Adaptive   | MEDIUM       | Versioning and packaging, no code changes    |
| DEPLOYMENT    | Adaptive   | MEDIUM-HIGH  | Environment change; rollback must be ready   |
| UPGRADE       | Adaptive   | HIGH         | Major version; large breaking changes likely |
| MIGRATION     | Adaptive   | HIGH         | Data and architecture; rollback required     |
| PORTING       | Adaptive   | HIGH         | Platform-specific paths; broad test coverage |
| MAINTENANCE   | Preventive | LOW          | Routine cleanup; behavior unchanged          |
| HARDENING     | Preventive | MEDIUM       | Security change; false-positive risk         |
| INTEGRATION   | Preventive | MEDIUM-HIGH  | Multiple components; contracts are critical  |
| REFACTOR      | Preventive | HIGH         | Broad structural change; behavior risk       |
| ENHANCEMENT   | Perfective | MEDIUM       | Changes an existing feature; regressions     |
| OPTIMIZATION  | Perfective | MEDIUM       | Performance change; correctness must hold    |
| REWORK        | Perfective | MEDIUM-HIGH  | Re-implementation; scope creep risk          |
| FEATURE       | Perfective | MEDIUM-HIGH  | New code; needs system integration           |
| MODERNIZATION | Perfective | HIGH         | Broad stack change; behavior must hold       |
| REWRITE       | Perfective | VERY HIGH    | New code from scratch; parity is critical    |

When in doubt, raise the risk level rather than lower it.

## Escalation

**Stop and report to the user before continuing** when:

- The required change goes beyond the declared scope.
- You find another bug outside the target area. Note it; do not fix it.
- The actual risk is higher than declared.
- Two constraints conflict.

Use this format:

```text
⚠️  SCOPE ALERT
To finish [task], I need to touch [area outside scope].
Options:
  A) Change the Change Type to [TYPE]
  B) Limit the change to [narrower area], with trade-off [X]
  C) Split [extra area] into a separate task
Pick an option or give new direction.
```

## References

- [references/types.md](references/types.md): constraints, forbidden
  changes, success criteria, and expected output for every Change Type, plus
  comparison tables.
- [references/antipatterns.md](references/antipatterns.md): common agent
  mistakes and a pre-execution checklist.
