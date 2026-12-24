<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Ask for a change

This guide shows how to word a request so the agent picks the right Change Type, keeps a tight scope, and proves the result. Use it for any change, from a one-line fix to a migration.

## Prerequisites

- change-type installed, and a new agent session ([Install change-type](../01-getting-started/01-install.md)).

## 1. Pick the type

If you know the type, put it first, followed by a colon:

```text
BUG-FIX: orders placed after midnight UTC get yesterday's date. The cause is somewhere in src/orders.
```

```text
UPGRADE: move the app from Svelte 4 to Svelte 5. Keep behaviour the same.
```

Not sure which type? Use the questions below, or the full table in [Change Types](../03-reference/01-change-types.md#choosing-between-similar-types).

| Question | Type |
| --- | --- |
| Is something broken? One spot | PATCH |
| Is something broken? Several files, or it needs a test harness | BUG-FIX |
| Is something broken? In production, right now | HOTFIX |
| Do you need to undo a change that went out? | ROLLBACK |
| Are you changing dependency versions? Compatible versions | UPDATE |
| Are you changing dependency versions? A new major version | UPGRADE |
| Are you moving to a different technology? | MIGRATION |
| Should the code work the same, but be better inside? | REFACTOR |
| Should it work the same, but faster? | OPTIMIZATION |
| Should users be able to do something new? | FEATURE |
| Should an existing feature work better? | ENHANCEMENT |

If you leave the type out, the agent picks it from your words, such as "fix", "refactor", "migrate" or "deploy". When the request could be two types, it asks before starting.

## 2. Say what is in scope and what is not

The more exact the scope, the less the agent wanders. Name files, functions or folders, and anything that must not change:

```text
REFACTOR: split src/report.ts into one file per report type.
Only src/report*.ts may change. The exported functions and their signatures stay the same.
```

The agent turns this into the SCOPE and FORBIDDEN lines of the brief.

## 3. Say how success is proven

Give a check the agent can run or show:

```text
OPTIMIZATION: make GET /search faster.
Success: the benchmark in bench/search.ts goes from about 180 ms to under 100 ms, and the results are identical.
```

Without one, the agent proposes a check from the type's defaults, such as "existing tests pass" for a REFACTOR.

## 4. Review the brief before it starts

The agent answers with a brief. For the REFACTOR above it looks like this:

```text
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CHANGE TYPE : REFACTOR
SCOPE       : src/report*.ts
FORBIDDEN   : exported names and signatures, behaviour, other files
RISK LEVEL  : HIGH
SUCCESS     : the existing test suite passes without test changes
ROLLBACK    : revert the commit; no data or API is affected
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

HIGH and VERY HIGH changes always carry a ROLLBACK line. If anything is off, correct it in your next message; the agent works from the corrected brief. [The brief and the scope alert](../03-reference/02-brief-and-alert.md) explains every field.

## 5. One type per request

A request that mixes types ("fix this bug and tidy up the module") is the most common cause of a change growing out of control. Split it, and run the pieces in order:

```text
BUG-FIX: the total ignores discounts. Fix only that.
```

Then, once it is merged:

```text
REFACTOR: simplify the total calculation in src/cart.ts. Behaviour stays the same.
```

## Recipes

| You want | Ask |
| --- | --- |
| The smallest possible fix | `PATCH: … Fix only that.` |
| A fix with a regression test | `BUG-FIX: … Add a test that fails before the fix.` |
| A risky change, safely | `MIGRATION: … Include the rollback plan in the brief.` |
| Security work | `HARDENING: … Don't change behaviour for valid input.` |
| Docs and tidying only | `MAINTENANCE: … No behaviour changes.` |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The agent picked the wrong type | Say which type and why: "This is an UPGRADE, not an UPDATE: it is a major version." It shows a new brief. |
| The scope is wider than you wanted | Narrow it in your reply: "Only src/cart.ts. Everything else is forbidden." |
| The risk level looks too low | Say so. The agent raises the level, and for HIGH adds a rollback plan. |
| The agent edited a test to make it pass | Not allowed without your decision. Ask it to restore the test and explain the failure. |

## Next steps

- [Handle a scope alert](02-handle-a-scope-alert.md)
- [Change Types](../03-reference/01-change-types.md)

---

[← Previous: Your first change](../01-getting-started/02-first-change.md) · [Index](../README.md) · [Next: Handle a scope alert →](02-handle-a-scope-alert.md)
