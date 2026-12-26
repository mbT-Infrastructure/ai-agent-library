---
description: Prepare handoff to a fresh session
---

Prepare a handoff so a fresh session can continue the work.

- Preserve verbatim inputs and link child reports unchanged. Flag stale evidence.
- Only the owning parent updates `TASK_DIR/state.md` with completed steps, the in-flight step,
  open questions, pending decisions, unpassed gates and the next action with artifact links.
  Children update only assigned artifacts and send blockers and status to the parent.

This session will end after the handoff.

Answer with:

1. A minimal summary of the current state
2. A 1-3 sentence initial prompt that names the task dir, tells the new agent to read
   `TASK_DIR/state.md` and `meta.md` first, and continues where you left off.
