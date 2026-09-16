# Budgets

A budget is per session and cumulative. Four dimensions, and **two of them are
exact while two are estimates** — the split is structural, not an implementation
detail that a later release tidies away.

The [README](https://github.com/Tunedness/AgentFuse/blob/main/README.md) states
the honesty rule in one table. This page is the arithmetic behind it: where each
number comes from, what it cannot see, when it is announced, and what survives a
reset.

## The structural fact

AgentFuse stands on `tools/call`. It sees the arguments going into a tool and
the result coming back, and that is the whole of its view. It never sees:

- your system prompt,
- the model's completion,
- reasoning tokens,
- any turn that called no tool at all.

So every token and dollar figure it produces measures exactly one thing: **the
content your tools injected into the context**. It is a lower bound on real
usage, sometimes by a very large factor — a long agent run whose tools return
short answers can burn most of its money in places AgentFuse is not standing.

This is ADR-007, and the decision it records is that the gap gets written down
rather than papered over. The naming convention is the mechanism: **every
estimated quantity carries the `_estimated` suffix**, bindingly, in the policy
schema, in the trip report JSON, in the rendered report, in the agent-facing
refusal text, and in the OTLP attribute names. There is no surface on which an
estimate is spelled like a measurement.

| Limit | What it is | Where the number comes from |
| --- | --- | --- |
| `budgets.max_duration` | **Exact.** Wall clock since the session started. | `now - session.startedAt` |
| `budgets.max_calls` | **Exact.** Settled forwarded `tools/call` count. | a counter incremented once per completed call |
| `budgets.max_tokens_estimated` | An estimate of **tool I/O only**. | a real BPE tokenizer, see below |
| `budgets.max_usd_estimated` | That estimate × the `pricing` table you declared. | your numbers, not ours |

## Lead with `max_duration` and `max_calls`

These are the anchor limits. Documentation, examples and your own first policy
should reach for them first, and you can trust them the way you trust a
stopwatch.

**`max_duration` is wall clock from the session's start, not the sum of time
spent inside tools.** That is what somebody who writes `max_duration: 30m`
means: "do not let this agent run for half an hour". A session that spends
twenty-nine minutes thinking and one minute in tools has spent its budget. The
guard computes `now - startedAt` on every call, so the clock runs while the
agent is idle, while it is waiting for a human to answer an approval, and while
it is doing nothing at all.

**`max_calls` counts calls that actually happened.** The counter is incremented
when a call settles — after the wrapped server answered, or failed — so a call
the breaker refused does not consume budget, and a call that errored does. That
is the honest reading: the fuse charges you for work the server did, not for
requests it stopped.

Both are metered against the ceiling *before* the call is forwarded, so a
session with `max_calls: 200` forwards 200 calls and refuses the 201st with
`BUDGET_CALLS`. Setting a limit to zero or a negative number switches that
dimension off entirely — which is the supported way to disable the dollar gauge,
since `max_usd_estimated: 0` is valid.

### Defaults, as the schema actually has them

```yaml
budgets:
  max_duration: 30m
  max_calls: 200
  max_tokens_estimated: 400000
  max_usd_estimated: 5
  on_exceeded: require_approval
```

`agentfuse validate` prints the resolved values for whatever policy you
actually have, including the defaults it filled in, so you never have to trust a
document about this:

```
  budgets (per session)
    max_duration            30m   exact
    max_calls               200   exact
    max_tokens_estimated    400000   floor estimate of tool I/O only
    max_usd_estimated       $5.00   floor estimate, at $3/$15 per Mtok
    on_exceeded             require_approval
```

> The schema's default for `on_exceeded` is `require_approval`, not `halt`. The
> root README's annotated policy block shows `halt` on that line; `validate` is
> the authority, and the value above is what `version: 1` on its own resolves
> to. Set it explicitly if it matters to you — which it does, because
> `require_approval` with no approval channel configured resolves to a denial,
> and with one it stops to ask a human.

## How `max_tokens_estimated` is actually computed

Not `bytes/4`. The character heuristic was calibrated on prose, and what crosses
a `tools/call` boundary is source code, diffs and JSON — payloads where a
minified blob or a run of punctuation approaches one token per character. A
budget whose error depends on what the agent happens to be doing is not a
budget, so the CLI injects a real tokenizer:

- **`gpt-tokenizer`, `o200k_base` encoding.** The tokenizer's identity is part
  of the record: it reports itself as `gpt-tokenizer:o200k_base`, and the
  `policy_loaded` diagnostic line prints it at startup.
- **Special tokens cannot throw.** `<|endoftext|>` inside a file an agent is
  editing is entirely ordinary text, and counting runs synchronously on the
  proxy's response path — a throw there would turn "this file contains a string"
  into a failed tool call. Every special marker is moved out of the library's
  disallowed set.
- **And it still must not throw.** Anything else the library objects to falls
  back to the byte heuristic rather than propagating. The fallbacks are counted,
  so a run whose figures are half heuristic can say so instead of quietly
  reporting a worse number under a better name.

The two sides of a call are measured differently, and the difference is worth
knowing:

- **Arguments are tokenized in full**, over the normalised argument string —
  the same canonical serialisation the loop fingerprint uses.
- **Results are extrapolated.** The proxy keeps a summary of at most 512
  characters (the result's text content, or its `structuredContent` serialised)
  plus the result's total byte size. The token count is the summary's observed
  token density scaled by `resultBytes / summaryBytes`. When there is no summary
  to measure at all, it falls back to `resultBytes / 4`.

So `max_tokens_estimated` is a floor estimate built from an exact count on one
side and a density extrapolation on the other. Both are reported separately —
the report shows `args+results`, e.g. `16+48` — because input and output are
priced differently and because the split tells you which direction is costing
you.

## How `max_usd_estimated` derives from `pricing`

A `tools/call` proxy cannot know which model is running behind your agent. It
never sees a model name, a provider, or an API response. So the dollar figure
needs a number you supply:

```yaml
pricing:                        # USD per million tokens — your numbers
  input_per_mtok_usd: 3
  output_per_mtok_usd: 15
```

Argument tokens are priced as input, result tokens as output. The running total
is rounded to six decimal places when it is written into a trip report. Change
your model, change these two numbers; nothing in AgentFuse will notice on your
behalf.

Use the estimate as a tripwire — "something is very wrong with this session" —
never as an invoice. Every surface that prints it prints the caveat beside it as
plain text: `~ tool-I/O floor estimate, not LLM usage`.

## The 50% / 80% / 100% notices

Every dimension is checked against three fractions of its limit on every call,
and **each crossing is announced exactly once per session per dimension**. The
session remembers which ones it has already reported, keyed
`"<dimension>:<fraction>"`, because repeating the 80% warning on every
subsequent call trains an operator to ignore it.

A crossing emits a `tunedness.budget_event` (see [Telemetry](Telemetry)) with
the dimension, the observed ratio, the value, the limit, and what the engine did
about it: `warn` for the 50% and 80% notices, and `deny` at 100% unless
`on_exceeded: warn`.

Two details you will see in real output. The dimension names carry the suffix —
`tokens` becomes `tokens_estimated`, `usd` becomes `usd_estimated`, while
`calls` and `duration` do not. And **`ratio` is the ratio observed at the moment
of the crossing, not the threshold**: a session that jumps from 2 of 4 calls
straight to 4 of 4 has skipped past 80% without ever being at 80%, and both
notices fire on the same call with `ratio` of `1`:

```
tunedness.budget_event session=01M2MB1VC6SB… budget.dimension="calls" budget.ratio=0.5 budget.value=2 budget.limit=4 budget.action="warn"
tunedness.budget_event session=01M2MB1VC6SB… budget.dimension="calls" budget.ratio=1   budget.value=4 budget.limit=4 budget.action="warn"
tunedness.budget_event session=01M2MB1VC6SB… budget.dimension="calls" budget.ratio=1   budget.value=4 budget.limit=4 budget.action="deny"
```

A skipped threshold is still reported, so a collector never misses a step; the
`ratio` tells you it was skipped.

## `on_exceeded`

One setting, shared by all four dimensions.

| Value | What happens when a limit is crossed |
| --- | --- |
| `halt` | The breaker goes to `open`. The call is refused, and so is every call after it in this session until a cooldown expires or a human resets it. |
| `require_approval` | The breaker goes to `half_open` and a human is asked about this call — and about every call after it, until enough consecutive approvals close the circuit. See [Approvals](Approvals). |
| `warn` | The circuit is never opened. The decision is annotated, the notice is emitted, and the call is forwarded. |

In `mode: warn` the whole machine runs and nothing is refused: the crossing is
computed, the report object is built and rendered on stderr, and the call goes
through with `wouldTrip: true` on the decision. That is the number you watch
before turning enforcement on — [Trip-Reports](Trip-Reports) explains exactly
what warn mode does and does not put on disk.

The refusal the agent reads has its own variant per dimension, because the
advice that fits a blown token budget is noise for a blown clock. From the
snapshot tests:

```
AgentFuse circuit breaker OPEN — this session has used its whole estimated token budget
(~412,345 of 400,000 tokens_estimated; tool-I/O floor estimate, not LLM usage). No further
tool call will be forwarded.
```

Note that the caveat travels all the way into the model's context. An agent that
reports "we hit the token budget" to a user should not be reporting a number as
if it were the bill.

## What resets, and what does not

This is the distinction ADR-009 turns on, and it is the answer to "does
`agentfuse approve --reset` give the agent its money back".

- **Loop windows reset when the circuit closes.** The history that tripped the
  breaker is dropped — both when enough consecutive approvals close a half-open
  circuit and when an operator closes it by hand — because keeping it would
  re-trip the breaker on the very next call.
- **Budget counters do not reset. Ever.** Not on recovery, not on a human
  reset, not on a cooldown expiring. A budget is a cumulative fact about a
  session, not a transient fault to recover from, and the session's totals are
  what the budget is about.

That asymmetry is what makes `--reset` a safe thing to hand an operator: it
clears the *evidence of a loop*, so the agent gets another run at the problem,
but it does not hand back the session's time, calls, tokens or money. A mistaken
reset costs a few more calls, not unlimited licence.

The one thing that does clear every counter is a new session.

## What a budget covers: how a session is scoped

Budgets are per session, so this is the question that decides what the numbers
mean.

- **`wrap` (stdio) is exact.** One wrapped child process is one downstream
  connection is one session. A ULID is minted when the transport connects and
  the session ends when the pipe closes. No heuristics, nothing to configure,
  identical on both protocol eras. This is why the README's installation
  narrative is built on `wrap`: it is the mode in which `max_calls: 200` means
  precisely two hundred calls.
- **HTTP resolves a configurable ladder**, and the last rung of it is
  documented as best-effort rather than as a guarantee. The tool always reports
  which rung answered. The ladder itself, and the `session.key` setting that
  constrains it, live in [Configuration](Configuration); the vocabulary is in
  [Glossary](Glossary). Note also that `agentfuse serve` does not forward tool
  calls in v0.1.0, so nothing is metered through it — protection lives in `wrap`
  mode.

Sessions are also dropped after `session.idle_timeout`, which means a long-idle
HTTP client can find itself on the other side of a fresh budget. In `wrap` mode
that cannot happen: the session lives exactly as long as the pipe.

## The route to exact numbers

There is one, and it is deliberately **not in v0.1.0**: an optional local
usage-ingest endpoint that an LLM gateway or an agent framework pushes real
usage to, where the reported figures replace the estimates. Until that exists,
no configuration of AgentFuse produces an exact token or dollar number, and any
document that implies otherwise is wrong. See [Roadmap](Roadmap).

## Reading a budget after the fact

Every trip report carries the full budget state at the moment of the trip,
including the limits, so you can tell how close the other dimensions were:

```
  budget      used         limit
  calls       4            4            [██████████]100%
  duration    7ms          30m          [··········]  0%
  tokens ~    36+108       400000       [··········]  0%
  usd ~       $0.00        $5.00        [··········]  0%
  ~ tool-I/O floor estimate, not LLM usage
```

The `~` marks the estimated rows and the caveat sits directly under the table,
not in a footnote somewhere else — ADR-007's rule is that an estimate carries
its caveat where a reader will see it during an incident.
[Trip-Reports](Trip-Reports) has the rest of the report and the JSON behind it.
