# Spec

Problem specification owned by `/setup` and frozen during `/search-for`, `/prove`, and `/formalize`.

Contains:
- `INTENT.md` — exact definitions, target/claim, quantifiers, and edge cases.
- Optional deterministic script (e.g., `eval.py` or `check.py`) returning `PASS/FAIL`, `PASS/FAIL + score`, or `PASS/FAIL (scope: ...)`.

Lock scripts after `/setup` approval:
- macOS / Linux: `chmod 444 spec/eval.py`
- Windows: `attrib +R spec\eval.py`

Unlock (only when explicitly re-entering `/setup`):
- macOS / Linux: `chmod 644 spec/eval.py`
- Windows: `attrib -R spec\eval.py`
