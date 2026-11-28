---
name: tdd-workflow
description: Add or fix Unspent behavior with a verified failing test, minimal implementation, and full quality check.
---

# Red, Green, Refactor

1. **Red.** Choose one observable behavior. Write the test next to the closest existing case. Run the focused check from {{$SKILL:quality}} and confirm it fails on the expected behavior. Resolve environment failures before treating a run as Red.
2. **Green.** Implement the smallest complete change. Rerun the same test. Broaden to affected callers or adapters when the behavior crosses their boundaries.
3. **Refactor.** Improve the touched code while the tests stay green. Run the full gate from {{$SKILL:quality}} after the final change. In a delegated task, hand the full gate back to the caller unless it was assigned to you.

Report the failing assertion that established Red, the resulting behavior, and the final verification.
