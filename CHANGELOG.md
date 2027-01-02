# Changelog

All notable changes are listed here, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow [SemVer 2.0.0](https://semver.org/spec/v2.0.0.html), and each release moves one step through `X.Y.Z-alpha.YYYYMMDD.N`, `-beta.YYYYMMDD.N`, `-rc.YYYYMMDD.N` and `X.Y.Z`, where `YYYYMMDD` is the tag's day (Asia/Jakarta) and `N` starts at 1 each day.

## [Unreleased]

## [0.1.0-alpha.20270104.1] - 2027-01-04

First release: an Agent Skill that makes a coding agent declare a Change Type before it touches code, then keeps the work inside that type.

### Added

- Twenty Change Types in four categories (Corrective, Adaptive, Preventive, Perfective), from PATCH and BUG-FIX to MIGRATION, REFACTOR, FEATURE and REWRITE, each with a default risk level.
- A brief before every change: type, scope, forbidden changes, risk level and a measurable success check. HIGH and VERY HIGH changes must also say how to roll back.
- A scope alert when the work outgrows the declared type: the agent stops and offers to widen the type, limit the change, or split the extra work into a separate task.
- Risk only goes up: when in doubt, the agent raises the risk level rather than lowers it.
- Per-type references that the agent loads only for the type it needs, so `SKILL.md` stays short.
- Install and update with `bunx skills add farhnkrnapratma/change-type`.
- Documentation: a first change, guides for asking for a change, handling a scope alert, and updating or removing the skill, a reference for every type, the brief and the scope alert, and why declaring a type works.
