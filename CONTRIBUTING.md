<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Contributing to change-type

Everyone taking part in this project follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## Setup

You need [Bun](https://bun.sh) and, optionally, [Nix](https://nixos.org) for the formatter.

```sh
bun install    # commitlint and the git hooks
```

## Layout

```text
skills/change-type/SKILL.md     the skill: the brief and the rules for each Change Type
skills/change-type/references/  the per-type references the skill loads on demand
```

Keep `SKILL.md` short and move detail into `references/`. A change to a Change Type's scope, forbidden changes or success criteria should say why in the commit body.

## Check

```sh
nix fmt          # format
nix flake check  # formatting check
```

## Submitting changes

- Branch from `develop` as `feature/<name>` or `bugfix/<name>`. The repository uses [git-flow-next](https://git-flow.sh/), and `main` only receives releases and hotfixes.
- Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org) format and sign them off with `git commit -s`. The `commit-msg` hook checks both.
- Keep `nix flake check` passing.

## Reporting security issues

Do not open a public issue for a vulnerability. See [SECURITY.md](SECURITY.md).
