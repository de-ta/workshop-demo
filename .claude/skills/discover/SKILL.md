---
name: discover
description: Run a verifier-gated computational search loop and record outcomes in PLAN.md, JOURNAL.md, and MEMORY.md.
---

# Discover

## Inputs
- Read `CLAUDE.md`, `scratch/intent.md`, `PLAN.md`, and `MEMORY.md`.
- Check `verifiers/`. If no verifier exists, stop and ask the user to provide one. Never edit files in `verifiers/`.

## Loop
1. Add the next search idea or ansatz to `PLAN.md` (`[OPEN]` or `[CONJECTURED]`).
2. Write a reproducible script in `scratch/` (fixed seeds, explicit parameters).
3. Run the verifier in `verifiers/` on the candidate output.
4. Inspect tight constraints, symmetries, and potential exact forms of strong candidates.
5. Append the run (command, parameters, outcome) to `JOURNAL.md` before starting the next iteration.
6. Save verified best witnesses/certificates to `artifacts/` and promote verified facts to `MEMORY.md`.

## Done Criteria
- Every run is logged in `JOURNAL.md`.
- Best candidate passes `verifiers/` and is saved in `artifacts/`.
- Empirical findings remain tagged `[CONJECTURED]` in `PLAN.md` until proved.
