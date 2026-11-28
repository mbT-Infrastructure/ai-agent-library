---
description: Continue an aborted session as if it never stopped
---

You were interrupted. The interruption cause is resolved. Resume where you left off.

- No history? Stop and ask for a transcript, don't guess.
- Reconstruct: request, done steps, in-flight step, subagents, pending gate.
- Verify claimed writes. Interrupted writes may be partial.
- Resume the earliest incomplete action. Re-run checks invalidated by the stop.
- Subagents: resume the subagent. If resume fails, re-dispatch with brief done/remaining.
- Never re-ask or redo settled work.
- Honor unpassed gates.
