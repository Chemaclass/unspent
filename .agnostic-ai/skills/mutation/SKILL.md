---
name: mutation
description: Run Infection and turn escaped Unspent mutants into concrete regression test cases.
---

# Mutation testing

Start after PHPUnit passes. Run `composer check:mutation` for the full gate, or `make DOCKER=1 infection` when native PHP or the coverage driver is unavailable.

Use `composer infection -- <path> --show-mutations` for a focused run. Use `docker compose run --rm php composer infection -- <path> --show-mutations` to keep that scope in Docker.

Report the scope, MSI, covered MSI, and escaped mutant count. Both scores must reach 100% for the full gate. For each escaped mutant, cite its location and show which observable assertion would catch it. Check `infection.json5` for existing equivalent mutants and document why any proposed exclusion is equivalent.
