<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Documentation

change-type is an Agent Skill that makes a coding agent declare what kind of change it is about to make, and then stay inside that change. These pages show how to install it, use it day to day, and look up every Change Type.

Commands were run with the [`skills`](https://www.npmjs.com/package/skills) CLI through `bunx`; spinner lines are left out of the output. The agent's briefs and alerts are examples: the agent fills the fields from your request.

## Getting started

| Page | Use this when |
| --- | --- |
| [Install change-type](01-getting-started/01-install.md) | You want the skill in a project, or in every project. |
| [Your first change](01-getting-started/02-first-change.md) | You've installed it and want to see a brief once. |

## Guides

| Page | Use this when |
| --- | --- |
| [Ask for a change](02-guides/01-ask-for-a-change.md) | You want the right Change Type, a tight scope, and a brief you agree with. |
| [Handle a scope alert](02-guides/02-handle-a-scope-alert.md) | The agent stopped and asked how to go on. |
| [Update or remove the skill](02-guides/03-update-or-remove.md) | You want the newest rules, or to take the skill out. |

## Reference

| Page | Use this when |
| --- | --- |
| [Change Types](03-reference/01-change-types.md) | You want the goal, risk and limits of a type, or to choose between similar ones. |
| [The brief and the scope alert](03-reference/02-brief-and-alert.md) | You want the meaning of each field, each risk level, and when the agent must stop. |

## Explanation

| Page | Use this when |
| --- | --- |
| [Why declare a Change Type](04-explanation/01-why-change-types.md) | You want to know what problem the skill solves and where the types come from. |

## Source files

The skill itself is three files. The agent reads them; you rarely need to:

- [`SKILL.md`](../skills/change-type/SKILL.md): the workflow, the brief, the risk table and the scope alert.
- [`references/types.md`](../skills/change-type/references/types.md): the full contract of each type.
- [`references/antipatterns.md`](../skills/change-type/references/antipatterns.md): common agent mistakes and a checklist.
