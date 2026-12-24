<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Install change-type

This page installs the change-type skill into a project, so the coding agent there loads it, and checks that it is in place. It takes about a minute.

## Prerequisites

- [Bun](https://bun.sh), for `bunx`. (`npx` works the same way with Node.js.)
- `git`, which the installer uses to fetch the skill.
- [Claude Code](https://claude.com/claude-code), or another agent that reads Agent Skills.

## 1. Install into a project

Run this in the project's root folder:

```sh
bunx skills add farhnkrnapratma/change-type --skill change-type -a claude-code --copy -y
```

Output:

```text
◇  Source: https://github.com/farhnkrnapratma/change-type.git
◇  Repository cloned
◇  Found 1 skill
●  Selected 1 skill: change-type
◇  Installation Summary
│    .claude/skills
│      change-type
│    copy: Claude Code
◇  Installation complete
◆  Installed 1 skill
│    ✓ change-type (copied)
│      → ./.claude/skills/change-type
└  Done! Review skills before use; they run with full agent permissions.
```

What each part of the command does:

| Part | Meaning |
| --- | --- |
| `farhnkrnapratma/change-type` | The GitHub repository to install from. |
| `--skill change-type` | The skill to take from it. |
| `-a claude-code` | Install for Claude Code only. |
| `--copy` | Copy the files into the project, so they can be committed with it. |
| `-y` | Don't ask questions. |

The installer writes two things:

```text
.claude/skills/change-type/SKILL.md
.claude/skills/change-type/references/types.md
.claude/skills/change-type/references/antipatterns.md
skills-lock.json
```

`skills-lock.json` records which commit was installed and a hash of its files, so the update check knows what you have. Commit both, and everyone who works on the project gets the same rules.

## 2. Or install for every project

Add `-g` to install once for your user account instead of one project:

```sh
bunx skills add farhnkrnapratma/change-type --skill change-type -a claude-code --copy -y -g
```

## 3. Check that it is installed

```sh
bunx skills list
```

Output:

```text
Project Skills

change-type  .claude/skills/change-type
  Agents: Claude Code  ·  Source: farhnkrnapratma/change-type
```

For a global install, use `bunx skills list -g`.

## 4. Start a new session

Agents load skills when a session starts. Close any session that was already open in the project, and start a new one.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `bunx: command not found` | Install Bun, or use `npx skills add …` with the same arguments. |
| The clone fails | Check that `git` is installed and that you can reach github.com. |
| `bunx skills list` says `No project skills found.` | You ran it in another folder, or installed with `-g`; try `bunx skills list -g`. |
| The agent ignores the skill | Start a new session. Then name a type in your request, such as `PATCH: …`, which always matches the skill. |

## Next steps

- [Your first change](02-first-change.md)

---

[Index](../README.md) · [Next: Your first change →](02-first-change.md)
