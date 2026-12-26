---
description: Do a retrospective on a agent session
---

Suggest agent-environment improvements for future runs. Read primary sources for the specified session (default: current), searching local logs if needed. Check:

- Slow discovery: hidden dependencies or missing navigation hints?
- Preventable errors or no guardrails: inspect existing lint/check scripts and CI first. Flag broken or unwired checks before proposing new ones.
- Reviewer misses: classify first. For mechanical issues use the cheapest deterministic check (repo linter, pre-commit, CI). Add, clarify or remove rules as needed. Reserve `CODING_STANDARDS.md` for judgment calls.
- Large AGENTS.md: move guidance to standards or checks?
- Expensive calls: streamline or flag token-heavy CLI/MCP tools.
- Bulky steering files: identify instructions that change nothing.
- Missing key information: suggest access such as log capture or read-only services.

Rank suggestions by severity across prompts, skills, agents, repo files or other targets.
