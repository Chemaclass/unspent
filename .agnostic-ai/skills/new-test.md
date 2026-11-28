---
name: new-test
description: Add an Unspent unit or feature test that demonstrates the requested public behavior.
---

# Add a test

1. Extend the nearest test when its fixtures fit. Use `tests/Unit/` for isolated behavior, `tests/Feature/` for workflows crossing boundaries, and `tests/bash/` for shell scripts.
2. Name PHP tests `test_<action>_<scenario>_<expected_outcome>()`. Arrange the smallest realistic state, act through the public API, and assert the visible result with `self::assertSame()` when comparing exact values. Use PHPUnit stubs when the test needs return values and mocks when it verifies interactions.
3. Run the focused check from {{$SKILL:quality}}. For a regression or new behavior, confirm the test fails for the expected reason. Continue with {{$SKILL:tdd-workflow}} when the request includes implementation.
