---
name: review
description: Review an Unspent diff for behavior regressions, boundary violations, and missing tests.
---

# Review a change

Use the requested files or diff. When no scope is supplied, inspect the working tree changes, including staged files. Read the affected callers and tests.

- For transaction changes, check conservation including fees or minting, authorization, duplicate inputs, and the ledger state after a rejected operation.
- For persistence changes, trace rollback, older stored data, and round trips through real adapters.
- For shared contract changes, check public signatures, exceptions, and call sites across the ledger and its decorators.
- Check dependency direction and immutable values using {{$SKILL:hexagonal-php}}. Use {{$SKILL:solid-principles}} to assess actual maintainability costs.
- Look for tests that exercise failure paths and boundary cases through the public API.

Return actionable findings in severity order. Give a file and line, a trigger, and the observable consequence for each finding. State any material verification gap.
