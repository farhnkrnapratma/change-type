<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Contributing to change-type

## Setup

You need [Bun](https://bun.sh) and, optionally, [Nix](https://nixos.org) for the formatter.

```sh
bun install    # commitlint and the git hooks (commit-msg, and pre-push for release tags)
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

## Releasing

Versions follow ZeroVer: the major number is always 0, so there is never a `1.0.0`. Each cycle goes `0.y.z-alpha.N` → `-beta.N` → `-rc.N` → `0.y.z`, and each release moves exactly one step. A release tag must fall on a later calendar day (Asia/Jakarta) than the previous one, unless it is a hotfix: the tag message starts with `hotfix:` and the commit comes from a `hotfix/*` branch.

1. On a `release/X.Y.Z` branch, move the `## [Unreleased]` entries of `CHANGELOG.md` under `## [X.Y.Z] - YYYY-MM-DD`, dated the day you tag. Merge it into `main`.
2. Create the signed tag and check it: `git tag -s vX.Y.Z -m "chore(release): X.Y.Z"`, then `bun scripts/release-gate.ts vX.Y.Z --notes notes.md`. The repository has no CI, so the `pre-push` hook runs the same check on every `v*` tag you push, and refuses the push if it fails.
3. Push the tag (`git push origin vX.Y.Z`) and create the GitHub release from that changelog section: `gh release create vX.Y.Z --verify-tag --notes-file notes.md`, adding `--prerelease` for a version with a `-`.

`bun test scripts/` runs the gate's tests.

## Submitting changes

- Branch from `develop` as `feature/<name>` or `bugfix/<name>`. The repository uses [git-flow-next](https://git-flow.sh/), and `main` only receives releases and hotfixes.
- Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org) format and sign them off with `git commit -s`. The `commit-msg` hook checks both.
- Keep `nix flake check` passing.

## Reporting security issues

Do not open a public issue for a vulnerability. See [SECURITY.md](SECURITY.md).
