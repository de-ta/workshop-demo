---
name: setup
description: Frame a user-described math problem into spec/INTENT.md and an optional tested checker/evaluator in spec/, then pause for human approval and locking.
---

# Setup

## Inputs
- Read `AGENTS.md`, `spec/INTENT.md`, and `PLAN.md`.
- Take the user's problem description from chat.

## Steps
1. Draft `spec/INTENT.md` with exact definitions, target/claim, quantifiers, conventions, edge cases, and what counts as solved (e.g., witness, bound, all solutions, or proof).
2. Flag any ambiguities or hidden assumptions to the user before proceeding.
3. Decide with the user whether an executable script in `spec/` applies:
   - Witness/counterexample checker (`spec/check.py` → `PASS/FAIL`)
   - Optimization/bound evaluator (`spec/eval.py` → `PASS/FAIL` + exact/certified `score`)
   - Finite-scope checker (`spec/check.py` → `PASS/FAIL` with explicit `scope`, e.g., `n <= N`)
   - None (pure proof or open-ended exploration where no upfront script applies)
4. If a script applies, write it cleanly and deterministically in `spec/`, and run it on at least one trivial valid case and one trivial invalid case to confirm the script itself has no bugs.
5. Seed `PLAN.md` with initial `[OPEN]` items aligned with `spec/INTENT.md`.
6. **Stop and ask the user to review `spec/`** (and lock any script read-only per `spec/README.md`). Do not start `/search-for`, `/prove`, or `/formalize` until the user approves `spec/`.

## Done Criteria
- `spec/INTENT.md` is unambiguous and approved by the user.
- Any script in `spec/` has been sanity-tested on trivial valid and invalid inputs and approved by the user.
- `spec/` is treated as frozen for all subsequent `/search-for`, `/prove`, and `/formalize` runs.
