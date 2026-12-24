<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# FAQ and troubleshooting

## The agent doesn't show a brief

- Check that the skill is installed: `.claude/skills/change-type/SKILL.md`
  should exist in the project, or in your global skills folder if you used `-g`.
- Start a new session after installing; skills are loaded when a session starts.
- Name the type in your request (`PATCH: …`). That always matches the skill.

## The brief picked the wrong type

Say so in your next message, for example "This is a BUG-FIX, not a PATCH: the
cause is in two modules." The agent re-issues the brief and works from it.

## Can I change the type halfway?

Yes. Either pick option A in a scope alert, or tell the agent the new type.
It shows a new brief before continuing.

## A request covers several types

Split it into tasks, one type each, and do them in order (for example a
BUG-FIX first, then a REFACTOR). Mixing types in one change is the main cause of
scope creep.

## Does it slow small changes down?

The brief is a few lines. For small changes it mostly prevents the agent from
"improving" code you didn't ask about.

## Which risk level is right?

Each type has a default ([Change types](02-change-types.md)). Raise it when the
change touches data, security, money or production; the agent then needs a
rollback plan.

## Removing the skill

Delete the `change-type` folder from your skills folder
(`.claude/skills/change-type/` in a project).

## More detail

- [`SKILL.md`](../skills/change-type/SKILL.md): the workflow the agent follows.
- [`references/types.md`](../skills/change-type/references/types.md): the
  contract for every type.
- [`references/antipatterns.md`](../skills/change-type/references/antipatterns.md):
  common agent mistakes and a pre-execution checklist.
