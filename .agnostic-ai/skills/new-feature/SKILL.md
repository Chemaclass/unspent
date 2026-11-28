---
name: new-feature
description: Implement an Unspent feature through its public API using test-driven development.
---

# New feature

Identify the caller and the observable outcome. Read the existing contract and its nearest tests. Use {{$SKILL:hexagonal-php}} to place the change and {{$SKILL:tdd-workflow}} to implement one failing behavior at a time.

- For a lock, implement `OutputLock` in `src/Lock/`. Test acceptance, rejection, and serialization through the affected hydration paths. Reset the `LockFactory` registry in tests that change it.
- For a strategy, implement `SelectionStrategy` in `src/Selection/`. Test selection through the ledger when a caller can opt into it.
- For a persistence adapter, implement the applicable repository contract. Follow the existing `DatabaseSchema` pattern where the adapter manages schema. Exercise real storage and existing serialized data.
- For a public ledger operation, inspect `LedgerInterface`, its implementations, and its decorators. Test a rejected operation's resulting state when it can fail after validation or during persistence.

For a pull request, follow `.github/CONTRIBUTING.md`, including its changelog instructions.
