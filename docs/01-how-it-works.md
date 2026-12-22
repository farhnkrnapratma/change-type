<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

# How it works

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

Each type sets the scope, forbidden changes, risk level and success criteria the agent holds the work to. The full rules are in [`skills/change-type/SKILL.md`](../skills/change-type/SKILL.md).
