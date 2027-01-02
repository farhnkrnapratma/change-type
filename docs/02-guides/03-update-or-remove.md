<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Update or remove the skill

This guide checks whether a newer version of change-type is available, updates it, and removes it. All commands run in the project's root folder.

## Prerequisites

- change-type installed with `bunx skills add` ([Install change-type](../01-getting-started/01-install.md)).

## Check for updates

```sh
bunx skills check
```

Output:

```text
Checking for skill updates…

Updating for: Claude Code
Checking 1 skill(s)…

Fetching 1 source…
✓ All project skills are up to date
```

The check compares the commit and hash in `skills-lock.json` with the repository. It changes nothing.

## Update

```sh
bunx skills update -p -y
```

Output when there is nothing new:

```text
Updating for: Claude Code
Checking 1 skill(s)…

Fetching 1 source…
✓ All project skills are up to date
```

| Option | Meaning |
| --- | --- |
| `-p` | Update project skills only. Use `-g` for skills installed with `-g`. |
| `-y` | Don't ask which scope to update. |

When there is a new version, the files in `.claude/skills/change-type/` and `skills-lock.json` change. Review the diff and commit both. Start a new agent session to load the new rules.

Running the `bunx skills add …` command from the install page again also updates the skill.

## Remove

```sh
bunx skills remove change-type -y
```

Output:

```text
◇  Found 1 installed skill
◇  Removal process complete
◆  Removed 1 skill
└  Done!
```

Check that it is gone:

```sh
bunx skills list
```

Output:

```text
No project skills found.
Try listing global skills with -g
```

For a global install, add `-g` to both commands. Commit the removal, and start a new session.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `bunx skills check` reports local changes | Someone edited the copied files. Commit those edits on purpose, or update to replace them. |
| The agent still uses the old rules after an update | Start a new session; skills load at session start. |
| `remove` finds no skill | It was installed globally: run `bunx skills remove change-type -g -y`. |

## Next steps

- [Change Types](../03-reference/01-change-types.md)

---

[← Previous: Handle a scope alert](02-handle-a-scope-alert.md) · [Index](../README.md) · [Next: Change Types →](../03-reference/01-change-types.md)
