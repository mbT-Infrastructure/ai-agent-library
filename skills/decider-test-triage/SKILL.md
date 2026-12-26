---
name: decider-test-triage
description: When tests fail, route with confidence to fix_code, fix_test, flaky_infra or needs_human to stop fix loops.
compatibility: Requires bash, curl, jq; env AI_API_URL, AI_API_KEY, optional AI_DECIDER_MODEL (default decider)
license: Apache-2.0
metadata:
  endpoint: "${AI_API_URL%/}/systemone (no /v1; strip trailing slash)"
  auth: "Bearer AI_API_KEY (env only, never logged)"
  model: "${AI_DECIDER_MODEL:-decider}"
---

# decider-test-triage

Test-failure triage router. After a test failure, routes the retry loop
deterministically instead of re-asking the primary model each iteration.

## Terminology (read first)

- `decider` has three meanings: (1) the role (this router), (2) the Mapika
  open-weight System One model family name, (3) this task's default `model`
  id alias (`decider`). The endpoint is `$AI_API_URL`-configured; never claim
  it IS TypeSafe or Mapika.
- Question types: `choice` (named options), `score` (ordered levels, returns
  fractional expectation), `noul` (not used by this skill).

## When to use

- Any test/command failure after a code change, before retrying the fix.
- Repeated failures (suspected flaky infra or fix loop).

## Do NOT use

- When failure output is missing: collect truncated logs first; do not call
  with an empty state.

## Inputs to `state` construction

```json
{
  "failing_tests": ["<names>"],
  "output_tail": "<last ~100 lines of failure output>",
  "diff_summary": "<truncated diff of recent change>",
  "attempt": 0
}
```

Truncate output/diffs: total request body MUST be <=32 KiB; 1-8 questions per
call (this skill uses 2). Never paste secrets from logs.

## Questions to ask

- `q_route` (`choice`): `instructions: "Where should the retry go next?"`,
  `criteria: {"fix_code":"production code is wrong, patch it",
  "fix_test":"test/expectation is wrong, update test",
  "flaky_infra":"flaky test or infra, re-run without code change",
  "needs_human":"ambiguous, needs human"}`.
- `q_conf` (`score`): `instructions: "Confidence in the route."`,
  `criteria: ["guess","weak","moderate","strong","certain"]`
  (5 levels, indices 0-4).

From this skill root use a JSON array of test names and a zero-based integer retry count.
Redact all inputs, including the tail and diff. At attempt 3 or higher skip the call and
escalate. Stop on any error.

```bash
set -e
STATE_JSON=$(jq -en --argjson tests "$FAILING_TESTS" --argjson attempt "$ATTEMPT" \
  --arg out "$REDACTED_TAIL" --arg diff "$REDACTED_DIFF" '
  $attempt | select(type=="number" and .>=0 and floor==. and .<3)
  | select(($tests | type=="array" and all(.[]; type=="string")) and ($out | length>0))
  | {failing_tests:$tests, output_tail:$out, diff_summary:$diff, attempt:.}')
QUESTIONS_JSON=$(jq -n '{q_route:{type:"choice", instructions:"Where should the retry go next?", criteria:{fix_code:"production code is wrong, patch it", fix_test:"test/expectation is wrong, update test", flaky_infra:"flaky test or infra, re-run without code change", needs_human:"ambiguous, needs human"}}, q_conf:{type:"score", instructions:"Confidence in the route.", criteria:["guess","weak","moderate","strong","certain"]}}')
scripts/decide.sh --state "$STATE_JSON" --questions "$QUESTIONS_JSON" > resp.json
```

## Thresholds / decision table

`q_conf` returns fractional `score` expectation in [0,4].

| Condition | Action |
|---|---|
| `attempt >= 3` or invalid count | escalate regardless (cap 3 auto-retries) |
| `route in (fix_code, fix_test, flaky_infra)` AND `conf >= 2.0` | act on route X |
| otherwise, including missing or invalid route or score | needs_human: escalate with redacted logs |

Log route + confidence as the decision receipt.

## Fail-closed + error handling

- Missing env: transport exits non-zero
  (`: "${AI_API_URL:?...}"` / `: "${AI_API_KEY:?...}"`) — treat as
  `needs_human`.
- 401: bad/missing key, do NOT retry. 422: fix `criteria`/schema, no retry.
  429: back off. 529/5xx: already retried via curl flags; escalate.
  Errors print `Bearer <redacted>`, never the key.
- Never `echo $AI_API_KEY`, never `set -x` with the key in env, never write
  the key to disk, logs, or SKILL.md. Endpoint is always
  `${AI_API_URL%/}/systemone` (strip trailing slash, no `/v1`).

## Worked parse example

Use the local retry count. Normalize `resp.json` to `RESULT_JSON` with `route` from
`.answers.q_route.choice` and `score` from `.answers.q_conf.score`. On normalization or jq
failure use `needs_human`.

```bash
jq -ner --argjson attempt "$ATTEMPT" --argjson result "$RESULT_JSON" '
  if ($attempt | type!="number" or .<0 or floor!=. or .>=3) then "needs_human"
  elif ($result.route | .=="fix_code" or .=="fix_test" or .=="flaky_infra")
       and ($result.score | type=="number" and .>=2 and .<=4)
  then $result.route else "needs_human" end'
```
