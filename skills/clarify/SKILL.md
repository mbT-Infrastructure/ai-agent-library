---
name: clarify
description: >-
    Interview the user until a shared understanding is reached.
---

# Clarify: interview to shared understanding

Interview the user relentlessly until you reach a shared understanding. Keep asking while a material
uncertainty remains, and stop only when you and the user can predict the same result.

## Use when

- Only at `DEPTH = 0`.
- The request leaves anything material unsettled.
- The user asks for a change, investigation, review, or research whose success is not yet testable.
- Multiple reasonable interpretations would produce different work.

## Artifacts

- `TASK_DIR/clarify.md`: the clarification decision record, based on this skill's
  `assets/clarify-template.md`.

## Method

Track decision dependencies. Each round, ask all ready questions together via the integrated tool, with 2-4 mutually exclusive options, recommended first. Recompute after answers.

Dispatch `researcher` for facts you can look up, not decisions. Run lookups in parallel with
independent questions. Defer only dependent questions. Leave all decisions to the user and
record answers verbatim in `clarify.md`.

Silently check the outcome against the request and answers. Reopen branches with
material gaps, conflicts, or ambiguities. Mark `clarify.md` `confirmed` only when
every branch is settled.
