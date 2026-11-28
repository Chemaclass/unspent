# Contributing

Thanks for your interest in improving Unspent. This document covers setup, the TDD workflow, quality gates, and conventions.

## Table of Contents

- [Setup](#setup)
- [Development Workflow (TDD)](#development-workflow-tdd)
- [Quality Gates](#quality-gates)
- [Commands Reference](#commands-reference)
- [Testing](#testing)
- [Make Targets](#make-targets)
- [Project Structure](#project-structure)
- [Architecture Rules](#architecture-rules)
- [Commit & PR](#commit--pr)

## Setup

### Native (PHP 8.4+)

```bash
git clone https://github.com/chemaclass/unspent.git
cd unspent
composer install      # Installs deps + symlinks pre-commit hook
composer init-db      # (optional) initialize the example SQLite DB
composer test         # Run full quality gate
```

### Make

`make` runs on the host when it finds PHP 8.4+, and inside Docker otherwise. `make coverage` and `make infection` also fall back to Docker when the host has no pcov or xdebug. Force either way with `DOCKER=0` or `DOCKER=1`.

```bash
make install          # Install composer deps
make test             # Run full quality gate
make infection        # Mutation testing, even without a local coverage driver
make shell            # Open an interactive shell in the container
```

Run `make help` for all targets and where they will run.

### Claude Code and Codex

Install agnostic-ai v0.100.0 or newer. Run `agnostic-ai sync` from the repository root before opening either tool in a fresh clone or worktree. After the first sync, session-start hooks refresh the generated files. [agnostic-ai v0.100.0 release](https://github.com/Chemaclass/agnostic-ai/releases/tag/v0.100.0)

In Codex, review the project's session-start hook in `/hooks`. Approve it to enable automatic sync.

Cloud sessions also need `agnostic-ai sync` in their setup before they can load the project instructions.

Edit the shared instructions, skills, and agents in `.agnostic-ai/`. Run `agnostic-ai lint --strict`, `agnostic-ai sync`, and `agnostic-ai sync --check` after changing them.

The project preapproves routine quality checks and Git inspection in Claude Code. Both tools use their normal approval settings for other commands.

## Development Workflow (TDD)

**TDD is mandatory.** Red → Green → Refactor. No production code without a failing test first.

```bash
composer test:fast        # Unit tests, stop on first failure (fast feedback)
composer test:unit        # All unit tests
composer test:feature     # Integration tests
composer test:bash        # Shell tests for bin/ scripts
composer check:quick      # CS-Fixer + PHPUnit (pre-commit speed)
composer test             # CS-Fixer + Rector + PHPStan + PHPUnit (full)
```

Workflow:

1. **Red**: write a failing test
2. **Green**: write the minimum code to pass
3. **Refactor**: clean up with the suite green

## Quality Gates

All gates must pass before commit. The pre-commit hook runs `check:quick`; CI runs the full suite.

| Tool         | Command                | Pass Criteria          | Pre-commit | CI  |
|--------------|------------------------|------------------------|------------|-----|
| PHP-CS-Fixer | `composer csrun`       | No violations          | Yes        | Yes |
| PHPUnit      | `composer phpunit`     | All pass               | Yes        | Yes |
| Rector       | `composer rector-dry`  | No suggested changes   | No         | Yes |
| PHPStan      | `composer stan`        | Level 8, 0 errors      | No         | Yes |
| Infection    | `composer check:mutation` | 100% MSI            | No         | Yes |
| Coverage     | (checked in CI)        | 85%+ lines             | No         | Yes |

Mutation testing and coverage are **not** in `composer test` (they are slower); run `composer check:mutation` before pushing so a CI-only failure doesn't surprise you.

**Why not full `composer test` on pre-commit?** Rector and PHPStan add about 12s on a cold cache (about 3s warm). The hook keeps commits fast; run `composer test` before pushing.

Bypass with `git commit --no-verify` only when you know what you're doing.

## Commands Reference

### Fast feedback

```bash
composer test:fast        # Unit, stop on first failure
composer test:unit        # All unit tests
composer test:feature     # Integration tests
```

### Full quality gate

```bash
composer check:quick      # CS-Fixer + PHPUnit (~3s)
composer check:full       # CS-Fixer + Rector + PHPStan + PHPUnit
composer test             # Same as check:full
composer check:mutation   # Mutation testing (100% MSI): matches CI, run before pushing
```

### Individual tools

```bash
composer phpunit          # All test suites
composer stan             # PHPStan static analysis
composer csfix            # Apply CS-Fixer changes
composer csrun            # CS-Fixer dry-run
composer rector           # Apply Rector changes
composer rector-dry       # Rector dry-run
composer infection        # Mutation testing
composer benchmark        # PHPBench
composer coverage         # HTML coverage report under coverage/
```

### Auto-fix

```bash
composer fix              # csfix + rector
```

## Testing

### Layout

```
tests/
├── Unit/        # Fast, isolated unit tests
├── Feature/     # End-to-end integration scenarios
├── Benchmark/   # PHPBench performance tests
└── bash/        # Shell script tests
```

### Naming

```php
public function test_<action>_<scenario>_<expected_outcome>(): void

// Examples:
public function test_transfer_with_insufficient_balance_throws_exception(): void
public function test_credit_creates_new_output_owned_by_recipient(): void
```

Use Arrange, Act, Assert and `assertSame()` for strict comparison. Test behavior, not implementation.

### Mocks

Use PHPUnit's `mock()` directly (no Mockery). For stubs without expectations, use `createStub()` to avoid notices.

### Mutation testing

After tests pass, verify they're meaningful:

```bash
composer infection
```

Minimum **100% MSI** required. Mutants that are equivalent by construction are recorded, with their reasoning, in the `mutators.*.ignore` lists of `infection.json5`.

## Make Targets

Common targets: see the full list with `make help`:

```bash
make test           # Full quality gate
make phpunit        # Tests only
make coverage       # HTML coverage report
make stan           # PHPStan
make csfix          # Apply CS-Fixer
make rector         # Apply Rector
make shell          # Interactive shell
make clean          # Remove caches and coverage
```

## Project Structure

```
src/
├── Ledger.php              # Main ledger (mutable, fluent)
├── LedgerInterface.php     # Public contract
├── Tx.php                  # Transactions (spend inputs, create outputs)
├── CoinbaseTx.php          # Minting transactions
├── Output.php              # Value with ownership lock
├── UnspentSet.php          # UTXO collection
├── Mempool.php             # Pending-tx staging area
├── UtxoAnalytics.php       # Stats helpers
├── Lock/                   # Owner, PublicKey, NoLock, TimeLock, MultisigLock, HashLock
├── Persistence/            # InMemory + SQLite repositories, schema
├── Selection/              # FIFO, LargestFirst, SmallestFirst, ExactMatch, Random
├── Event/                  # EventDispatchingLedger + LedgerEvent types
├── Logging/                # LoggingLedger decorator
├── Validation/             # Input validation
├── Exception/              # Domain errors
└── Console/                # Built-in CLI commands

tests/
├── Unit/                   # Per-class tests
├── Feature/                # End-to-end scenarios
├── Benchmark/              # Performance
└── bash/                   # Shell tests

example/
├── run                     # Examples entry point
└── Console/                # Demo commands
```

## Architecture Rules

1. **Hexagonal**: domain (`src/*.php`) never depends on infrastructure. Dependencies flow inward only.
2. **Immutability**: domain objects (`Output`, `Tx`, `CoinbaseTx`) are `readonly`. Value objects self-validate.
3. **Strict types**: every file declares `declare(strict_types=1);`. Typed properties and return types everywhere.
4. **Ports & adapters**: implement `LedgerInterface`, `LedgerRepository`, `HistoryRepository`, `OutputLock`, `SelectionStrategy` to extend the system without touching the domain.

## Commit & PR

### Conventional Commits

```
<type>(<scope>): <description>

Types: feat, fix, ref, test, docs, chore
Scope: ledger, tx, lock, persistence, selection, event
```

Example:

```
feat(selection): add RandomStrategy for privacy
```

Use `ref:` (not `refactor:`) for refactoring commits. Never mention Claude/Anthropic in commits.

### Before opening a PR

1. Add tests for new functionality
2. `composer test`: all gates must pass
3. Update CHANGELOG.md under `[Unreleased]`
4. Keep backward compatibility unless previously discussed in an issue

## Questions

Open an issue: <https://github.com/Chemaclass/unspent/issues>
