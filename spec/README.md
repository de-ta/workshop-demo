# Spec

Problem specification owned by `setup` and frozen during `search-for`, `prove`, and `formalize`.

Contains:
- `INTENT.md` — exact definitions, target/claim, quantifiers, and edge cases.
- Optional deterministic script (e.g., `eval.py` or `check.py`) returning `PASS/FAIL`, `PASS/FAIL + score`, or `PASS/FAIL (scope: ...)`.

Lock files in `spec/` after `setup` approval:
- macOS / Linux: `find spec -type f ! -path '*/__pycache__/*' -exec chmod a-w {} +`
- Windows: `attrib +R spec\*`

Unlock (when explicitly re-entering `setup`, or before Git operations that modify `spec/` on Windows):
- macOS / Linux: `find spec -type f -exec chmod u+w {} +`
- Windows: `attrib -R spec\*`
