<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Handle a scope alert

When the work needs more than the brief allows, the agent stops and asks you how to go on. This guide explains the alert and how to choose an answer.

## Prerequisites

- A change in progress with a brief ([Ask for a change](01-ask-for-a-change.md)).

## When the agent stops

The agent stops and shows a scope alert when:

- the change needs a file or component outside the SCOPE;
- it finds another bug outside the target area (it reports the bug and does not fix it);
- the real risk is higher than the brief's RISK LEVEL;
- two constraints conflict, for example "don't change the API" and a fix that needs an API change.

## 1. Read the alert

```text
⚠️  SCOPE ALERT
To finish the fix, I need to touch src/auth/session.ts (outside scope).
Options:
  A) Change the Change Type to REFACTOR
  B) Limit the change to src/users, with trade-off: the session bug remains
  C) Split src/auth into a separate task
Pick an option or give new direction.
```

The first line says what is needed and where. The options are always the same three kinds:

| Option | Means | Pick it when |
| --- | --- | --- |
| A) Change the Change Type | Widen the contract to a type that allows the extra work. The agent shows a new brief first. | The extra work is really part of this task. |
| B) Limit the change | Stay inside the scope and accept the trade-off it names. | The trade-off is acceptable for now. |
| C) Split | Finish this task as briefed, and do the extra part as a separate task with its own type. | The extra work is real but separate. This is usually the safest choice. |

## 2. Answer

Reply with the letter:

```text
C
```

Or give new direction in your own words:

```text
B, and write the session bug up as a TODO in the PR description.
```

The agent goes on from your answer. With option A it shows a new brief before touching anything outside the old scope.

## 3. Pick up split work later

For option C, start the second task as a new request with its own type:

```text
BUG-FIX: sessions are not invalidated when a user is deleted. Scope: src/auth/session.ts.
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The agent changed files outside the scope without asking | Point to the brief and ask it to undo those changes. Then answer as if it had shown an alert. |
| Alerts come too often | The scope was too narrow for the task. Restate the request with a wider scope or a bigger type. |
| The agent fixed an unrelated bug it found | Ask it to undo that change and report the bug instead; that is what the skill requires. |

## Next steps

- [The brief and the scope alert](../03-reference/02-brief-and-alert.md)
- [Update or remove the skill](03-update-or-remove.md)

---

[← Previous: Ask for a change](01-ask-for-a-change.md) · [Index](../README.md) · [Next: Update or remove the skill →](03-update-or-remove.md)
