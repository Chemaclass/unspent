# Unspent

Unspent is a zero-dependency PHP 8.4+ library for tracking value as unspent transaction outputs. Paths in these instructions and the project specs are relative to the repository root. Start with `src/LedgerInterface.php` and the nearest tests when changing a public operation. Use `.github/CONTRIBUTING.md` for setup and contribution rules, and `docs/README.md` to find domain documentation.

## Implementation

- Start every production behavior change with a failing test. Follow Red, Green, Refactor. Test the observable behavior through the closest public API.
- Keep the domain independent of SQLite, PDO, and third-party packages. Use the existing ports for spend authorization, coin selection, history, and storage.
- Keep outputs, transactions, and concrete IDs readonly and self-validating. Preserve the mutable, fluent ledger and the isolated `UnspentSet` snapshots.
- Use `declare(strict_types=1);`, typed properties, and return types in PHP files. Preserve public APIs and serialized data compatibility unless the change explicitly calls for a break.

## Verification

- Start with `composer phpunit -- --filter <test>`. Run `composer test` before committing PHP changes, or `make DOCKER=1 test` if native PHP cannot run the development tools.
- Run `composer check:mutation` before pushing PHP changes and `composer test:bash` for changes to `bin/` scripts. Follow `.github/CONTRIBUTING.md` for exact gates, commit types, and pull request requirements.
- Change the AI setup in `.agnostic-ai/` and `agnostic-ai.yaml`. Verify changes with `agnostic-ai lint --strict`, `agnostic-ai sync`, and `agnostic-ai sync --check`.
