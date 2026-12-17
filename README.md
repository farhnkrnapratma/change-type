<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# change-type

[![Conventional Commits](https://img.shields.io/badge/Conventional_Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org) [![Built with Nix](https://img.shields.io/badge/built_with-Nix-5277C3?logo=nixos&logoColor=white)](https://nixos.org) ![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)

An [Agent Skill](https://agentskills.io) that makes coding agents declare a
**Change Type** before they touch code, then stay inside it.

Before editing, the agent shows a short brief:

```
CHANGE TYPE : PATCH
SCOPE       : user.js, getUser only
FORBIDDEN   : signature changes, refactoring, other files
RISK LEVEL  : LOW
SUCCESS     : getUser(missingId) no longer throws
```

If the work starts to grow beyond that scope, the agent stops and asks you
first.

## Change Types

| Category   | Types                                                              |
| ---------- | ------------------------------------------------------------------ |
| Corrective | PATCH, BUG-FIX, HOTFIX, ROLLBACK                                   |
| Adaptive   | UPDATE, UPGRADE, MIGRATION, PORTING, DEPLOYMENT, RELEASE           |
| Preventive | MAINTENANCE, HARDENING, INTEGRATION, REFACTOR                      |
| Perfective | ENHANCEMENT, OPTIMIZATION, REWORK, FEATURE, MODERNIZATION, REWRITE |

## Install

```sh
bunx skills add farhnkrnapratma/change-type --skill change-type -a claude-code --copy -y
```

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), at
your option.
