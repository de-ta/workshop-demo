---
name: search-for
description: Search for a witness, construction, counterexample, bound, solution, or pattern using locked scripts in spec/ or independent cross-checks, and record outcomes in PLAN.md, JOURNAL.md, and MEMORY.md. Use when running computational or experimental math searches against spec/INTENT.md.
---

# Search For

## Inputs
- Read `AGENTS.md`, `spec/INTENT.md`, `PLAN.md`, and `MEMORY.md`.
- Confirm the target in `spec/INTENT.md` (e.g., witness, counterexample, construction, bound, solution, dual certificate, or pattern).
- Check `spec/` for any executable checker or evaluator (e.g., `spec/check.py`, `spec/eval.py`). Never edit files in `spec/` outside `setup`.
  - If a script exists in `spec/`, every candidate must pass it (recording `PASS/FAIL`, plus `score` or `scope` when reported).
  - If no script in `spec/` applies (e.g., open-ended solving, closed-form/pattern search, or small-case exploration), proceed without blocking: validate candidates directly against the original definitions in `spec/INTENT.md` using at least two independent checks (e.g., substitution into defining equations, brute-force small cases vs. formula, symbolic vs. numerical, or primal–dual certificates).

## Loop
1. Add the next search idea, solver approach, or ansatz to `PLAN.md` (`[OPEN]` or `[CONJECTURED]`).
2. Write a reproducible script in `scratch/` (fixed seeds, explicit parameters; run via `uv run python ...` when using a project-local `.venv/`).
3. Validate candidate outputs via the locked script in `spec/` if present, otherwise via independent cross-checks in `scratch/`.
4. Inspect tight constraints, symmetries, edge cases, and potential exact forms or checkable certificates (e.g., duals, algebraic identities).
5. Append the run (command, parameters, outcome) to `JOURNAL.md` before starting the next iteration.
6. Save verified best witnesses, solutions, certificates, and their standalone reproduction scripts to `artifacts/` (re-running the `artifacts/` copy to confirm it passes without relying on `scratch/`), promote verified facts to `MEMORY.md` as `[CHECKED]` (noting whether checked by a locked `spec/` script or independent cross-checks, and the exact verified scope), and commit a local git checkpoint for verified milestones (do not `git push` unless asked). Record disproved routes and obstructions in `PLAN.md` (`[REFUTED]`) and `MEMORY.md`.

## Done Criteria
- Every run is logged in `JOURNAL.md`.
- Best candidate and its reproduction script are saved in `artifacts/` and pass the locked `spec/` script (when present) or independent cross-checks against `spec/INTENT.md`.
- Verified witnesses or finite-scope results are tagged `[CHECKED]` in `PLAN.md` (with scope) and committed as a local git checkpoint; empirical generalizations or partial findings remain `[CONJECTURED]` until proved (including completeness, uniqueness, or optimality where required).
