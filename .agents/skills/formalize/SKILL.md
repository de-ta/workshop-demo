---
name: formalize
description: Formalize a theorem from spec/INTENT.md in Lean 4 with zero sorry/axioms and verify alignment with spec/INTENT.md. Use when translating a mathematical statement or proof into Lean 4.
---

# Formalize

## Inputs
- Read `AGENTS.md`, `spec/INTENT.md`, `PLAN.md`, `MEMORY.md`, and the target proof in `artifacts/` (if present).
- Check the local Lean toolchain (`lean --version`, `lake --version`—inside `artifacts/lean/` once initialized).

## Steps
1. Initialize or reuse a project-local Lake package in `artifacts/lean/` (exposing `Spec` and `Proof` in `defaultTargets`, with `lean-toolchain`, `lakefile.toml` or `lakefile.lean`, and locked `lake-manifest.json` per `AGENTS.md` Rule 7). If adding Mathlib, ask user approval first, align `artifacts/lean/lean-toolchain` with Mathlib, and run `lake update` then `lake exe cache get` inside `artifacts/lean/` before building so precompiled `.olean` caches are fetched instead of compiling Mathlib from source.
2. Write all problem definitions and the target proposition (`def TargetStatement : Prop := ...`) first in `artifacts/lean/Spec.lean` (with `set_option autoImplicit false`).
3. Audit every definition, type, quantifier, and side condition in `Spec.lean` line-by-line against `spec/INTENT.md`. Explicitly check for Lean junk values (`Nat` truncated subtraction, `/ 0`, empty `Finset.sup`/`inf`, unintended coercions), and prove existence/witness lemmas where needed to rule out vacuous hypotheses. Treat `Spec.lean` as frozen once audited (do not edit mid-proof without logging and re-auditing).
4. Formalize lemmas and the final `theorem ... : TargetStatement` incrementally in `artifacts/lean/Proof.lean` (importing `Spec`), compiling with `lake -d artifacts/lean build Spec Proof` after each step. Never guess Mathlib lemma names or signatures from memory—verify them first via `#check`, `exact?`, or lookup.
5. Log failed builds and reusable Lean/Mathlib pitfalls in `JOURNAL.md` and `MEMORY.md`.
6. Run a final check:
   - Zero `sorry`s and zero custom `axiom`s.
   - Verify exact type fidelity and axioms inside `artifacts/lean/` via `lake env lean` (check `example : TargetStatement := @<theorem>` to rule out extra hypotheses or section variables, and confirm `#print axioms <theorem>` is a subset of `{propext, Classical.choice, Quot.sound}`—no `sorryAx`, `Lean.ofReduceBool`, or `Lean.trustCompiler` / `native_decide`).
   - Run a **blind readback** in a fresh context (fresh subagent—or pause and ask the user if unavailable—reading **only** `artifacts/lean/Spec.lean` and the theorem signature before seeing `spec/INTENT.md`): translate the compiled Lean definitions and theorem back into plain math, then diff against `spec/INTENT.md` to catch semantic drift.
7. Record the exact build command and result in `JOURNAL.md`, mark the claim `[FORMALIZED]` in `PLAN.md`, add the tier, Lean file, and theorem name to `MEMORY.md`, and commit a local git checkpoint (do not `git push` unless asked).
