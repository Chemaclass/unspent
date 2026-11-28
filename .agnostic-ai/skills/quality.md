---
name: quality
description: Choose and run the right Unspent quality gate, including Docker when native PHP is incompatible.
---

# Quality checks

| Scope | Native | Fallback |
|---|---|---|
| Focused behavior | `composer phpunit -- --filter <test>` | `docker compose run --rm php composer phpunit -- --filter <test>` |
| Quick or pre-commit | `composer check:quick` | `make DOCKER=1 check-quick` |
| Full PHP gate | `composer test` | `make DOCKER=1 test` |
| Mutation | `composer check:mutation` | `make DOCKER=1 infection` |
| Shell scripts | `composer test:bash` | `lib/bashunit tests/bash` |

Use Docker when the host PHP is missing or incompatible, including when it is newer than PHP-CS-Fixer supports. Docker also supplies a coverage driver for mutation testing. If `lib/bashunit` is missing, use the shell job in `.github/workflows/ci.yml` to install it.

The full PHP gate runs PHP-CS-Fixer, Rector, PHPStan at level 8, and PHPUnit. Include mutation and shell tests when the caller asks for all checks.

Report each command, the result, and the first actionable failure. If a check fails, diagnose its cause before retrying. Use `composer csfix` or `composer rector` when asked to apply fixes.
