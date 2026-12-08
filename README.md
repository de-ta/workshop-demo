# Math Research Harness

A minimal file-based harness for mathematical research with coding agents (Claude Code and Codex CLI).

One workspace, one persistent ledger, three skills:
- `/discover` — computational search and verifier-gated witnesses
- `/prove` — natural-language proof drafting and verification
- `/formalize` — Lean 4 formalization aligned with the stated theorem

## Structure

```text
.
├── CLAUDE.md                 # Operating rules
├── AGENTS.md                 # Codex CLI pointer to CLAUDE.md
├── PLAN.md                   # Hypotheses and status
├── JOURNAL.md                # Append-only run log
├── MEMORY.md                 # Verified results and toolchain notes
├── scratch/
│   └── intent.md             # Problem statement, definitions, and quantifiers
├── verifiers/                # Human-owned deterministic verifiers
├── artifacts/                # Saved witnesses, proofs, and Lean files
└── .claude/skills/
    ├── discover/SKILL.md
    ├── prove/SKILL.md
    └── formalize/SKILL.md
```

## Usage

1. Write the exact problem statement and definitions in `scratch/intent.md`.
2. Add a deterministic verifier in `verifiers/` (e.g., `verifiers/verify.py`) and lock it read-only:
   - macOS / Linux: `chmod 444 verifiers/verify.py`
   - Windows: `attrib +R verifiers\verify.py`
3. Start `claude` or `codex` in this directory and invoke `/discover`, `/prove`, or `/formalize`.
