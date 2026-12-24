<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# change-type

[![Conventional Commits](https://img.shields.io/badge/Conventional_Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org) [![Built with Nix](https://img.shields.io/badge/built_with-Nix-5277C3?logo=nixos&logoColor=white)](https://nixos.org) ![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)

An [Agent Skill](https://agentskills.io) that makes coding agents declare a
**Change Type** before they touch code, then stay inside it.

The agent shows a short brief (type, scope, forbidden changes, risk, success criteria) before editing, and asks before the work grows beyond it. It covers twenty types, from PATCH and BUG-FIX to MIGRATION, REFACTOR and FEATURE.

## Install

```sh
bunx skills add farhnkrnapratma/change-type --skill change-type -a claude-code --copy -y
```

## Documentation

- [How it works](docs/01-how-it-works.md)
- [Change types](docs/02-change-types.md): all twenty, and how to choose
- [Usage](docs/03-usage.md): install, ask, read the brief, answer a scope alert
- [FAQ and troubleshooting](docs/04-faq.md)

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), at
your option.
