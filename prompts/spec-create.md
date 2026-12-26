---
description: Interview the user into an agreed Spec.md
agent: orchestrator
---

Use `clarify` to confirm requirements. In `workflow-implement`, have the active writer
(orchestrator for direct work, otherwise `implementer`) create or update a detailed `Spec.md`.

Have the independent read-only `reviewer` check completeness, consistency and testability during
implementation review. Only if a separate merged report is required, run `workflow-review`
at that stage on the written `Spec.md`. Return confirmed findings to the active writer.
After fixes repeat review and verification, refreshing any merged `review.md`.

Request:
