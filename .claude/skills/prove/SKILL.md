---
name: prove
description: Draft a natural-language proof aligned with scratch/intent.md, spot-check intermediate claims, and audit for gaps.
---

# Prove

## Inputs
- Read `CLAUDE.md`, `scratch/intent.md`, `PLAN.md`, and `MEMORY.md`.
- Confirm all definitions and quantifiers are unambiguous in `scratch/intent.md`.

## Steps
1. Outline the lemma structure in `PLAN.md`.
2. Write the full proof in `artifacts/proof.md`, making every inequality, case split, and boundary check explicit.
3. Write a script in `scratch/` to check intermediate lemmas, identities, and boundary cases symbolically or numerically.
4. Audit the proof adversarially against `scratch/intent.md`:
   - Check that no hypothesis was weakened or quantifier altered.
   - Check all edge cases, equality cases, and implicit domain assumptions.
   - If a step fails, log it in `JOURNAL.md` and either fix it explicitly or mark the route `[REFUTED]` in `PLAN.md`.
5. Append the attempt and audit outcome to `JOURNAL.md`.
6. Once verified, mark the claim `[PROVED]` in `PLAN.md` and record the reference in `MEMORY.md`.
