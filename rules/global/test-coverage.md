---
description: "Require regression tests and keep code coverage optional"
mode: always
priority: 13
locked: true
---

# Test-driven development

## Red-Green-Refactor
- Follow strict **Red -> Green -> Refactor** for every new behavior, contract change, or bug fix: write a failing test first, verify it fails for the intended behavioral reason, implement the minimal code to pass, then refactor while staying green.
- Reproduce every bug with a failing regression test before patching production code.
- Test public contracts, edge cases, and failure paths rather than private internals. Keep tests fast, deterministic, isolated, and parallel-safe; prefer real fakes/fixtures over brittle over-mocking.

## Optional coverage
- Run the full regression suite before declaring work complete. Keep assertions and required tests intact.
- Code coverage is disabled by default. Collect metrics only on explicit request or when a repository independently requires them.
- This global rule requires no coverage thresholds, baseline updates, reports or Git hooks. Do not add or reinstall coverage gates automatically.
