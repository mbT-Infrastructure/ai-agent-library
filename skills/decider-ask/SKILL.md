---
name: decider-ask
description: Pick a preference among 2+ caller-defined options in one pass, except test triage or loop control.
compatibility: Requires bash, curl, jq; env AI_API_URL, AI_API_KEY, optional AI_DECIDER_MODEL (default decider)
license: Apache-2.0
metadata:
  endpoint: "${AI_API_URL%/}/systemone (no /v1; strip trailing slash)"
  auth: "Bearer AI_API_KEY (env only, never logged)"
  model: "${AI_DECIDER_MODEL:-decider}"
---

# decider-ask

General preference choice for any 2 (extendable to N) caller-defined options.
Returns a calibrated `choice` pick in one forward pass via the System One
decider.

## Terminology (read first)

- `decider` has three meanings: (1) the role (this gate), (2) the Mapika
  open-weight System One model family name, (3) this task's default `model`
  id alias (`decider`). The endpoint is `$AI_API_URL`-configured; never claim
  it IS TypeSafe or Mapika.
- Question types: `choice` (named options), `noul` ("yes/no" probability in
  [0,1]); `score` (ordered levels) is not used by this skill.

## When to use

- For any A-vs-B (or N-option) "which do you prefer" decision with
  caller-defined options, when none of fixed skills fits.
- When the options, criteria, and context are supplied by the caller at
  call time (no fixed choice set lives in this skill).

| If the decision is … | Use … |
|---|---|
| test-failure triage | `decider-test-triage` |
| continue/stop/loop control | `decider-continue-stop` |
| any other A-vs-B (or N-option) "which do you prefer" with caller-defined options | `decider-ask` (this skill) |

## Inputs to `state` construction

```json
{
  "options": {"A": "<meaning of A>", "B": "<meaning of B>"},
  "context": "<background facts>",
  "goal": "<what the pick is for>",
  "constraints": "<hard requirements>",
  "evidence": "<truncated supporting material>"
}
```

For N > 2, extend `options` with `C…N` keys. Truncate context/evidence:
total request body MUST be <=32 KiB; 1-8 questions per call (this skill
uses 1-2).

## Questions to ask

- `q_pick` (`choice`, REQUIRED): `instructions: "Which option is preferred
  given the state?"`, `criteria`: caller-defined map of 2..N entries
  (`{"A":"<what A means>","B":"<what B means>"}`; extend keys for N>2).
  Caller MUST define criteria per call — no fixed set.
- `q_conf` (`noul`, OPTIONAL): `instructions: "Is the preferred option
  clearly better (vs toss-up)?"`, for confidence signal.

From this skill root, supply the caller's option map as `OPTIONS_JSON`. Stop on any error.

```bash
set -e
STATE_JSON=$(jq -en --argjson opts "$OPTIONS_JSON" --arg ctx "$CONTEXT" \
  --arg goal "$GOAL" --arg limits "$CONSTRAINTS" --arg evidence "$EVIDENCE" '
  $opts | select(type=="object" and length>=2 and all(.[]; type=="string" and length>0))
  | {options:., context:$ctx, goal:$goal, constraints:$limits, evidence:$evidence}')
QUESTIONS_JSON=$(jq -n --argjson state "$STATE_JSON" '
  {q_pick:{type:"choice", instructions:"Which option is preferred given the state?", criteria:$state.options},
   q_conf:{type:"noul", instructions:"Is the preferred option clearly better (vs toss-up)?"}}')
scripts/decide.sh --state "$STATE_JSON" --questions "$QUESTIONS_JSON" > resp.json
```

## Thresholds / decision table

Margin = highest probability minus runner-up. Require one numeric probability in [0,1] per
option, totaling 1 within rounding error. Reject malformed data.

| Condition | Action |
|---|---|
| `margin >= 0.05` AND (`q_conf` absent or `q_conf >= 0.50`) | pick: take the top option |
| otherwise, including missing or invalid probabilities or invalid confidence | ask/escalate, never silently pick |

## Fail-closed + error handling

- Missing env: transport exits non-zero
  (`: "${AI_API_URL:?...}"` / `: "${AI_API_KEY:?...}"`) — treat as
  ask/escalate, do not pick.
- 401: bad/missing key, do NOT retry. 422: fix `criteria`/schema, no retry.
  429: back off. Transport owns retries. Escalate on final 5xx.
  Errors print `Bearer <redacted>`, never the key.
- Never `echo $AI_API_KEY`, never `set -x` with the key in env, never write
  the key to disk, logs, or SKILL.md. Endpoint is always
  `${AI_API_URL%/}/systemone` (strip trailing slash, no `/v1`).

## Worked parse example

Normalize `resp.json` to `RESULT_JSON` with `probabilities` keyed by option and optional numeric
`q_conf` (local convention). Preserve original number literals without jq or float conversion.
This Python 3 example supports up to 36 decimal places. On any failure, including unavailable
Python or lossy normalization, ask/escalate. Use only a successful result.

```bash
OPTIONS_JSON="$OPTIONS_JSON" RESULT_JSON="$RESULT_JSON" python3 - <<'PY'
import json, os
from decimal import Decimal, getcontext

getcontext().prec = 48  # 36 fractional places plus room to sum all options in 32 KiB
def unique(pairs):
    obj = dict(pairs)
    if len(obj) != len(pairs):
        raise SystemExit(4)
    return obj

def probability(x):
    return isinstance(x, Decimal) and 0 <= x <= 1 and x.as_tuple().exponent >= -36

opts = json.loads(os.environ["OPTIONS_JSON"], object_pairs_hook=unique)
result = json.loads(os.environ["RESULT_JSON"], parse_float=Decimal, parse_int=Decimal,
                    object_pairs_hook=unique)
p = result["probabilities"]
conf = result.get("q_conf", Decimal(1))
if not (len(opts) >= 2 and p.keys() == opts.keys() and all(map(probability, p.values()))
        and abs(sum(p.values()) - 1) <= Decimal("1e-12")
        and probability(conf) and conf >= Decimal("0.50")):
    raise SystemExit(4)
first, second = sorted(p, key=p.get, reverse=True)[:2]
if p[first] - p[second] < Decimal("0.05"):
    raise SystemExit(4)
print(first)
PY
```
