<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Why declare a Change Type

This page explains the problem change-type solves, why a short brief is enough to solve it, and where the twenty types come from.

## Prerequisites

- None to read this page. It helps to have seen one Change Brief first ([Your first change](../01-getting-started/02-first-change.md)).

## The problem: changes that grow

Ask a coding agent to fix one bug, and it may also rename a few variables, reformat the file, "improve" a function nearby and add a helper for later. Each step looks helpful. Together they make a diff that is hard to review, mixes risky and safe changes, and can break things you never asked it to touch.

The skill's [anti-patterns](../../skills/change-type/references/antipatterns.md) name the usual ways this happens:

| Anti-pattern | What goes wrong |
| --- | --- |
| Scope creep | The change spreads to code outside the request. |
| Implicit type assumption | The agent guesses what kind of change you wanted. |
| Risk underestimation | A risky change is treated as a small one, with no way back. |
| Mixing Change Types | A fix, a refactor and a feature end up in one diff. |
| Ignoring forbidden changes | Things you wanted left alone are changed anyway. |
| Editing tests to pass | The test is changed instead of the code. |
| Missing rollback plan | A high-risk change has no way to undo it. |
| Premature optimization | Code is made "faster" without proof that it was slow. |

## The fix: a contract before the work

A Change Type is a short contract between you and the agent: what may change, what must not, how risky it is, and how success is proven. The agent writes it down as a brief before it edits anything, so you can correct it while that is still cheap. During the work, the brief is the measure: anything outside it means stopping to ask.

This works because each type already carries sensible limits. Saying `REFACTOR` tells the agent that behaviour must stay the same, tests must pass unchanged and bugs found on the way are reported, not fixed, without you having to spell all of that out.

## Why stopping is better than guessing

When the work does need more, the agent doesn't decide for you. A [scope alert](../03-reference/02-brief-and-alert.md#the-scope-alert) offers three ways on: widen the contract, accept a trade-off, or split the work. Splitting is often the best: two small changes of one type each are easier to review, test and undo than one mixed change.

## Where the types come from

The four categories come from ISO/IEC 14764, the standard for software maintenance:

- **Corrective**: fix defects.
- **Adaptive**: keep the software working in a changing environment.
- **Preventive**: reduce the risk of future problems.
- **Perfective**: improve quality, features or performance.

The twenty types split those categories into the kinds of change people actually ask for, such as PATCH versus HOTFIX, or UPDATE versus UPGRADE, because those differ in how much may change and how much can go wrong.

## Why the risk only goes up

Each type has a default risk level. The agent may raise it, for example when a small fix touches payment code, but never lowers it on its own. Overestimating risk costs a rollback plan you didn't need; underestimating it can cost data or an outage.

## Next steps

- [Change Types](../03-reference/01-change-types.md)
- [Ask for a change](../02-guides/01-ask-for-a-change.md)

---

[← Previous: The brief and the scope alert](../03-reference/02-brief-and-alert.md) · [Index](../README.md)
