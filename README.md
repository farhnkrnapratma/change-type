<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# change-type

An [Agent Skill](https://agentskills.io) that makes coding agents declare a **Change Type** before they touch code, then stay inside it, so a one-line fix stays a one-line fix.

[![Built with Nix](https://img.shields.io/badge/built_with-Nix-5277C3?logo=nixos&logoColor=white)](https://nixos.org) ![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)

## Example

You ask:

```text
PATCH: getUser(missingId) throws instead of returning null. Fix only that.
```

Before editing, the agent answers with a brief:

```text
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CHANGE TYPE : PATCH
SCOPE       : src/user.js, getUser only
FORBIDDEN   : signature changes, refactoring, other files
RISK LEVEL  : LOW
SUCCESS     : getUser(missingId) returns null; existing tests pass unchanged
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

If the fix turns out to need more than that, the agent stops and asks you first.

## Quick start

In your project's root folder:

```sh
bunx skills add farhnkrnapratma/change-type --skill change-type -a claude-code --copy -y
bunx skills list    # change-type  .claude/skills/change-type
```

Start a new agent session, and begin your next request with a type, such as `BUG-FIX:` or `REFACTOR:`.

## Features

- **Twenty Change Types** in four categories, from PATCH and BUG-FIX to MIGRATION, REFACTOR, FEATURE and REWRITE.
- **A brief before every change**: type, scope, forbidden changes, risk level and a measurable success check.
- **Stops instead of guessing**: a scope alert offers to widen, narrow or split the work.
- **Rollback plans** are required for HIGH and VERY HIGH risk changes.
- **Risk only goes up**: the agent raises the default risk when data, security or production is involved, never lowers it.
- **Small and plain**: three Markdown files; the agent loads only the type it needs.

## Documentation

The [documentation index](docs/README.md) lists every page:

- [Getting started](docs/README.md#getting-started): install, then make a first change.
- [Guides](docs/README.md#guides): ask for a change, handle a scope alert, update or remove the skill.
- [Reference](docs/README.md#reference): every Change Type, the brief and the scope alert.
- [Explanation](docs/README.md#explanation): why declaring a Change Type works.

## Contributing, security and license

- Contributing: see [CONTRIBUTING.md](CONTRIBUTING.md).
- Code of conduct: everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- Security: report problems privately as described in [SECURITY.md](SECURITY.md).
- License: dual-licensed under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), at your option.
