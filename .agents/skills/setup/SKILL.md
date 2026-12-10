---
name: setup
description: Frame a user-described math problem into spec/INTENT.md and an optional tested checker/evaluator in spec/, then pause for human approval and locking. Use when starting a new problem or revising spec/ with user approval.
---

# Setup

## Inputs
- Read `AGENTS.md`, `spec/INTENT.md`, and `PLAN.md`.
- Take the user's problem description from chat.

## Steps
1. If re-entering `setup` to revise an already-approved `spec/`, unlock any read-only files in `spec/` first (per `spec/README.md`).
2. Draft or update `spec/INTENT.md` with exact definitions, target/claim, quantifiers, conventions, edge cases, and what counts as solved (e.g., witness, bound, all solutions, or proof).
3. Flag any ambiguities or hidden assumptions to the user before proceeding.
4. Decide with the user whether an executable script in `spec/` applies:
   - Witness/counterexample checker (`spec/check.py` → `PASS/FAIL`)
   - Optimization/bound evaluator (`spec/eval.py` → `PASS/FAIL` + exact/certified `score`)
   - Finite-scope checker (`spec/check.py` → `PASS/FAIL` with explicit `scope`, e.g., `n <= N`)
   - None (pure proof or open-ended exploration where no upfront script applies)
5. If a script applies, write it cleanly and deterministically in `spec/`, and run it (via `uv run python ...` if using a project-local `.venv/`) on at least one trivial valid case and one trivial invalid case to confirm the script itself has no bugs.
6. Seed `PLAN.md` with initial `[OPEN]` items aligned with `spec/INTENT.md`. If revising an existing `spec/`, downgrade affected entries in `PLAN.md`, remove or mark superseded entries in `MEMORY.md`, and flag stale files in `artifacts/` (e.g., `proof.tex`, `lean/Spec.lean`).
7. **Stop and ask the user to review `spec/`** (and lock files read-only per `spec/README.md`). Do not start `search-for`, `prove`, or `formalize` until the user approves `spec/`.
8. Once approved, confirm `spec/` files are locked read-only (per `spec/README.md`), log a `[setup]` entry in `JOURNAL.md`, and commit a local git checkpoint (do not `git push` unless asked).

## Done Criteria
- `spec/INTENT.md` is unambiguous and approved by the user.
- Any script in `spec/` has been sanity-tested on trivial valid and invalid inputs and approved by the user.
- `JOURNAL.md` logs the approved setup (or spec revision), a local git checkpoint is committed, and `spec/` is treated as frozen for all subsequent `search-for`, `prove`, and `formalize` runs.
