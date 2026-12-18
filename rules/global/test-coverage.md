---
description: "Enforce TDD (Red-Green-Refactor), strict diff coverage, and a dynamic per-repo coverage baseline that ratchets upward on every merge"
mode: always
priority: 13
locked: true
---

# TDD & Dynamic Coverage Ratchet

## Red-Green-Refactor
- Follow strict **Red -> Green -> Refactor** for every new behavior, contract change, or bug fix: write a failing test first, verify it fails for the intended behavioral reason, implement the minimal code to pass, then refactor while staying green.
- Reproduce every bug with a failing regression test before patching production code.
- Test public contracts, edge cases, and failure paths rather than private internals. Keep tests fast, deterministic, isolated, and parallel-safe; prefer real fakes/fixtures over brittle over-mocking.

## Dynamic Per-Repo Baseline & Mandatory Improvement
- Track coverage separately for **lines, statements, functions, and branches** across all production code (including unexecuted files), comparing exact `covered / total` counts before rounding.
- Store each repo's live baseline and ratchet parameters in a single machine-readable file (`.coverage-thresholds.json`) consumed by both local runs and CI. On first CI run, if missing, CI auto-bootstraps the file from the repo's current coverage.
- Every PR modifying production code must pass **both** gates:
  1. **Diff coverage:** Added and modified production code must achieve at least the repo's diff target (default **90%**) per metric.
  2. **Baseline lift:** While any metric is below the repo's maturity ceiling (default **95%**), the PR must raise that metric above the committed baseline by at least the configured adaptive delta (default `min(0.5%, 10 uncovered units / total)`), tapering to strict non-regression once at or above the ceiling.
- **Zero-touch promotion:** On every merge to the default branch, CI automatically promotes `.coverage-thresholds.json` to the new higher baseline. Thresholds move monotonically upward and never auto-decrease.
- Never lower baselines, exclude production files, skip tests, weaken assertions, or add ignore pragmas to pass. Instrument or explicitly report any unavailable metric—never count an unmeasured metric as passing.
- Run the full regression suite with coverage before declaring work complete and report all four metrics against the repo's current baseline.

## Pre-Commit Coverage Enforcement (Every Repo)
- Every repository using `.coverage-thresholds.json` MUST enforce its current ratchet baseline in a tracked `.githooks/pre-commit` hook (`git config core.hooksPath .githooks`) so coverage regressions, missing diff coverage, and stale generated API/snapshot metadata are caught **before commit** rather than clogging CI.
- On commit, run the coverage test suite(s) touched by the staged files against the committed `.coverage-thresholds.json` ratchet baseline (using `HEAD` as the default diff base unless overridden by the repo's coverage-base env var).
- If a repository with `.coverage-thresholds.json` lacks a coverage-enforcing pre-commit hook, add and enable `.githooks/pre-commit`. Never bypass it with `--no-verify` or push commits/tags before the local ratchet passes.
