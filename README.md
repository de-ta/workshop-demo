# Math Research Harness

A minimal file-based harness for mathematical research with coding agents.

## Quickstart

1. Clone the repo:
   ```bash
   git clone https://github.com/de-ta/workshop-demo.git && cd workshop-demo
   ```
2. Launch your coding agent in the cloned directory.
3. Describe your problem to the agent.
4. Run the `setup` skill to frame the problem and approve `spec/` before continuing.
5. Use the remaining skills as needed:
   - `search-for`: search for witnesses, solutions, bounds, or patterns
   - `prove`: prove the results in natural language
   - `formalize`: formalize the results in Lean 4

Invoke skills with `/skill` in Claude Code and Antigravity (e.g., `/setup`), or with `$skill` in Codex (e.g., `$setup`, since Codex reserves `/` for built-in commands). Plain-text requests also work in all three agents.

Optional toolchains (only needed for the matching skills): Python/`uv` (`search-for` or `spec/` scripts), LaTeX (`prove`), Lean 4 / `lake` (`formalize`).

## Structure

```text
.
├── AGENTS.md                 # Operating rules (single source of truth)
├── CLAUDE.md                 # Claude Code import (@AGENTS.md)
├── PLAN.md                   # Hypotheses, dependencies, and status
├── JOURNAL.md                # Append-only run log
├── MEMORY.md                 # Verified results, dead ends, and toolchain notes
├── spec/                     # Frozen after setup (human-approved)
│   ├── INTENT.md             # Problem/target, definitions, and quantifiers
│   └── README.md             # Locking instructions for spec/
├── scratch/                  # Working search/check scripts
├── artifacts/                # Saved witnesses, solutions, proofs, and Lean files
├── .agents/skills/           # Canonical skills (Codex & Antigravity)
│   ├── setup/SKILL.md
│   ├── search-for/SKILL.md
│   ├── prove/SKILL.md
│   └── formalize/SKILL.md
└── .claude/skills/           # Thin wrappers for Claude Code
    ├── setup/SKILL.md
    ├── search-for/SKILL.md
    ├── prove/SKILL.md
    └── formalize/SKILL.md
```
