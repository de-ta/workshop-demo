---
name: formalize
description: Formalize a proved theorem in Lean 4 with zero sorry/axioms and verify alignment with spec/INTENT.md.
---

# Formalize

## Inputs
- Read `AGENTS.md`, `spec/INTENT.md`, `MEMORY.md`, and the target proof in `artifacts/`.
- Check the local Lean toolchain (`lean --version`, `lake --version`).

## Steps
1. Write all problem definitions and the target proposition (`def TargetStatement : Prop := ...`) first in `artifacts/Spec.lean` (with `set_option autoImplicit false`).
2. Audit every definition, type, quantifier, and side condition in `Spec.lean` line-by-line against `spec/INTENT.md`. Explicitly check for Lean junk values (`Nat` truncated subtraction, `/ 0`, empty `Finset.sup`/`inf`, unintended coercions), and prove existence/witness lemmas where needed to rule out vacuous hypotheses. Treat `Spec.lean` as frozen once audited (do not edit mid-proof without logging and re-auditing).
3. Formalize lemmas and the final `theorem ... : TargetStatement` incrementally in `artifacts/Proof.lean` (importing `Spec`), compiling after each step. Never guess Mathlib lemma names or signatures from memory—verify them first via `#check`, `exact?`, or lookup.
4. Log failed builds and reusable Lean/Mathlib pitfalls in `JOURNAL.md` and `MEMORY.md`.
5. Run a final check:
   - Zero `sorry`s and zero custom `axiom`s.
   - Confirm `#print axioms <theorem>` is a subset of `{propext, Classical.choice, Quot.sound}` (no `sorryAx`, `Lean.ofReduceBool`, or `Lean.trustCompiler` / `native_decide`).
   - Run a **blind readback** (ideally in a fresh context): translate the compiled Lean definitions and theorem statement back into plain math without copying `spec/INTENT.md`, then diff against `spec/INTENT.md` to catch semantic drift.
6. Record the exact build command and result in `JOURNAL.md`, mark the claim `[FORMALIZED]` in `PLAN.md`, and add the tier, Lean file, and theorem name to `MEMORY.md`.
