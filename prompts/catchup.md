---
description: Catchup changes since you last worked on the project
agent: planner
---

Summarize the current state of this project to resume work. Focus on delta, not basics.

Use my reference as the resume point. Otherwise check commits, AI chat history, file mtimes,
branches, tags and other evidence. If unsure, ask me for the reference.

Report only facts from files, git and configs. Flag uncertainty. Don't guess.

1. Resume point
    - Uncommitted / untracked changes? Stash list?
    - Current branch? Recent branches/tags?
    - Git log since resume point (or last 20)?
2. What changed
    - What was worked on since I left? Themes from commits/diffs?
    - New deps, migrations, breaking changes, config changes?
    - New TODO/FIXME/HACK?
3. Health now
    - Broken / missing: Readme, tests, CI, lockfile, .gitignore, ...?
    - Blockers, failing checks, merge conflicts, outdated branch?
    - What would you check next?
4. Next
    - Suggested next 3 steps to continue, with exact files/commands.

Format: markdown with headers, bullets, tables where useful. Keep it below 1 page.
