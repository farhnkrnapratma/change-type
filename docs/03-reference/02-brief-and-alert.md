<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# The brief and the scope alert

This page describes the two things the agent shows you: the Change Brief before it starts, and the scope alert when it must stop. It also lists the risk levels and the workflow the agent follows.

## Prerequisites

- change-type installed ([Install change-type](../01-getting-started/01-install.md)).
- The Change Types and their risk levels ([Change Types](01-change-types.md)).

## Workflow

For every coding request, the agent:

1. identifies the Change Type from the request, and asks when it is ambiguous;
2. reads only that type's section of [`references/types.md`](../../skills/change-type/references/types.md);
3. shows a Change Brief at the start of its answer;
4. works within the brief;
5. checks the result against the SUCCESS line before handing it back.

## The Change Brief

```text
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CHANGE TYPE : BUG-FIX
SCOPE       : src/users/*.ts, tests/users.test.ts
FORBIDDEN   : public API changes, schema changes, other modules
RISK LEVEL  : LOW-MEDIUM
SUCCESS     : the new regression test passes; existing tests pass
ROLLBACK    : revert the commit
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

| Field | Required | Contents | What to check |
| --- | --- | --- | --- |
| CHANGE TYPE | Always | One of the [twenty types](01-change-types.md). | Is it the kind of change you meant? |
| SCOPE | Always | Files, modules or components that may change. | Too wide? Narrow it before it starts. |
| FORBIDDEN | Always | What must not be touched: the type's forbidden changes plus anything from your request. | Add anything you care about. |
| RISK LEVEL | Always | One of the levels below. | Lower than you think? Say so. |
| SUCCESS | Always | A measurable check, such as a test that passes or a benchmark target. | Can you check it yourself? |
| ROLLBACK | HIGH and VERY HIGH | How to undo the change. | Would it really work, for data as well as code? |

To change the brief, say what is wrong in your next message. The agent shows a corrected brief and works from it.

## Risk levels

| Level | Default for | Rollback plan |
| --- | --- | --- |
| LOW | PATCH, MAINTENANCE | Not required |
| LOW-MEDIUM | BUG-FIX, UPDATE | Not required (UPDATE: depends on the change) |
| MEDIUM | HOTFIX, RELEASE, HARDENING, ENHANCEMENT, OPTIMIZATION | Not required (HOTFIX: required; RELEASE: depends) |
| MEDIUM-HIGH | DEPLOYMENT, INTEGRATION, REWORK, FEATURE | Not required (DEPLOYMENT: required) |
| HIGH | ROLLBACK, UPGRADE, MIGRATION, PORTING, REFACTOR, MODERNIZATION | Required |
| VERY HIGH | REWRITE | Required |

The default is a starting point. The agent raises it when the change touches data, security, money or production, and never lowers it on its own.

## The scope alert

The agent stops and reports to you before going on when:

- the change goes beyond the declared scope;
- it finds another bug outside the target area (it notes it and does not fix it);
- the actual risk is higher than declared;
- two constraints conflict.

```text
⚠️  SCOPE ALERT
To finish [task], I need to touch [area outside scope].
Options:
  A) Change the Change Type to [TYPE]
  B) Limit the change to [narrower area], with trade-off [X]
  C) Split [extra area] into a separate task
Pick an option or give new direction.
```

| Option | Effect |
| --- | --- |
| A | The agent switches to the named type and shows a new brief before going on. |
| B | The agent stays inside a narrower area and accepts the named trade-off. |
| C | The agent finishes the current brief; the extra area becomes a new task with its own type. |

You can also answer with new instructions instead of a letter. [Handle a scope alert](../02-guides/02-handle-a-scope-alert.md) shows how to choose.

## Pre-execution checklist

Before it starts, the agent checks that:

- the Change Type is explicit;
- the scope is defined;
- forbidden changes are known;
- the risk level is set;
- a rollback plan exists for HIGH and VERY HIGH risk;
- the success criteria are clear and measurable.

## See also

- [Change Types](01-change-types.md)
- [`SKILL.md`](../../skills/change-type/SKILL.md), the source of this page.

---

[← Previous: Change Types](01-change-types.md) · [Index](../README.md) · [Next: Why declare a Change Type →](../04-explanation/01-why-change-types.md)
