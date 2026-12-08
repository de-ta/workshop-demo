---
name: formalize
description: Formalize a proved theorem in Lean 4 with zero sorry/axioms and verify alignment with scratch/intent.md.
---

# Formalize

## Inputs
- Read `CLAUDE.md`, `scratch/intent.md`, `MEMORY.md`, and the target proof in `artifacts/`.
- Check the local Lean toolchain (`lean --version`, `lake --version`).

## Steps
1. Write definitions and theorem statements first in `artifacts/` (with `set_option autoImplicit false`).
2. Audit every definition, type, quantifier, and side condition line-by-line against `scratch/intent.md`. Prove existence/witness lemmas where needed to rule out vacuous hypotheses.
3. Formalize lemmas incrementally, compiling after each step.
4. Log failed builds and reusable Lean/Mathlib pitfalls in `JOURNAL.md` and `MEMORY.md`.
5. Run a final check:
   - Zero `sorry`s and zero custom `axiom`s.
   - Confirm `#print axioms <theorem>` uses only standard Lean axioms.
6. Record the exact build command and result in `JOURNAL.md`, update `PLAN.md`, and add the Lean file and theorem name to `MEMORY.md`.
