# Rules

1. **Do not edit `spec/` outside `setup`.** Once `spec/INTENT.md` and any scripts in `spec/` are approved, treat `spec/` as read-only during `search-for`, `prove`, and `formalize`. Only modify `spec/` by explicitly re-entering `setup` with user approval.
2. **State before work.** Keep exact definitions, target/claim, quantifiers, and conventions in `spec/INTENT.md` before searching, proving, or formalizing.
3. **Never weaken a claim silently.** If a check or proof fails, log the failure in `JOURNAL.md`. Mark a branch `[REFUTED]` in `PLAN.md` and record the obstruction in `MEMORY.md` when a claim or route is disproved or concretely obstructed; inconclusive search/build attempts stay `[OPEN]` (`BLOCKED`/`REVERTED` in `JOURNAL.md`).
4. **Maintain the ledger.**
   - `PLAN.md`: active hypotheses tagged `[OPEN]`, `[CONJECTURED]` (empirical/sketch), `[CHECKED]` (verified witness/finite scope), `[PROVED]` (refereed NL proof), `[FORMALIZED]` (Lean kernel), or `[REFUTED]`.
   - `JOURNAL.md`: append-only log. Record every run (command, parameters, result) before starting the next. Never delete failed runs.
   - `MEMORY.md`: verified results, dead ends, and reusable toolchain quirks only. Promote a fact only after it passes a locked script in `spec/`, independent cross-checks (recording exact verified scope—never promote an unproved generalization), referee proof audit, or the Lean kernel, always noting its verification tier and artifact path.
5. **Save outputs.** Write reproducible witnesses, solutions, proof drafts, and Lean files to `artifacts/` and reference them from `JOURNAL.md` and `MEMORY.md`. Commit a local git checkpoint after each verified milestone (verified witness, refereed proof, or clean Lean build); do not `git push` unless asked.
6. **Verify statement fidelity.** Every script, proof, and Lean theorem must match `spec/INTENT.md` exactly.
7. **Keep dependencies project-local and locked.** Never install packages globally on the machine (no global `pip install`, `npm -g`, etc.). Ask for user approval before adding third-party packages, and install them strictly in a project-local environment with lockfiles (e.g., `uv` with local `.venv/`, `uv.lock`, and `exclude-newer = "7 days"` for Python; project-local `lake-manifest.json` for Lean).

## Skills

All paths in these rules and skills are relative to the repository root.

- `.agents/skills/setup/SKILL.md`
- `.agents/skills/search-for/SKILL.md`
- `.agents/skills/prove/SKILL.md`
- `.agents/skills/formalize/SKILL.md`
