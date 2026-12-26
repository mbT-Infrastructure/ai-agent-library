---
description: Deep review of changes, the codebase, or a module.
agent: orchestrator
---

Run `workflow-review` and dispatch `reviewer` for the requested scope and focus. Default to
local changes with no specific focus. If clean without scope, ask what to review. Use `codebase`
only on explicit request. Any approval requires passing checks and zero confirmed findings.
