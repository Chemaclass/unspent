---
name: solid-principles
description: Assess Unspent responsibilities, extension points, and interface contracts during design or review.
---

# SOLID in Unspent

- **Single responsibility.** `Ledger` coordinates state changes, while an `OutputLock` owns the rules for spending an output. Put a change beside the state or policy that owns its invariants.
- **Open for extension.** Use `OutputLock` or `SelectionStrategy` when adding another policy. Keep built-in defaults and existing callers working.
- **Substitution.** Verify a new implementation with the same inputs and caller expectations as its peers, including failure behavior and serialization where applicable.
- **Focused interfaces.** Keep history, storage, and selection contracts separate. Look for a narrower extension such as `QueryableLedgerRepository` before extending a contract every adapter must implement.
- **Dependency direction.** Keep storage details behind repository contracts and supply infrastructure at the boundary.

Evaluate method size and conditionals by the responsibility they express. Extract a type or interface when it makes an invariant or a real extension point clearer.
