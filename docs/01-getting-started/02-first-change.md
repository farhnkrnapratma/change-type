<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Your first change

This page walks through one small change with the skill: you ask for a fix, the agent shows a brief, you check it, and the agent works inside it. It takes five minutes.

## Prerequisites

- change-type installed in the project ([Install change-type](01-install.md)).
- A new agent session in that project.
- A small bug to fix. The example uses a function `getUser` in `src/user.js` that throws when the user does not exist.

## 1. Ask for the change

Start your request with the Change Type when you know it:

```text
PATCH: getUser(missingId) throws instead of returning null. Fix only that.
```

`PATCH` means: fix one known defect with the smallest possible change. If you leave the type out, the agent picks one from words such as "fix", "refactor" or "migrate", and asks when it is not sure.

## 2. Read the brief

Before it edits anything, the agent answers with a brief like this:

```text
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CHANGE TYPE : PATCH
SCOPE       : src/user.js, getUser only
FORBIDDEN   : signature changes, refactoring, other files
RISK LEVEL  : LOW
SUCCESS     : getUser(missingId) returns null; existing tests pass unchanged
ROLLBACK    : not required (LOW)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Check each line:

- **CHANGE TYPE**: is it the kind of change you meant?
- **SCOPE**: only the files it should touch?
- **FORBIDDEN**: anything else you want left alone?
- **RISK LEVEL**: as risky as you think, or riskier?
- **SUCCESS**: something you can check, such as a test?

## 3. Correct it if needed

If a line is wrong, say so in your next message:

```text
Also add a regression test in tests/user.test.js; that file is in scope.
```

The agent shows the corrected brief and works from it.

## 4. Let it work, then check the result

The agent makes the change, then checks it against the SUCCESS line. A PATCH ends with a short cause of the bug, the files it changed with a reason for each, and why the fix is minimal.

If the agent finds that the fix needs more than the brief allows, for example a change in another module, it stops and asks with a scope alert instead of going on. [Handle a scope alert](../02-guides/02-handle-a-scope-alert.md) explains the choices.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| No brief appears | Start a new session, and begin the request with a type, such as `PATCH:`. Check the install with `bunx skills list`. |
| The brief has the wrong type | Say which type it is and why, for example "This is a BUG-FIX: the cause is in two modules." |
| The scope is too wide | Name the files you want, and say everything else is forbidden. |

## Next steps

- [Ask for a change](../02-guides/01-ask-for-a-change.md): naming types, scopes and success criteria well.
- [Change Types](../03-reference/01-change-types.md): all twenty types.

---

[← Previous: Install change-type](01-install.md) · [Index](../README.md) · [Next: Ask for a change →](../02-guides/01-ask-for-a-change.md)
