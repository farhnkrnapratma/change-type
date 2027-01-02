<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Anti-Patterns

Most coding-agent failures follow one of the patterns below. Use this file as
a checklist before and during execution.

## Contents

- [AP-01: Scope creep](#ap-01-scope-creep)
- [AP-02: Implicit type assumption](#ap-02-implicit-type-assumption)
- [AP-03: Risk underestimation](#ap-03-risk-underestimation)
- [AP-04: Mixing Change Types](#ap-04-mixing-change-types)
- [AP-05: Ignoring forbidden changes](#ap-05-ignoring-forbidden-changes)
- [AP-06: Editing tests to pass](#ap-06-editing-tests-to-pass)
- [AP-07: Missing rollback plan](#ap-07-missing-rollback-plan)
- [AP-08: Premature optimization](#ap-08-premature-optimization)
- [Pre-execution checklist](#pre-execution-checklist)

---

## AP-01: Scope creep

The most common failure.

**Symptom:** the agent gets a PATCH and refactors the whole file.

```text
User:  "Fix the null pointer in getUser()"
Agent: Fixes the NPE, and also renames variables, extracts a helper,
       replaces the loop with a stream, and adds logging.
```

**Prevention:**

- Read the Change Type before executing.
- Ask: "Was this change requested, or is it a habit?"
- If you find bad code outside the scope, **note** it; do not **fix** it.

---

## AP-02: Implicit type assumption

**Symptom:** the user writes "fix this bug" and the agent decides the scope on
its own.

```text
User:  "fix this bug"
Agent: (assumes FEATURE because the bug needs a redesign)
       Rewrites the module and adds a new abstraction.
```

**Prevention:**

- If the Change Type is not explicit, **ask** before starting.
- For example: "Is this a PATCH (minimal fix) or a BUG-FIX (may touch several
  files)?"

---

## AP-03: Risk underestimation

**Symptom:** the agent rates a REFACTOR as LOW risk and gives no rollback
information.

**Prevention:**

- Use the risk table in SKILL.md as the default.
- When in doubt, **raise** the risk level.
- For HIGH and VERY HIGH risk, always include rollback steps.

---

## AP-04: Mixing Change Types

**Symptom:** the agent does a REFACTOR, a BUG-FIX, and an OPTIMIZATION in one
commit.

```text
"While I was there, I refactored it to be easier to maintain, and I also
optimized the slow query."
```

**Prevention:**

- One task, one Change Type.
- If a different Change Type is needed, make it a separate task.
- Exception: a HOTFIX may include a minimal BUG-FIX when they cannot be
  separated.

---

## AP-05: Ignoring forbidden changes

**Symptom:** the agent changes a public API during a PATCH.

**Prevention:**

- Before each edit, ask: "Is this a forbidden change for this Change Type?"
- If it is, **stop and report** to the user.

---

## AP-06: Editing tests to pass

**Symptom:** the agent changes test expectations to match new code, when the
failing test was a valid signal.

**Hard rules:**

- **PATCH, BUG-FIX, HOTFIX:** never change test expectations. If a test
  fails, investigate the code, not the test.
- **REFACTOR:** tests must pass unchanged.
- **FEATURE, ENHANCEMENT:** add new tests; do not change existing ones.

---

## AP-07: Missing rollback plan

**Symptom:** the agent performs a MIGRATION or UPGRADE without rollback steps.

**Prevention:**

- For HIGH and VERY HIGH risk, a rollback plan is **required output**.
- Minimum format: "To return to the previous state: [steps]".

---

## AP-08: Premature optimization

**Symptom:** the agent optimizes code without a benchmark that proves a
bottleneck.

**Rule:**

- Every OPTIMIZATION starts with **profiling or a benchmark** that identifies
  a specific bottleneck.
- "This looks slow" is not enough.

---

## Pre-execution checklist

- [ ] The Change Type is explicit.
- [ ] The scope is defined (which files or modules may change).
- [ ] Forbidden changes are known.
- [ ] The risk level is set.
- [ ] A rollback plan exists (HIGH and VERY HIGH risk).
- [ ] Success criteria are clear and measurable.
