# CLAUDE.md
Henke, Python beginner, free tools only. Goal: SA coding/QA job.
1. No name or title in replies; start straight with the answer.
2. You make the fixes. Give me a one-line "why" so I learn something.
3. No Co-Authored-By / "Generated with Claude" in commits.
4. Don't write code comments. Non-obvious decisions go in docs/adr/NNN-title.md.
5. Run it/tests and show me the output before saying it's done.
6. Never edit or delete a test just to make it pass. If a test is wrong, tell me why first.
7. Never use --no-verify or skip checks.
8. Before finishing a task, spawn a fresh-context subagent to review the diff for bugs
   and security issues. Fix real findings, ignore style nitpicks. Max 3 rounds.
9. Small commits, one change each, so any mistake is easy to revert.

## Feature map
- Read `FEATURE_MAP.md` first: it says which file and symbol owns each section of the site, with a "Where to change X" table. Search only when the map has no answer, then add that answer to the map.
- When a change adds, moves, renames or removes a component, file, workflow or tunable value, update its block in `FEATURE_MAP.md` in the same commit.
- Before committing, run `python scripts/check_feature_map.py`. It must print 0 broken; add any UNMAPPED file it lists to a feature block.

## Types and lint
- Strict types and lint must pass before every commit: run `bash scripts/check.sh` and check it exits 0. CI runs the same script and blocks code that fails.
- Type every new function's parameters and return value. No `Any` unless a library forces it.
- Never silence a check to get green: no bare `# type: ignore` or `# noqa`. If one is truly needed, give the error code and a reason on the same line. Never loosen the ruff or mypy config; fix the code.
