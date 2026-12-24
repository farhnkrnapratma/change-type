<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Usage

## Install

In a project, for Claude Code:

```sh
bunx skills add farhnkrnapratma/change-type --skill change-type -a claude-code --copy -y
```

For every project on your machine, add `-g`:

```sh
bunx skills add farhnkrnapratma/change-type --skill change-type -a claude-code --copy -y -g
```

The skill is copied to `.claude/skills/change-type/` (or the global skills
folder with `-g`). Run the same command again to update it.

## Asking for a change

Name the type at the start of your request when you know it:

```text
PATCH: getUser(missingId) throws instead of returning null. Fix only that.
```

```text
UPGRADE: move the app from Svelte 4 to Svelte 5. Keep behaviour the same.
```

If you don't name one, the agent picks the type from the request, such as
"fix", "refactor", "migrate" or "deploy". When the request could be two
types, it asks first.

## Reading the brief

Before editing, the agent shows:

```text
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CHANGE TYPE : BUG-FIX
SCOPE       : src/users/*.ts, tests/users.test.ts
FORBIDDEN   : public API changes, schema changes, other modules
RISK LEVEL  : LOW-MEDIUM
SUCCESS     : the new regression test passes; existing tests pass
ROLLBACK    : (required for HIGH and VERY HIGH)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

| Field | Meaning | What to check |
| --- | --- | --- |
| CHANGE TYPE | The contract the agent follows | Is it the type you meant? |
| SCOPE | Files or components it may change | Too wide? Narrow it before it starts |
| FORBIDDEN | What it must not touch | Add anything you care about |
| RISK LEVEL | The expected risk | Lower than you think? Say so |
| SUCCESS | How it will prove the work is done | Measurable, such as a test that passes |
| ROLLBACK | How to undo it | Required for HIGH and VERY HIGH |

Correct the brief in your next message if anything is off; the agent works
from the corrected version.

## When the agent stops

If the work needs to go beyond the brief, the agent stops and shows a scope
alert:

```text
⚠️  SCOPE ALERT
To finish the fix, I need to touch src/auth/session.ts (outside scope).
Options:
  A) Change the Change Type to REFACTOR
  B) Limit the change to src/users, with trade-off: the session bug remains
  C) Split src/auth into a separate task
Pick an option or give new direction.
```

Reply with the letter, or with new instructions. It also stops when it finds an
unrelated bug (it reports it rather than fixing it), when the real risk is
higher than declared, or when two constraints conflict.

## Tips

- One type per task. If a request mixes a fix and a feature, split it.
- Ask for the type explicitly on risky work (MIGRATION, REWRITE) so the
  rollback plan is part of the brief.
- The agent should not edit tests just to make them pass. If a test is wrong,
  that needs its own decision.
