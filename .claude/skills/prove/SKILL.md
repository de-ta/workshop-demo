---
name: prove
description: Draft a LaTeX proof aligned with spec/INTENT.md, spot-check intermediate claims, run a fresh-context referee audit, and compile/show artifacts/proof.pdf.
---

# Prove

## Inputs
- Read `AGENTS.md`, `spec/INTENT.md`, `PLAN.md`, and `MEMORY.md`.
- Confirm all definitions, target/claim, and quantifiers are unambiguous in `spec/INTENT.md`.

## Steps
1. Outline the lemma structure in `PLAN.md`.
2. Write the full proof as standalone LaTeX in `artifacts/proof.tex`, making every inequality, case split, and boundary check explicit.
3. Write a script in `scratch/` to check intermediate lemmas, identities, and boundary cases symbolically or numerically.
4. Run an adversarial referee audit in a **fresh context** (isolated subagent or clean session reading only `spec/INTENT.md` and `artifacts/proof.tex`, never `scratch/` or the author's chat history):
   - Check that no hypothesis was weakened or quantifier altered.
   - Actively try to break each lemma with counterexamples, edge cases, equality cases, implicit domain assumptions, and (for solve targets) completeness, uniqueness, or optimality.
   - If any step fails, log the failure and exact gap in `JOURNAL.md` and either fix it explicitly (then re-referee) or mark the route `[REFUTED]` in `PLAN.md` and record the obstruction in `MEMORY.md`.
5. Compile `artifacts/proof.tex` to `artifacts/proof.pdf` (e.g., `latexmk -pdf` or `pdflatex` in `artifacts/`, recompiling after any referee fixes) and open `artifacts/proof.pdf` for the user (`open` on macOS, `start` on Windows, `xdg-open` on Linux; if headless or TeX is unavailable, report the path).
6. Append the attempt, build command, and audit outcome to `JOURNAL.md`.
7. Once verified by the referee, mark the claim `[PROVED]` in `PLAN.md` and record the tier and artifact references (`artifacts/proof.tex`, `artifacts/proof.pdf`) in `MEMORY.md`.
