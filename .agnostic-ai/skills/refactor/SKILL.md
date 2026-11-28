---
name: refactor
description: Improve Unspent structure while preserving behavior and compatibility.
---

# Refactor

1. Name the design problem and the behavior callers rely on. Use the nearest tests to establish a green baseline. Add characterization coverage for touched behavior with no test.
2. Make one structural change at a time and rerun the affected tests. Use {{$SKILL:solid-principles}} for ownership decisions and {{$SKILL:arch-check}} when moving responsibilities between layers.
3. Check observable contracts, including exception types, serialized data, and event order where touched. Use {{$SKILL:quality}} for the final gate. Follow `.github/CONTRIBUTING.md` if a commit is requested.
