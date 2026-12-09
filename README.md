# Math Research Harness

A minimal file-based harness for mathematical research with coding agents.

## Quickstart

1. Clone the repo:
   ```bash
   git clone https://github.com/de-ta/workshop-demo.git && cd workshop-demo
   ```
2. Launch your coding agent in the cloned directory.
3. Describe your problem, then use the skills:
   - `/setup`: set up the harness
   - `/search-for`: search for witnesses, solutions, bounds, or patterns
   - `/prove`: prove the results in natural language
   - `/formalize`: formalize the results in Lean 4

## Structure

```text
.
├── AGENTS.md                 # Operating rules (single source of truth)
├── CLAUDE.md                 # Claude Code import (@AGENTS.md)
├── PLAN.md                   # Hypotheses, dependencies, and status
├── JOURNAL.md                # Append-only run log
├── MEMORY.md                 # Verified results, dead ends, and toolchain notes
├── spec/                     # Frozen after /setup (human-approved)
│   ├── INTENT.md             # Problem/target, definitions, and quantifiers
│   └── README.md             # Optional eval.py / check.py locking instructions
├── scratch/                  # Disposable search/check scripts
├── artifacts/                # Saved witnesses, solutions, proofs, and Lean files
└── .claude/skills/
    ├── setup/SKILL.md
    ├── search-for/SKILL.md
    ├── prove/SKILL.md
    └── formalize/SKILL.md
```
