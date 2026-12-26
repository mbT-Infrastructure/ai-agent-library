---
name: decider-continue-stop
description: After N tool steps or repeated output, pick continue, verify_then_continue, stop_and_report or escalate.
compatibility: Requires bash, curl, jq; env AI_API_URL, AI_API_KEY, optional AI_DECIDER_MODEL (default decider)
license: Apache-2.0
metadata:
  endpoint: "${AI_API_URL%/}/systemone (no /v1; strip trailing slash)"
  auth: "Bearer AI_API_KEY (env only, never logged)"
  model: "${AI_DECIDER_MODEL:-decider}"
---

# decider-continue-stop

Continuation vs stop / loop detection. Termination control for long agent
runs: decides whether to continue, verify first, stop and report, or
escalate, preventing token burn on stalls and loops.

## Terminology (read first)

- `decider` has three meanings: (1) the role (this controller), (2) the
  Mapika open-weight System One model family name, (3) this task's default
  `model` id alias (`decider`). The endpoint is `$AI_API_URL`-configured;
  never claim it IS TypeSafe or Mapika.
- Question types: `choice` (named options); `score`/`noul` are not used by
  this skill (single-question call). `confidence` may be absent on some
  gateways — tolerate it.

## When to use

- After every N tool steps (e.g. N=5) or when outputs repeat / stall.
- When budget (steps, tokens, time) is running low and scope is unclear.
- Before an unbounded retry or search loop.

## Do NOT use

- As the only stop condition: always combine with a hard step cap.

## Inputs to `state` construction

```json
{
  "steps_done": "<count + 1-line summary each>",
  "last_outputs": "<truncated last 2-3 tool results>",
  "stall_signals": "<repeats, same error, no progress>",
  "remaining_budget": "<steps/tokens left + goal>"
}
```

Truncate aggressively: total request body MUST be <=32 KiB; 1-8 questions per
call (this skill uses 1).

## Questions to ask

- `q_next` (`choice`): `instructions: "Should the run continue or stop?"`,
  `criteria: {"continue":"progress is being made, keep going",
  "verify_then_continue":"uncertain, verify state before continuing",
  "stop_and_report":"done or stalled, stop and summarize",
  "escalate":"blocked, needs human"}`.

From this skill root, check the hard cap and stall override before calling. Stop on any error.

```bash
set -e
STATE_JSON=$(jq -n --arg steps "$STEPS" --arg budget "$BUDGET" \
  --arg last "$LAST_OUTPUTS" --arg signals "$STALL_SIGNALS" '
  {steps_done:$steps, last_outputs:$last, stall_signals:$signals, remaining_budget:$budget}')
QUESTIONS_JSON=$(jq -n '{q_next:{type:"choice", instructions:"Should the run continue or stop?", criteria:{continue:"progress is being made, keep going", verify_then_continue:"uncertain, verify state before continuing", stop_and_report:"done or stalled, stop and summarize", escalate:"blocked, needs human"}}}')
scripts/decide.sh --state "$STATE_JSON" --questions "$QUESTIONS_JSON" > resp.json
```

## Thresholds / decision table

| Condition | Action |
|---|---|
| hard step cap reached or stall count `>= 3` (same result 3x) | `stop_and_report` regardless of response |
| invalid counters, missing/invalid choice or malformed confidence | `stop_and_report` |
| `confidence` present and `< 0.10` | `verify_then_continue` (verify state, then re-ask) |
| otherwise, including absent confidence | act on the returned `choice` |

Single-question call: the returned `choice` (plus `probabilities` if
present) is the signal. Log choice + confidence/probabilities as receipt.

## Fail-closed + error handling

- Missing env: transport exits non-zero
  (`: "${AI_API_URL:?...}"` / `: "${AI_API_KEY:?...}"`) — treat as
  `stop_and_report`.
- 401: bad/missing key, do NOT retry. 422: fix `criteria`/schema, no retry.
  429: back off. 529/5xx: already retried via curl flags; stop and report.
  Errors print `Bearer <redacted>`, never the key.
- Never `echo $AI_API_KEY`, never `set -x` with the key in env, never write
  the key to disk, logs, or SKILL.md. Endpoint is always
  `${AI_API_URL%/}/systemone` (strip trailing slash, no `/v1`).

## Worked parse example

Use local nonnegative integer counts and normalize `resp.json` to `RESULT_JSON` with `choice`
and optional numeric `confidence` in [0,1] (local convention). Never discard invalid confidence.
On normalization or jq failure `stop_and_report`.

```bash
jq -ner --argjson steps "$STEP_COUNT" --argjson cap "$STEP_CAP" --argjson stalls "$STALL_COUNT" \
  --argjson result "$RESULT_JSON" --argjson questions "$QUESTIONS_JSON" '
  $result
  | if any([$steps,$cap,$stalls][]; type!="number" or .<0 or floor!=.)
       or $steps >= $cap or $stalls >= 3 then "stop_and_report"
    elif (.choice | type!="string") then "stop_and_report"
    elif (.choice as $c | $questions.q_next.criteria | has($c) | not) then "stop_and_report"
    elif has("confidence") | not then .choice
    elif (.confidence | type!="number" or .<0 or .>1) then "stop_and_report"
    elif .confidence < 0.10 then "verify_then_continue"
    else .choice end'
```
