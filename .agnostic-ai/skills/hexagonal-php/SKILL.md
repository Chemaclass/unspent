---
name: hexagonal-php
description: Find the right Unspent domain class, port, adapter, and test location before changing architecture.
---

# Unspent architecture

The domain is in `src/`. `Ledger` owns transaction application and is mutable and fluent. `Output`, `Tx`, `CoinbaseTx`, `OutputId`, and `TxId` are readonly. `UnspentSet` exposes isolated snapshots and uses copy-on-fork internally. See `docs/adr/` for the design decisions.

| Responsibility | Contract | Implementation |
|---|---|---|
| Ledger operations | `src/LedgerInterface.php` | `src/Ledger.php` and decorators in `src/Event/` and `src/Logging/` |
| Ledger storage | `src/Persistence/LedgerRepository.php` | `src/Persistence/Sqlite/` |
| Output history | `src/Persistence/HistoryRepository.php` | In-memory and SQLite implementations in `src/Persistence/` |
| Spend authorization | `src/OutputLock.php` | `src/Lock/` |
| Coin selection | `src/Selection/SelectionStrategy.php` | `src/Selection/` |

Keep PDO, SQLite queries, and external libraries behind adapters. Built-in PHP defaults live at existing boundaries such as `Ledger::inMemory()` and the `Output` factories.

- **Transactions.** Trace validation and mutation in `src/Ledger.php`. A change to spend checks may affect both `apply()` and `canApply()`.
- **Locks.** Trace authorization through `OutputLock::validate()` and hydration through `LockFactory::fromArray()`. See `docs/ownership.md` and `docs/adr/003-lock-type-system.md`.
- **Persistence.** Trace writes and reloads through the repository. Cross-check the versioned ledger shape and shared PHPStan aliases in `phpstan.neon`. See `docs/persistence.md`.
- **Selection.** Check the built-in owner-index path and the configured strategy path when a change affects both. See `docs/selection-strategies.md`.

Exercise storage adapters against their actual backend and use feature tests for workflows across layers.
