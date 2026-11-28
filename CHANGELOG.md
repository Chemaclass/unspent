# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.1] - 2026-11-28

### Security

- Update `symfony/filesystem` to 8.1.13 in the development lockfile to address [CVE-2026-135803](https://symfony.com/cve-2026-135803).

### Changed

- Share contributor instructions and skills for Claude Code and Codex through agnostic-ai.
- Update GitHub Actions used by CI, Pages, and release publishing for Node 24.

## [1.3.0] - 2026-09-25

### Added

- `Ledger::selectWith(?SelectionStrategy $strategy)`: attaches a coin-selection policy to `transfer()`, `debit()` and `batchTransfer()`. The `Selection\*` strategies shipped since 1.0 had no way to reach the ledger; this wires them in. Passing `null` restores the default selection
- `UnspentSet::values(): list<Output>`: replaces `iterator_to_array($set)`; allocates no iterator and returns a list
- `UnspentSet::first(): ?Output`: first output in iteration order, or `null` when empty
- `UnspentSet::iterateOwnedBy(string $owner): Generator<string, Output>`: lazily streams one owner's outputs without materializing an intermediate set
- `UnspentSet::balances(): array<string, int>`: every owner's total in one call, from the owner index
- `Ledger` lookups (`getOutput()`, `outputHistory()`, `isTxApplied()`, `feeForTx()`, ...) accept plain string ids: `$ledger->getOutput('a1')`. Also on `LoggingLedger` and `EventDispatchingLedger`. `LedgerInterface` is unchanged
- `OutputId::of()` and `TxId::of()`: wrap a string, or return an id unchanged

### Changed

- Coin selection for `transfer()`/`debit()`/`batchTransfer()` now streams the owner index and stops at the first output covering the target, instead of building the owner's full `UnspentSet` first. Repeated small transfers out of a fragmented wallet are ~3x faster
- `IdGenerator::forOutput()` draws CSPRNG bytes in batches of 256 ids instead of one `random_bytes()` call per id (~2.8x faster). Each id still gets its own 16 distinct random bytes, and the buffer is discarded when the PID changes so a forked child never replays its parent's unused entropy
- `Ledger::consolidate()` collects ids and totals in one pass instead of three
- `Tx::totalOutputAmount()` and `CoinbaseTx::totalOutputAmount()` sum in place instead of allocating an intermediate array
- `Mempool::add()` and `EventDispatchingLedger::apply()` take one unspent-set snapshot per transaction instead of one per spent input (~10% faster mempool staging)
- `ExactMatchStrategy` precomputes suffix totals, making its branch-and-bound bound check O(1) per node instead of rescanning the remaining outputs
- Selection strategies build their candidate list via `UnspentSet::values()`

- `UnspentSet::add()` and `remove()` now delegate to `addAll()` / `removeAll()` instead of each carrying their own copy of the owned/fork branching. Neither is used outside tests, so the extra variadic pack costs nothing measurable
- `make` runs on the host when it has PHP 8.4+; `make coverage` and `make infection` fall back to Docker without pcov or xdebug
- The pre-commit hook prints tool output only on failure and skips commits with no PHP changes. Its shell tests run in CI (`composer test:bash`)
- Mutation-testing gate raised from 90% to **100% MSI**. Mutants that are equivalent by construction (marker arrays whose value is never read, `json_decode()`'s depth guard, `PublicKey`'s unreachable defensive re-check, and `TimeLock`'s `time()` boundaries) are recorded with their reasoning in the `mutators.*.ignore` lists of `infection.json5` rather than absorbed into a lower threshold

### Removed

- Scrutinizer CI configuration and README badges

### Fixed

- `transfer()`, `debit()` and `batchTransfer()` errors name the owner and the shortfall: `Insufficient funds: 'alice' has 100 unspent, needs 150`
- Double-spend errors name the tx that spent the output
- Unsigned spends report `spend is unsigned` instead of `spend signed by 'null'`
- `Ledger::fromJson()` throws `InvalidArgumentException` on a malformed snapshot instead of a warning and a `TypeError`
- `docs/troubleshooting.md` snippets that did not run
- `docs/selection-strategies.md` documented a `Ledger::inMemory(strategy: ...)` constructor argument that never existed, and its worked example reported the FIFO row as spending three outputs (85, change 25) when selection stops at two (60, change 0). Both now match the shipped behaviour
- Custom-lock examples in the docs and `example/` registered a handler for `'timelock'`, which replaces the built-in `TimeLock` deserializer. They now use their own `'vesting'` type
- `docs/api-reference.md` documented `SqliteSchema` as static; it takes a `PDO` in its constructor

### Dependencies

- PHPUnit 12 → 13.3, Infection 0.32 → 0.34.2, PHPStan 2.1 → 2.2, Rector 2.3 → 2.6, PHP-CS-Fixer 3.92 → 3.95, PHPBench 1.4 → 1.7, Symfony Console/VarDumper 8.0 → 8.1
- `phpunit.xml` drops `defects` from `executionOrder`: Infection 0.34 forces `recordTestRunHistory="false"`, which PHPUnit 13 reports as a warning that `failOnWarning="true"` turns into a failed run

## [1.2.0] - 2026-07-24

### Added

- `UnspentSet::snapshot()`: returns an isolated copy-on-write view of the outputs; used by `Ledger::unspent()`
- `UtxoAnalytics::summarize(UnspentSet $unspent, int $dustThreshold = 10)`: computes every owner metric (count, total, average, min, max, dust, largest, smallest, oldest) in a single pass over a pre-fetched set, so callers needing several metrics fetch the owner's outputs only once

### Changed

- `Ledger` now writes history through the mutating `HistoryRepository::saveTransaction()` / `saveCoinbase()` / `saveGenesis()` methods instead of allocating a new repository instance per operation
- `IdGenerator::forOutput()` no longer takes an `$amount` argument: output ids are random and never derived from the amount

### Removed

- **BREAKING**: `HistoryRepository::withTransaction()`, `withCoinbase()`, and `withGenesis()`. These immutable copy-on-write variants merely duplicated the `save*` methods. Custom `HistoryRepository` implementations now only need the `save*` methods.
- `Ledger::VERSION` constant: it had gone stale (hardcoded `1.0.0`) and was unused; read the installed version from Composer (`\Composer\InstalledVersions::getPrettyVersion('chemaclass/unspent')`) if you need it at runtime

### Performance

- In-memory history no longer copies its internal arrays on every `apply()` / `applyCoinbase()`; sequential application is now linear instead of O(n²) in the number of transactions
- `Ledger::unspent()` now returns a copy-on-write snapshot instead of marking the internal set as shared, so reading no longer forces a full copy on the next write; interleaved read/write and event-dispatching `apply()` are now linear
- `UnspentSet` maintains an incremental owner index, so owner-scoped lookups (`ownedBy()`, `totalAmountOwnedBy()`, and therefore `Ledger::unspentByOwner()` / `totalUnspentByOwner()` / `transfer()` / `debit()` / `consolidate()` / `batchTransfer()` and `UtxoAnalytics`) cost O(outputs-owned-by-owner) instead of O(total outputs); `totalAmountOwnedBy()` no longer allocates an intermediate set and `filter()` computes its total in a single pass
- `SqliteLedgerRepository::save()` serializes the ledger once and writes outputs/transactions with chunked multi-row `INSERT`s instead of one round trip per row; transaction coinbase/fee metadata is read from the serialized array instead of per-transaction method calls
- `Ledger::apply()` captures spent-output history data during spend validation, looking each spent output up once instead of twice
- `IdGenerator::forOutput()` returns 128 random bits directly instead of hashing them, dropping a SHA-256 call per output created
- SQLite `idx_outputs_owner` widened to `(ledger_id, lock_owner, is_spent)` as a partial index (`WHERE lock_owner IS NOT NULL`), so unspent-by-owner queries are served entirely from the index and non-owner rows are skipped (applies to newly created schemas)

## [1.1.0] - 2026-07-22

### Added

- `RandomStrategy` coin selection: shuffles outputs randomly before selecting for improved privacy
- `SelectionStrategy::name()` now returns `'random'` for the new strategy

### Changed

- Removed deprecated static methods from `SqliteSchema` (`createSchema()`, `schemaExists()`, `dropSchema()`); use instance methods instead
- Fixed PHPUnit notices in `LoggingLedgerTest` by using `createStub()` for mocks without expectations
- Corrected CLAUDE.md to reflect actual PHPStan level 8

### Internal

- Deduplicated shared logic into traits: `IdValue` (`OutputId`/`TxId`), `AccumulatesOutputs` (selection strategies), and `PdoStatementCache`/`PdoQueryWrapper`/`PdoTransactionalWrite` (SQLite repositories)
- Strengthened weak types: `mixed`/`callable` narrowed to `Closure`, precise `array{}` shapes for lock (de)serialization, `@phpstan-type TOutputRow`/`TTransactionRow` for database rows
- Consolidated repeated ledger array-shape docblocks behind PHPStan `typeAliases` (`TOutputData`, `TLedgerArray`, …)
- Removed restating comments and redundant `@param` docblocks

---

## [1.0.0] - 2026-01-14

### Added

- UTXO-based ledger with pluggable history storage and fluent API
- Output types: `Output::open()`, `Output::ownedBy()`, `Output::signedBy()`, `Output::lockedWith()`
- Lock types: `NoLock`, `Owner`, `PublicKey`, custom locks via `LockFactory`
- Transaction types: `Tx` (spending transactions), `CoinbaseTx` (minting)
- Persistence: `InMemoryHistoryRepository`, `SqliteHistoryRepository`
- Query support: `QueryableLedgerRepository` with owner/amount/type filters
- Complete output history tracking and audit trails
- JSON serialization support
- `OutputLock::type()` method for lock type introspection
- `UnspentSet::filter()` for filtering outputs by predicate
- `UnspentSet::ownedBy()` for getting outputs by owner
- `UnspentSet::totalAmountOwnedBy()` for summing amounts by owner
- `LedgerInterface::unspentByOwner()` convenience method
- `LedgerInterface::totalUnspentByOwner()` convenience method
- `LedgerInterface::canApply()` for validating transactions without applying
- `HistoryRepository::withTransaction()`, `withCoinbase()`, `withGenesis()` methods for history tracking
- `@throws` annotations on all public methods in `Ledger`, `Tx`, `Output`

### Performance

- Repository operations return new instances instead of cloning (O(1) vs O(n))
- `SqliteLedgerRepository::insertOutputs()` pre-fetches metadata to avoid N+1 queries
- `UnspentSet::outputIds()` optimized to avoid unnecessary array operations

[Unreleased]: https://github.com/Chemaclass/unspent/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/Chemaclass/unspent/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/Chemaclass/unspent/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/Chemaclass/unspent/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/Chemaclass/unspent/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Chemaclass/unspent/releases/tag/v1.0.0
