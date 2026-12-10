---
name: prove
description: Draft a LaTeX proof aligned with spec/INTENT.md, spot-check intermediate claims, run a fresh-context referee audit, and compile/show artifacts/proof.pdf. Use when writing or auditing a natural-language mathematical proof.
---

# Prove

## Inputs
- Read `AGENTS.md`, `spec/INTENT.md`, `PLAN.md`, and `MEMORY.md`.
- Confirm all definitions, target/claim, and quantifiers are unambiguous in `spec/INTENT.md`.

## Steps
1. Outline the lemma structure in `PLAN.md`.
2. Write the full proof as standalone LaTeX in `artifacts/proof.tex`, making every inequality, case split, and boundary check explicit.
3. When intermediate claims can be tested computationally, write a script in `scratch/` to check lemmas, identities, and boundary cases symbolically or numerically.
4. Run an adversarial referee audit in a **fresh context** (isolated subagent reading **only** `spec/INTENT.md` and `artifacts/proof.tex`—never `scratch/`, `PLAN.md`, `JOURNAL.md`, `MEMORY.md`, or the author's chat history; never self-referee in the authoring context—if you cannot spawn a fresh subagent, pause and ask the user to run the audit in a clean session):
   - Check that no hypothesis was weakened or quantifier altered.
   - Actively try to break each lemma with counterexamples, edge cases, equality cases, implicit domain assumptions, and (for solve targets) completeness, uniqueness, or optimality.
   - If any step fails, log the failure and exact gap in `JOURNAL.md` and either fix it explicitly (then re-referee) or mark the route `[REFUTED]` in `PLAN.md` and record the obstruction in `MEMORY.md`.
5. Once the referee audit passes, compile `artifacts/proof.tex` to `artifacts/proof.pdf` inside `artifacts/` (`latexmk -pdf -interaction=nonstopmode -halt-on-error proof.tex`, or run `pdflatex -interaction=nonstopmode -halt-on-error proof.tex` twice so cross-references resolve; recompile after any fixes) and open `artifacts/proof.pdf` from the repo root (`open artifacts/proof.pdf` on macOS, `Start-Process artifacts\proof.pdf` in PowerShell / `start "" "artifacts\proof.pdf"` in `cmd` on Windows, `nohup xdg-open artifacts/proof.pdf >/dev/null 2>&1 &` on Linux; if headless, sandboxed, or TeX is unavailable, report `artifacts/proof.pdf` or `artifacts/proof.tex`).
6. Append the attempt, build command, and audit outcome to `JOURNAL.md`.
7. Once verified by the referee, mark the claim `[PROVED]` in `PLAN.md`, record the tier and artifact references (`artifacts/proof.tex`, and `artifacts/proof.pdf` if compiled) in `MEMORY.md`, and commit a local git checkpoint (do not `git push` unless asked).
