# Rules

1. **Do not edit `verifiers/`.** You may read and run verifier scripts, never modify or bypass them.
2. **State before work.** Keep exact definitions, quantifiers, and conventions in `scratch/intent.md` before coding, proving, or formalizing.
3. **Never weaken a claim silently.** If a check or proof fails, log the failure in `JOURNAL.md` and mark the branch `[REFUTED]` in `PLAN.md`.
4. **Maintain the ledger.**
   - `PLAN.md`: active hypotheses tagged `[OPEN]`, `[CONJECTURED]`, `[REFUTED]`, or `[PROVED]`.
   - `JOURNAL.md`: append-only log. Record every run (command, parameters, result) before starting the next. Never delete failed runs.
   - `MEMORY.md`: verified results only. Promote a claim only after it passes the verifier, proof audit, or Lean kernel. Log reusable toolchain quirks here.
5. **Save outputs.** Write reproducible witnesses, proof drafts, and Lean files to `artifacts/` and reference them from `JOURNAL.md` and `MEMORY.md`.
6. **Verify statement fidelity.** Every script, proof, and Lean theorem must match `scratch/intent.md` exactly.

## Skills

- `.claude/skills/discover/SKILL.md`
- `.claude/skills/prove/SKILL.md`
- `.claude/skills/formalize/SKILL.md`
