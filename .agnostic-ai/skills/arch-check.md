---
name: arch-check
description: Audit an Unspent change for hexagonal architecture, port usage, and immutable value objects.
---

# Architecture check

Review the requested files or diff. With no scope, start at `src/LedgerInterface.php`, `src/Ledger.php`, and their callers. Use {{$SKILL:hexagonal-php}} for component placement and existing defaults.

1. Trace new imports and constructor dependencies. Flag SQLite, PDO, and third-party dependencies in the domain.
2. Trace changed adapters to the callers of their ports. Check that contract changes reach each implementation, decorator, and hydration path.
3. Verify that value objects still validate their inputs and stay readonly. Follow an exposed snapshot to its next write and check isolation from live state.
4. Report violations with a file and line, the dependency or invariant involved, and a concrete fix.
