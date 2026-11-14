# Trip Reports

What AgentFuse produces at the moment it decides, and how to read it.

There are three artefacts, for three audiences, and they are deliberately
separate:

| Artefact | Audience | Where it goes |
| --- | --- | --- |
| The **refusal** — an `isError` tool result | the model | back to the agent, in its context |
| The **rendered report** — a box-drawn block | a human, right now | the wrap's stderr |
| The **report file** — JSON | a human later, or a script | `report.dir` on disk |

All three come from one object the engine built, and the rendered form has one
renderer shared by the proxy, the `report` command and the test snapshots — a
second implementation would drift within a release. The
[README](https://github.com/Tunedness/AgentFuse/blob/main/README.md) shows the
commands; this page is the content.

## The refusal is a product surface

**It comes back as `isError: true` on a normal `tools/call` result, never as a
JSON-RPC protocol error.** That is precisely what `isError` is in the
specification for: a JSON-RPC error is a transport failure and clients treat it
as one — retry, reconnect, crash — whereas an `isError` result lands in the
model's context as text it can read and act on. The entire point of a circuit
breaker is that the agent *understands* it was refused and changes course; an
exception it never reads cannot do that.

The result also carries `resultType: 'complete'`, explicitly. A refusal is a
*complete* answer: it is not an `input_required` round trip and must never be
auto-fulfilled by a client driver looking for one.

The text is snapshot-tested, and it carries four things:

1. **What happened** — the trip code's situation, and the number that crossed a
   line.
2. **That a retry will not work.** This is the single load-bearing sentence in
   the package. Without it the agent retries the circuit breaker in a tight
   loop, and you have built a second loop on top of the first one you were
   trying to stop. It is one fixed string:
   `Retrying this call unchanged — or with only cosmetic changes to its arguments — will be blocked too.`
3. **Two or three concrete alternatives**, because "stop" is not an instruction
   a goal-seeking agent can follow. They are written in the imperative, with the
   most useful option first; "ask the user" is always on the list and never
   first, because an agent that gives up at the first refusal is as useless as
   one that loops.
4. **Where the report is**, so a human can find out more — the file path when
   one was written, the trip id otherwise.

It runs to roughly 120 tokens. Longer crowds the context the agent needs in
order to recover; shorter stops being actionable.

**There is a separate variant per trip code**, because a blown budget and a
semantic loop are different situations and the advice that fits one is noise in
the other. "Try a materially different strategy" is exactly wrong when the
problem is that the session has run out of money.

### Real examples

An exact-repeat trip, captured from a real `wrap` run against a fixture server:

```
AgentFuse circuit breaker OPEN — you have now made 3 calls with byte-identical arguments (limit 3). The result will not change.

Retrying this call unchanged — or with only cosmetic changes to its arguments — will be blocked too.

Do this instead:
  1. Treat the last result as final and move on to the next step of the task.
  2. If it was not usable, change what you are asking for — a different tool, a different path, a genuinely different question.
  3. If you cannot proceed, tell the user what you tried and what you need from them.

Trip report: /srv/app/.agentfuse/reports/2026-09-16T05-28-03-769Z__01M2MAZEDSKXW8KWFXG0QWVZCN.json
```

The next call in the same session, now hitting the open breaker:

```
AgentFuse circuit breaker OPEN — the breaker is already open from an earlier trip (LOOP_EXACT_REPEAT), with 119998ms of cooldown left. Every tool call in this session is refused until it closes.

Retrying this call unchanged — or with only cosmetic changes to its arguments — will be blocked too.

Do this instead:
  1. Stop calling tools and report what you were trying to achieve when the circuit broke.
  2. Tell the user a human reset (`agentfuse approve --reset`) or the cooldown will reopen the path.
  3. Do not poll the breaker; a call that only checks whether it is closed is itself blocked.
```

Note the third line: an agent that polls the breaker to see whether it has
closed is itself blocked, and it is told so rather than being left to discover
it.

A semantic loop, from the snapshots:

```
AgentFuse circuit breaker OPEN — your last 8 calls are 91% similar to one another on average (limit 83%). The arguments keep changing; the work does not.

Retrying this call unchanged — or with only cosmetic changes to its arguments — will be blocked too.

Do this instead:
  1. Stop varying the arguments and state the sub-problem in words — what specifically is not working.
  2. Change strategy, not wording: a different tool, a different level of abstraction, a different assumption.
  3. Hand the user what you have, plus the one question that would unblock you.
```

A budget, with ADR-007's caveat travelling into the model's context:

```
AgentFuse circuit breaker OPEN — this session has used its whole estimated token budget (~412,345 of 400,000 tokens_estimated; tool-I/O floor estimate, not LLM usage). No further tool call will be forwarded.

Retrying this call unchanged — or with only cosmetic changes to its arguments — will be blocked too.

Do this instead:
  1. Summarise what you achieved and what is left, and hand it back now.
  2. Stop pulling large payloads into context — read narrower slices, or ask for a summary instead of a dump.
  3. Ask the user to raise `budgets.max_tokens_estimated` if the task genuinely needs more.
```

A human denial carries the person's own words, attributed — see
[Approvals](Approvals) for why the attribution is the decision rather than
decoration.

There is one more safety net worth knowing about. `onDecision` is a public
escape hatch and a hook is allowed to raise the action while returning no
reasons at all. Rather than throw — which would hand the agent a JSON-RPC error
and make a misconfigured hook look like a broken server — AgentFuse synthesises
an explanation (`POLICY_DENY` or `POLICY_APPROVAL`, with
`evidence: { rule: "onDecision" }`). A block is always explainable, even when
the explanation is "something upstream of the engine said no".

## The machine-readable payloads

An orchestrator does not have to parse the prose. Two payloads travel with every
refusal.

**`structuredContent`:**

```json
{
  "agentfuse": {
    "trip": {
      "code": "LOOP_EXACT_REPEAT",
      "breaker": "open",
      "reportId": "01M2MAZEDSKXW8KWFXG0QWVZCN",
      "reportPath": "/srv/app/.agentfuse/reports/2026-09-16T05-28-03-769Z__01M2MAZEDSKXW8KWFXG0QWVZCN.json"
    }
  }
}
```

| Field | Always present | Meaning |
| --- | --- | --- |
| `code` | ✅ | the trip code — see the table below |
| `breaker` | ✅ | the breaker phase from the report when there is one; otherwise derived from the action (`deny` → `open`, else `half_open`) |
| `windowScore` | only for a trip that came with a similarity score | the semantic window's score |
| `reportId` | only when the engine built a report | the trip id |
| `reportPath` | only when the host wrote the report somewhere | absolute path |

It is object-shaped on purpose, so that the SDK's `projectCallToolResult` is the
identity on both protocol eras and the proxy never has to call it — calling it on
an already-projected upstream result would double-append the text fallback.

**`_meta`**, under one reserved key:

```json
{
  "io.tunedness.agentfuse/trip": {
    "code": "BREAKER_OPEN"
  }
}
```

It carries `code`, and `reportId` when there is one. Deliberately minimal: it is
a marker for middleware, not a second copy of the payload.

## The trip codes

Fourteen, exhaustive, and safe to switch on.

| Code | What it means | What usually causes it |
| --- | --- | --- |
| `LOOP_EXACT_REPEAT` | The same tool called with byte-identical arguments N times, *and* the results agreeing. | An agent treating a tool as idempotent and re-reading the same thing instead of using the answer. |
| `LOOP_ERROR_REPEAT` | The same error signature N times in a row, with volatile parts masked. | A missing file, a wrong permission, a malformed argument the agent keeps re-sending unchanged. |
| `LOOP_CYCLE` | A→B→A→B or a longer rotation, where no single tool reaches the exact-repeat threshold. | Two attempts undoing each other; a plan oscillating between branches. |
| `LOOP_SEMANTIC` | A sliding window of calls scored as too similar and too stale. | The reworded retry — arguments change every turn, the work does not. |
| `BUDGET_CALLS` | `budgets.max_calls` reached. | A session that simply ran long. |
| `BUDGET_DURATION` | `budgets.max_duration` of wall clock reached. | Same, measured in time — including time spent idle. |
| `BUDGET_TOKENS` | `budgets.max_tokens_estimated` reached. | Large payloads being pulled into context. |
| `BUDGET_USD` | `budgets.max_usd_estimated` reached. | The same estimate, priced by your `pricing` table. |
| `POLICY_DENY` | A `tools` rule with `action: deny` matched. | A standing configuration decision, not a reaction to anything the agent did. |
| `POLICY_APPROVAL` | A rule asked for a human and no approval was granted. | Includes the case where no approval channel could be opened at all. |
| `POLICY_WARN` | A rule with `action: warn` matched. | A tool flagged for review; the call is not stopped by this code alone. |
| `APPROVAL_DENIED` | A human explicitly said no. | Arrives with their reason, attributed. |
| `APPROVAL_TIMEOUT` | Nobody answered within `approvals.timeout`. | The default `on_timeout: deny` then refuses. |
| `BREAKER_OPEN` | The circuit was already open — or half-open, in which case every call needs an approval. | Every call after the one that actually tripped. |

`POLICY_WARN` is not in the original decision record's list. It exists because a
rule may carry `action: warn`, which is neither a denial nor an approval
request, and reusing `POLICY_DENY` for it would make telemetry lie about what
happened.

Four of them are grouped as loop codes and four as budget codes, which is how
[Telemetry](Telemetry) decides what to emit. The detection rules behind the four
`LOOP_*` codes are on [Loop-Detection](Loop-Detection).

## The report file

**The proxy performs no file I/O.** It hands a decision to a `writeReport` hook
and uses whatever path comes back; the CLI owns the directory. That seam is why
`@tunedness/agentfuse-core` can stay pure and why the whole engine is testable without a
filesystem.

- **Where:** `report.dir`, default `.agentfuse/reports`. A relative path
  resolves **against the policy file**, not the process working directory —
  because an MCP client launches your server in a directory you did not choose.
  `agentfuse validate` prints the absolute directory it would use.
- **Naming:** `<trippedAt>__<tripId>.json`, with `:` and `.` replaced by `-`.
  For example
  `2026-09-16T05-28-03-769Z__01M2MAZEDSKXW8KWFXG0QWVZCN.json`. The timestamp
  comes first so a plain lexicographic sort is chronological: `report last` is
  the last name in the directory and does not have to open a single file to find
  out which one is newest. The characters are replaced because Windows refuses
  them in filenames, and a tool that writes reports nobody on Windows can open
  is not writing reports.
- **When:** the call was blocked, **or** a human was asked (either answer) —
  and in both cases only when the engine actually built a report, which means
  only when the breaker tripped. A rule-level `require_approval` that does not
  trip the breaker writes nothing; so does warn mode.

**Writing a report must never fail a tool call.** The hook runs inside the
guarded path, at the moment a call is being refused. A full disk, a read-only
mount or a deleted directory would otherwise turn a clean refusal — the thing
the agent can read and act on — into a JSON-RPC error, which is the exact
failure the refusal exists to prevent. So every path swallows its error, reports
it out of band as `report_write_failed`, and returns nothing; the refusal then
references the trip id instead of a file, which is worse but still works.

### The JSON shape

A real file, from a real run:

```json
{
  "reportVersion": 1,
  "kind": "trip",
  "tripId": "01M2MAZEDSKXW8KWFXG0QWVZCN",
  "sessionId": "01M2MAZEDFSBPGJ64NSNJSY435",
  "trippedAt": "2026-09-16T05:28:03.769Z",
  "mode": "enforce",
  "trigger": {
    "code": "LOOP_EXACT_REPEAT",
    "message": "This is call 3 with identical arguments to echo, and the earlier ones all came back the same (threshold 3). The result will not change. Try a different approach or report the blocker.",
    "evidence": {
      "count": 3,
      "threshold": 3,
      "idempotent": false,
      "fingerprint": "31e55095a8df",
      "callIds": ["01M2MAZEDM0XRTR796PWDTTKK3", "01M2MAZEDRCQ4BT81CTNYMW2C7", "01M2MAZEDSKXW8KWFXG0QWVZCM"],
      "windowSize": 5
    }
  },
  "breaker": { "phase": "open", "cooldown": { "calls": 3, "durationMs": 120000 } },
  "budgets": {
    "durationMs": 5,
    "calls": 2,
    "tokensEstimated": { "args": 16, "results": 48, "note": "tool-I/O floor estimate, not LLM usage" },
    "usdEstimated": 0.000768,
    "limits": { "durationMs": 1800000, "calls": 200, "tokensEstimated": 400000, "usdEstimated": 5 }
  },
  "recentCalls": [
    {
      "id": "01M2MAZEDM0XRTR796PWDTTKK3",
      "tool": "fs__echo",
      "fingerprint": "31e55095a8df08f4fbb1f45cb3ae1d79d8cf9f949d78db2f682558823360a45a",
      "isError": false,
      "durationMs": 1,
      "startedAt": "2026-09-16T05:28:03.764Z",
      "argsPreview": "{\"path\":\"/etc/hosts\"}"
    }
  ],
  "policy": { "sha256": "9d1251a1d69f9deb90efa638212e49ca1be3e829d9886eaf181ce8ed4abef627", "version": 1 },
  "agentfuse": { "version": "0.0.0" }
}
```

Fields not in that example, because they are conditional:

- **`approval`** — `{ verdict: "approved" | "denied" | "timeout", reason?: string }`,
  present when this trip was put to a human. Recorded, never inferred: absent
  unless a gateway actually answered, and present for a granted approval as well
  as a refused one, because that is what an audit asks about.
- **`traceparent`** — the agent's inbound W3C trace context, when the request
  carried one in its `_meta`. Copied, never invented: a fabricated
  `traceparent` would silently corrupt the operator's distributed traces.
- **`trigger.evidence`** — shape varies by code. `count`/`threshold`/`callIds`
  for a repeat rule, `period` for a cycle, `score`/`threshold`/`windowSize` for
  the semantic tier, `dimension`/`value`/`limit`/`ratio`/`estimate` for a budget,
  `remainingMs`/`tripCode` for an open breaker.

`agentfuse` names the version of `@tunedness/agentfuse-core` that wrote the file. The
`0.0.0` above is a local build from source; a published release carries its real
version.

`reportVersion` and `kind` are both checked before a file is rendered, so a
report from a newer AgentFuse is refused rather than rendered by an older
renderer into confident nonsense.

`policy.sha256` is the hash of the compiled policy in force. It is what answers
"was this trip produced by the configuration I think is deployed" six weeks
later; the rendered report shows its first twelve characters.

### The rendered report

```
━━ AgentFuse · circuit tripped ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  LOOP_EXACT_REPEAT  session=01M2MAZEDFSBPGJ64NSNJSY435  2026-09-16T05:28:03.769Z  mode=enforce
  This is call 3 with identical arguments to echo, and the earlier ones all
  came back the same (threshold 3). The result will not change. Try a
  different approach or report the blocker.

  breaker: open  ·  cooldown: 3 approvals or 2m

  budget      used         limit
  calls       2            200          [··········]  1%
  duration    5ms          30m          [··········]  0%
  tokens ~    16+48        400000       [··········]  0%
  usd ~       $0.00        $5.00        [··········]  0%
  ~ tool-I/O floor estimate, not LLM usage

  recent calls (oldest first)
  1  fs__echo                    ok   1ms     {"path":"/etc/hosts"} ×2
  →  fs__echo                    ok   —       {"path":"/etc/hosts"}

  policy sha256=9d1251a1d69f  ·  trip=01M2MAZEDSKXW8KWFXG0QWVZCN  ·  agentfuse 0.0.0
```

Block by block:

- **The header line** — trip code, session id, the ISO timestamp and the mode
  the policy was in. `mode=warn` here tells you at a glance that the call was
  forwarded anyway.
- **The trigger's own message**, word-wrapped to 78 columns. This is core's
  prose for the rule that fired; it is not re-written for the agent or for the
  human separately.
- **The breaker line** — the phase, and what it would take to recover:
  `cooldown.calls` consecutive approvals **or** `cooldown.duration` elapsing.
- **`human: <verdict>`**, with the reason wrapped underneath it, when a person
  was asked. Positioned next to the breaker line because that is what their
  answer moved. See [Approvals](Approvals).
- **The budget table**, with a ten-cell bar and a rounded percentage per
  dimension. The `tokens ~` row shows the `args+results` split. The `~` marks
  the estimated rows and **the caveat sits directly under the table** — an
  estimate has to carry its caveat where a reader will see it during an
  incident, not in documentation nobody opens.
- **The recent-calls list**, oldest first. Consecutive calls with the same
  fingerprint *and* the same error status collapse into one row with a `×N`
  count, which is what makes a loop visible in four lines instead of twenty. At
  most eight distinct groups are shown and anything earlier is reported as
  `…  N earlier call group(s) omitted`. Each row is tool, `ok`/`ERR`, duration,
  and then the argument preview — or the masked error signature when the call
  failed. The `→` row is **the call that was being decided when the breaker
  tripped**: it never completed, so its duration is `—`, and it is included
  because "what was it about to do" is the first question anyone asks.
- **The footer** — the short policy hash, the trip id, and the core version.

It aims to stay under about 25 lines. Somebody is reading this while an agent is
stuck, and anything that does not help them decide what to do next is cut.

In a wrap, this block goes to stderr, preceded by a marker line
(`[agentfuse] {"event":"trip_report","lines":20}`) that tells a reader — or a log
shipper — where the block starts inside a stream of prefixed diagnostic lines.

### `report.recent_calls` and `report.redact_args`

```yaml
report:
  dir: .agentfuse/reports
  recent_calls: 20
  redact_args: false
```

**`recent_calls`** bounds how much history a report carries: `recent_calls - 1`
completed calls plus the one that tripped. Twenty is enough to see a cycle and
small enough that a directory of reports stays greppable. Note that the
*rendered* view elides to eight distinct groups regardless — the JSON keeps
everything, the terminal view keeps it readable.

**`redact_args`** replaces every `argsPreview` in the written report with the
call's fingerprint. Turn it on when the reports will be read by people who should
not see the arguments, shipped off the machine, or attached to a ticket — tool
arguments routinely contain paths, queries, and occasionally worse.

Redaction replaces the preview rather than dropping it, and that choice matters:
a reader can still tell two different calls apart and can still *see a repeat*,
which is the whole content of a loop report, without any argument value leaving
the process. The same switch also reduces what the approval prompt and the
webhook payload show, because the engine is the only place that has seen the raw
arguments and it hands the fingerprint downstream.

Unredacted previews are capped at 200 characters by the engine, with an ellipsis
where they were cut, before any surface sees them; the approval prompt applies a
further 240-character clip of its own. A cap is not redaction — use the switch.

## `agentfuse report`

```sh
agentfuse report list             # what is on disk, newest first
agentfuse report last             # the most recent trip, rendered — the default
agentfuse report <trip id>        # one report, by trip id, filename, or path
agentfuse report last --json      # the stored JSON, untouched
```

| Flag | Meaning |
| --- | --- |
| `--dir <path>` | Where the reports are. Skips loading a policy entirely. |
| `--policy, -p <path>` | The policy to read `report.dir` from. |
| `--limit, -n <n>` | How many rows `list` shows. Default 20. |
| `--json` | Print the stored JSON instead of the rendered report. |

`list` output:

```
1 trip report(s) in /srv/app/.agentfuse/reports:

  2026-09-16T05:28:03.769Z  LOOP_EXACT_REPEAT  session=01M2MAZEDFSBPGJ64NSNJSY435  01M2MAZEDSKXW8KWFXG0QWVZCN

  agentfuse report <trip id>   to read one
```

**Its stdout belongs to the human who asked.** `report` is not in the proxy
path, so unlike `wrap` it may write there — and it writes the rendered block
directly, with no diagnostic prefix and no marker line, so
`agentfuse report last > incident.txt` produces a file containing exactly the
report. `--json` hands over precisely the document core wrote, with nothing
wrapped round it, for a script or an upload.

Two small robustness behaviours: a file that will not read is **listed** as
`UNREADABLE` rather than aborting the listing — the directory is yours, it may
hold a truncated write or a report from a newer build, and refusing to show the
other nine hundred is the wrong trade during an incident. And a directory that
does not exist holds no reports, which is a fact rather than an error.

## What `warn` mode produces

This is the mechanism for measuring your own false-positive rate before you
enforce anything, so it is worth being exact about what it does.

In `mode: warn` the full machine runs. Every guard is evaluated, the breaker
state machine moves, the report object is built, and **the call is forwarded
anyway**. The decision carries `wouldTrip: true`, and:

- The rendered report is written to **stderr**, with `mode=warn` in its header,
  exactly as in `enforce`.
- A countable line is emitted per would-be trip:

  ```
  [agentfuse] {"event":"would_trip","sessionId":"01M2MB12D60984JN9WXKB7FWFP","tool":"echo","codes":["LOOP_EXACT_REPEAT"]}
  [agentfuse] {"event":"would_trip","sessionId":"01M2MB12D60984JN9WXKB7FWFP","tool":"echo","codes":["BREAKER_OPEN"]}
  ```

  Note the second and third lines: because the breaker genuinely moves in warn
  mode, the calls after a would-be trip report `BREAKER_OPEN` — and are still
  forwarded. Count the distinct trips, not the lines.
- Telemetry, if enabled, carries the same fact twice:
  `tunedness.decision.would_trip: true` on the `policy_decision`, and
  `tunedness.loop.enforced: false` on the `loop_detection`. See
  [Telemetry](Telemetry).

**No report file is written in warn mode.** Verified against a real run: the
file is written only for a call that was actually blocked or one a human was
asked about, and warn mode is neither. `agentfuse report list` after a warn-mode
session reports an empty directory.

So the thing you count on your own traffic is the `would_trip` stream on stderr,
and the thing you read to understand a particular would-be trip is the report
block printed beside it. If you want the trips on disk, turn telemetry on and
collect them, or run a short `enforce` window deliberately. This is the one
place where the honest answer differs from the obvious one, and it is worth
knowing before you plan a measurement.
