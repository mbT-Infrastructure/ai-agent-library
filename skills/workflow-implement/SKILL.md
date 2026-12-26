---
name: workflow-implement
description: >-
    Plan, implement, and review a code, config, docs, or test change. Use when the user asks to
    build, fix, refactor, migrate, or change project files. Do not use for read-only research,
    reviews, or bug hunts.
---

# Workflow: Implement

Change project files through one writer and an independent review.

## Use when

- The user asks for a concrete change to code, config, docs, tests, or infrastructure.
- The change has acceptance criteria that can be verified.

## Roles

- Source writer by scale in `meta.md`: the orchestrator for `direct`, otherwise `implementer`.
- `planner`: explores and returns the non-direct plan. Read-only unless the user requests writing it.
- `reviewer`: reviews the combined result. Read-only.
- `verifier`: verifies a risky or disputed acceptance criterion.

## Artifacts

- `request.md`: verbatim request.
- `direct`: intent and checks in `state.md`.
- Otherwise `plan.md`: goal, context, scope, files, ordered steps, verification, exclusions,
  and `Candidate splits`.
- `report.md`: see phase 5.
- `review-X.md`: review findings.

## Phases

1. Scope
    - Restate the goal and acceptance criteria.
    - Identify constraints, non-goals, and the project's checks.
    - At depth 0, ask about ambiguity before planning.

2. Plan and execute
    - `direct`: record intent and checks in `state.md`, edit and run checks yourself, then go
      straight to review. Skip `planner`, `plan.md`, and `implementer`.
    - Otherwise, give `planner` the goal, constraints and `TASK_DIR`. Save all returned sections
      including `Candidate splits` to `plan.md` unless the user explicitly authorized the planner
      to write it there. Review for completeness, simplicity and alignment with `request.md` and
      `clarify.md`. Request revisions and repeat until approved.
    - Launch one `implementer` at a time. Assign one step or batch adjacent steps in order.
      Have the writer read the full plan once per batch. Split oversized steps sequentially in the
      same task folder rather than spawning a child orchestrator by default.
    - At every scale the writer verifies each step, runs project checks and `static-code-analysis.sh`
      from repo root, then reports files, checks and results before continuing.

3. Review
    - Launch `reviewer` on the combined changes and read the full `review-X.md`. Request full
      results if inaccessible. Verify critical and high findings.
    - A child review covers its slice only. Always review the seams at this node.

4. Verify
    - Compare the diff against `request.md` and either `state.md` (direct) or `plan.md`.
    - Run `git status`; no stray files outside `.agent/` and intended changes.
    - Confirm the project's checks passed and `reviewer` approved.
    - Run the end-to-end or cross-step check that individual steps could not cover.

5. Report
    - Write `report.md` with Summary, Steps, Files changed, Verification, Deviations, Follow-ups.

## Gates

- Only the active writer edits source and fixes confirmed findings or failed checks. Repeat
  review and verification after fixes. Escalate unresolved issues after three review rounds.
- Every acceptance criterion is verified or explicitly marked unverified.
- `reviewer` approval requires passing checks and no confirmed findings at any severity.
  Do not finish without approval.
- Commit, push or change branches only if the plan calls for it and the user explicitly approves.
  Never deploy unless the plan explicitly requires it. For direct work use the recorded intent
  in `state.md` as the plan.

## Splits

Split a step only when it has at least three ordered substeps, touches at least two independently
verifiable areas, is verifiable on its own, and shares no files with a sibling. When in doubt, keep
it a leaf.
