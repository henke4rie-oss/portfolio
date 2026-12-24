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
- Read the whole block, not one line: a feature's `consts`, `flow` and `gotchas` (and any block it links) list the values, readers and second copies you must change too.
- After changing a tunable value, search the repo for the old value (code, tests, docs, UI text) and update every copy, even ones the map missed; then add any missed copy to the map.
- After changing a constant or setting, run `python scripts/gen_tunables.py`, update every reader, copy and test `TUNABLES.md` lists for it, and commit `TUNABLES.md`.
