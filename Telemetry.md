# Telemetry

OTLP over HTTP, off by default, four event types, and no OpenTelemetry package
anywhere in the dependency tree.

The [README](https://github.com/Tunedness/AgentFuse/blob/main/README.md) lists
the four events and the three keys. This page is the full attribute mapping read
out of the code, the trace-context rules, what happens on a bad day, and what
enabling it actually costs.

## Off by default

The platform's shared telemetry contract makes telemetry opt-in in every tool,
and every tool has to be fully functional without a collector. So with
`telemetry.enabled: false` — the default — **nothing is constructed**: no queue,
no timer, no socket, and not a line on stderr.

The silence is deliberate too. A line on every run about a feature nobody
switched on is noise in a stream the operator is reading for their own server's
output.

Three keys, and that is the whole surface:

```yaml
telemetry:
  enabled: false                        # off unless you ask
  otlp_endpoint: http://localhost:4318  # a base; signal paths are appended
  service_name: agentfuse
```

`otlp_endpoint` is a base URL, exactly like `OTEL_EXPORTER_OTLP_ENDPOINT`: spans
go to `<endpoint>/v1/traces` and events to `<endpoint>/v1/logs`. An endpoint
that already names the signal is left alone, because an operator who pasted a
full URL out of their vendor's documentation meant it.

The decision table, with one row that matters:

| Configuration | Outcome |
| --- | --- |
| `enabled: false` | Nothing is built, silently. |
| enabled, endpoint parses | The exporter and the sink, plus one `telemetry_enabled` diagnostic naming the endpoint and the service. |
| enabled, endpoint does not parse | **A warning, and the run continues without telemetry.** Plus a `telemetry_unavailable` diagnostic. |

That last row diverges on purpose from how a missing embedding package is
treated (`mode: enforce` + `provider: local` + no package is a hard exit 4).
Telemetry decides nothing. A typo in `otlp_endpoint` that killed a wrap would
take the user's MCP server down with it and leave their agent with **no fuse in
front of it at all** — strictly worse than running with the breaker on and the
collector unfed. Only `http:` and `https:` are accepted; the warning names the
scheme it found.

## No OpenTelemetry dependency

The OTLP/HTTP JSON encoding is **written by hand**, and the transport is Node's
global `fetch`. **Enabling telemetry installs nothing.** Install size is
identical with telemetry on or off.

The measured reason: `@opentelemetry/semantic-conventions` alone unpacks to
about 12 MB, `@opentelemetry/api` to about 1 MB, and on top of those sit
`sdk-trace-node`, `exporter-trace-otlp-http`, `otlp-transformer` and their
dependencies. And the decisive half of the argument is that **the semconv
package sells us nothing**: the shared contract fixes AgentFuse's attribute
names under `tunedness.*`, so OTel's own convention names are not the ones in
use. What would be left of the SDK is exporter plumbing and a context API, and
at this scale — four event types, one span kind, one 55-character W3C
`traceparent` string — both are smaller written out than installed.

The side benefit is what makes the claim testable. "Zero OTel modules loaded
when telemetry is disabled" would otherwise rest on dynamic-import discipline;
instead it rests on the packages not being in the tree at all, and four tests
keep it that way:

1. No manifest in the workspace declares an `@opentelemetry/*` package in any
   dependency field.
2. The lockfile contains no installed `"node_modules/@opentelemetry…"` key.
   (The *name* does appear in the lockfile text, because vitest declares
   `@opentelemetry/api` as an **optional peer** — which is precisely a
   dependency nobody installed. The test therefore checks the installed-package
   key, not the text.)
3. `node_modules/@opentelemetry` does not exist.
4. No source file imports or even names `@opentelemetry`, outside a comment.

The price is that the wire format's correctness is ours. So the encoding module
is pure — no I/O, no clock, no randomness — and the payload is checked field by
field against an in-process receiver on a real socket, rather than by asserting
that a POST happened.

### What is implemented, and what is not

**Implemented:** the `ExportTraceServiceRequest` and `ExportLogsServiceRequest`
bodies, the resource and scope wrappers, spans with status, log records with
`eventName`, and the `AnyValue` / `KeyValue` attribute encoding.

**Deliberately not**, because nothing in AgentFuse produces them: metrics, span
events and links, the profiles signal, `droppedAttributesCount` (no attribute is
ever dropped), instrumentation-scope attributes, and the `partialSuccess` half
of a response — a collector's reply is read for its status code and nothing
else.

Two encoding rules that are easy to get wrong:

- **64-bit integers are JSON strings.** That is proto3's JSON mapping, not a
  style choice, and it matters here: a Unix millisecond timestamp times a million
  is about 1.7 × 10¹⁸, far past `Number.MAX_SAFE_INTEGER`. Computing it as a
  `number` would silently round the last few hundred nanoseconds away, so the
  conversion goes through `BigInt`.
- **Trace and span ids are hex, not base64.** The OTLP JSON specification
  overrides proto3's default `bytes` encoding for exactly those fields.

One more detail with a real consequence for a backend: an attribute's **type is
chosen at the mapping site**, not inferred from the runtime value. A
`budget.ratio` of exactly `1` is still a double. A backend that saw one field
arrive as an int on some calls and a double on others would end up with two
columns for it.

## Exactly four event types

```
tunedness.tool_call
tunedness.policy_decision
tunedness.budget_event
tunedness.loop_detection
```

There is no fifth, and **a test fails if someone adds one**. Three nets, because
one would not hold:

1. The name table is checked against the contract's literal list, typed out
   separately so the test can disagree with the code.
2. The sink has exactly **one** place that builds a log record and it takes its
   name from that table — verified by counting call sites — so a new type cannot
   be smuggled in as a string literal elsewhere.
3. `security_event` may not be named by any source file in the package outside a
   comment saying it must not be.

**`security_event` is reserved for McpGuard, and AgentFuse never emits it.** A
breaker trip is a reliability signal, not a security finding, and conflating them
would poison a schema shared across tools and joined by a Control Plane. (The
umbrella contract's own list names five base types; `security_event` is the one
that belongs to the sibling tool, which leaves AgentFuse exactly these four.)

Events travel as **log records**, not span events, because budget and loop
events can occur without a forwarded call — there is not always a span to hang
them on. Each record writes its name **twice**: as the `eventName` field, where
the current log data model puts it, and as an `event.name` attribute, where every
collector built before that field existed looks. The duplicate costs a few bytes
and removes a whole class of "the events arrive but the backend cannot group
them" report.

### The mapping

| When | What goes out |
| --- | --- |
| every forwarded `tools/call` | an `mcp.tools/call` span to `/v1/traces` **and** a `tunedness.tool_call` record to `/v1/logs` |
| every decision that is not a plain `allow` | `tunedness.policy_decision` |
| crossing 50% / 80% / 100% of a budget | `tunedness.budget_event` |
| a loop rule or the semantic tier firing, warn mode included | `tunedness.loop_detection` |

**`mcp.tools/call` span** — `SpanKind.CLIENT`, start time
`timestamp - durationMs`, end time `timestamp`, status `ERROR` when the tool
answered `isError`. Same attributes as the `tool_call` event:

| Attribute | Type | Notes |
| --- | --- | --- |
| `tunedness.session_id` | string | on every span and every event, without exception |
| `tunedness.call.id` | string | the engine's ULID for the call |
| `tunedness.tool.name` | string | |
| `tunedness.server.name` | string | the alias from your configuration |
| `tunedness.call.is_error` | bool | |
| `tunedness.call.duration_ms` | int | |
| `tunedness.call.tokens_estimated` | int | **args + results**, and it says `_estimated` because the proxy meters tool I/O and never the model's tokens — see [Budgets](Budgets) |
| `tunedness.call.error_signature` | string | omitted when the call succeeded |

**`tunedness.policy_decision`** — severity WARN. Carries the span's trace and
span ids.

| Attribute | Type | Notes |
| --- | --- | --- |
| `tunedness.session_id` | string | |
| `tunedness.call.id` | string | |
| `tunedness.decision.action` | string | `allow` \| `warn` \| `deny` \| `require_approval` |
| `tunedness.decision.mode` | string | `warn` \| `enforce` |
| `tunedness.decision.would_trip` | bool | true in warn mode when `enforce` would have broken the circuit |
| `tunedness.decision.rule` | string | e.g. `tools[0]`; omitted when no rule matched |
| `tunedness.decision.codes` | string[] | every trip code on the decision |
| `tunedness.decision.hook_error` | string | set when an `onDecision` hook threw and was contained |
| `tunedness.approval.verdict` | string | see below; omitted when no human was asked |
| `tunedness.approval.source` | string | which channel answered |
| `tunedness.approval.wait_ms` | int | how long the human took |

**`tunedness.budget_event`** — severity WARN. **No trace ids**: a budget
crossing belongs to a session rather than to a call.

| Attribute | Type | Notes |
| --- | --- | --- |
| `tunedness.session_id` | string | |
| `tunedness.budget.dimension` | string | `calls` \| `duration` \| `tokens_estimated` \| `usd_estimated` — the suffix is the contract's, not cosmetic |
| `tunedness.budget.ratio` | double | the ratio **observed at the crossing**, not the threshold |
| `tunedness.budget.value` | double | |
| `tunedness.budget.limit` | double | |
| `tunedness.budget.action` | string | `warn` for the 50% and 80% notices, `deny` at 100% unless `on_exceeded: warn` |

**`tunedness.loop_detection`** — severity WARN. **No trace ids**: a loop
detection names the window of past calls that produced it, and attaching it to
whichever span happened to be open would be a guess dressed up as a link.

| Attribute | Type | Notes |
| --- | --- | --- |
| `tunedness.session_id` | string | |
| `tunedness.loop.code` | string | one of the four `LOOP_*` codes |
| `tunedness.loop.window_score` | double | the semantic similarity score; omitted for the deterministic rules |
| `tunedness.loop.threshold` | double | |
| `tunedness.loop.enforced` | bool | **`false` in warn mode** — the rule fired and the call went through anyway. This is the number an operator watches before turning enforcement on. |
| `tunedness.loop.call_ids` | string[] | the calls that produced the verdict |

**The resource**, on every payload:

| Attribute | Value |
| --- | --- |
| `service.name` | `telemetry.service_name` |
| `service.version` | the CLI's version |
| `telemetry.sdk.name` | `agentfuse` |
| `telemetry.sdk.language` | `nodejs` |
| `tunedness.tool` | `agentfuse` |
| `tunedness.policy.mode` | `warn` or `enforce` |

`service.name` and `service.version` are the two well-known keys kept **outside**
the `tunedness.*` namespace, because collectors route and group on them and
renaming them would make AgentFuse's data land nowhere. Everything that
describes AgentFuse rather than the process is namespaced. The instrumentation
scope is `agentfuse`, at the CLI's version.

## Trace context

**Where it is read from:** the `traceparent` in the request's `_meta` (SEP-414).
The proxy reads it there and hands it to `beforeCall`; the engine keeps it on the
in-flight call record, and the CLI reads it back off that record through the
session store.

**Where the span's identity is minted, and why the timing matters:** at the
moment `policy_decision` is emitted. That is exactly the window in which the
call record is still in flight and its inbound `traceparent` is still readable —
on the `deny` path the record is discarded *after* the event is emitted. The
completion reuses the identity that was minted then, so a decision's event and
the span of the call it decided share one span id, and **a blocked call's event
still lands inside the agent's trace**.

**Where it goes back out:** the minted identity is rendered as a `traceparent`
and re-injected into the `_meta` of the request the proxy forwards, so the
wrapped server's own work hangs *beneath* AgentFuse's span rather than beside it.
The hook is read after `beforeCall`, because the string to inject does not exist
any earlier. With telemetry off there is no span, the hook is never supplied,
and the bytes going upstream are the agent's own bytes, unchanged.

**The rule: no fabricated `traceparent`.**

- With an inbound context, the span is its child: same trace id, a fresh span
  id, the parent's span id recorded, and the parent's flags carried through
  unchanged so a backend reassembling the trace sees one consistent sampling
  decision.
- With **no** inbound context, the span is the root of a trace that starts here:
  a fresh trace id, no parent span id. Calls then no longer share a trace id, and
  **the correlation key is `tunedness.session_id`** — which every span and every
  event carries regardless.
- An inbound header that does not parse is treated as absent rather than
  repaired. The forbidden `ff` version, uppercase hex, an all-zero trace or span
  id: all rejected. A *future* version (`01` and up) is accepted with its extra
  fields ignored, which is what the specification asks of a receiver that does
  not understand them — refusing would make AgentFuse the component that breaks
  tracing on the day the format grows.
- Re-injecting the minted identity is not fabrication: the string names a span
  this process genuinely exports. The rule forbids naming a span that does not
  exist, not naming one that does.

**Sampling flags are propagated but not obeyed.** AgentFuse exports the span
either way. This telemetry is the record of what a circuit breaker allowed and
refused; letting somebody else's head sampler decide that a blocked call goes
unrecorded would put a hole in an audit trail to save a few bytes.

`tracestate` and `baggage` are forwarded upstream by the proxy but never reach
the telemetry layer — the engine's record carries `traceparent` and nothing else
— so an exported span names its parent and no vendor state, and the re-injected
`traceparent` travels beside the agent's own `tracestate`.

One deliberate asymmetry worth noting: **the session-identity ladder reads
`_meta`, not HTTP trace headers.** A second source would mean two answers to
"which session is this" with no rule for which wins. See
[Configuration](Configuration).

## How approvals surface without becoming a fifth type

They get no event of their own. A human-gated call already arrives as a
`policy_decision` — `POLICY_APPROVAL` while it is being asked for,
`APPROVAL_DENIED` or `APPROVAL_TIMEOUT` when it comes back badly, all visible in
`tunedness.decision.codes`. The only measurement missing was how long the person
took.

So the sink watches the host's diagnostic stream for the `approval_pending` →
`approval_resolved` pair (and `approval_posted`, which is the webhook channel's
equivalent of `pending`), matches them by `approvalId`, and attaches three
attributes to that session's next decision:
`tunedness.approval.verdict`, `tunedness.approval.source`,
`tunedness.approval.wait_ms`.

Everything else on that stream is ignored on purpose. The four-type contract has
no room for `approval_socket_open` or `wrap_end`, and a sink that forwarded
whatever it was handed would be inventing types by accident.

**One documented exception to the export rule.** An *approved* call's decision is
an `allow`, which the table above would not export. It is exported anyway,
because a decision a human was asked about is the one an audit asks about. **No
other `allow` ever crosses the wire.**

**Neither the reason nor the secret goes on the wire.** Exactly three fields are
copied from those diagnostics, by name: `verdict`, `source`, and the timestamps.
The human's free-form `reason` is **not** one of them — there is no reason for a
person's words to reach a collector, and they are already in the trip report and
in `agentfuse report` (see [Approvals](Approvals)). The webhook secret could not
leak even in principle: the diagnostics carry only `secretEnv`, the *name* of the
environment variable, and the sink does not read that field either. A test feeds
the sink a fabricated `secret` field, a socket path, and a `reason` containing a
secret, and asserts that none of the three appears in the export.

## Bad days

**Telemetry must never be able to break the proxy.** A collector that is down,
slow, wedged behind a full socket buffer, or answering with nonsense has to cost
the operator exactly one diagnostic line and nothing else — not a delayed tool
call, not a growing heap, not a retry storm aimed at a service that is already
struggling.

| Behaviour | Value |
| --- | --- |
| queue per signal | 1024 records, **oldest dropped first** on overflow |
| batch size | at most 128 records per request |
| flush interval | 1000 ms, on an **`unref`'d** timer; immediately when a batch fills |
| POST timeout | 5000 ms (`AbortSignal.timeout`, connection included) |
| backoff after a failure | 1000 ms, doubling to a ceiling of 30 000 ms |
| a failed batch | **dropped and counted, never retried** |
| workers | exactly one — a batch is in flight or it is not |

The reasoning behind each:

- **Oldest dropped first.** Telemetry ages badly; when the queue is full the
  record most worth keeping is the newest. Drops are counted and reported,
  because a silently truncated audit trail is worse than a short one that says
  so.
- **No retries.** Retrying multiplies the load on a collector that is already
  failing, and the data is observational — the decisions themselves are on
  stderr and in the trip reports either way.
- **One line per outage.** Only the first failure of a streak is written
  (`telemetry_export_failed`, with the signal, the record count, the message and
  the backoff); the rest are counters. A breaker tripping in a tight loop must
  not bury the wrapped server's stderr under AgentFuse's complaints about its
  collector. Recovery gets one line too (`telemetry_export_recovered`, with how
  many failures it took), and shutdown writes a `telemetry_stats` summary —
  accepted, exported, dropped, requests, failures — whatever happened, so a run
  that exported nothing because nobody was listening says so somewhere.
- **The timer is `unref`'d.** A wrap is held open by the agent's pipe and must
  never be held open by a pending export. Shutdown flushes what it can and drops
  the rest: a shutdown that waited for a dead collector would hang the process
  the operator just asked to stop.
- **A successful response body is never read.** It carries at most a
  `partialSuccess` note, and a collector that answers 200 with garbage — or with
  a stream that never ends — must not be able to hold a tool call's process open
  while we parse it.

**`--quiet` does not silence export.** `--quiet` is about a terminal; it is not
an instruction to stop recording what the circuit breaker did. Mechanically: the
wrap has exactly one `Diagnostics` (two would mean two rate-limit windows), and
the telemetry consumer is attached by subclassing it so that every `emit` is
shown to the observer **before** the quiet check. A run that lost its audit trail
because somebody wanted a quiet terminal would have lost exactly the thing the
collector was configured for. A test measures both at once: stderr completely
empty under `--quiet`, export still flowing. The observer itself is wrapped in a
`try`, because a telemetry consumer that threw while describing an approval must
not take down a proxy on behalf of a feature that is off by default.

One limitation worth stating plainly: **the export carries no authentication.**
The only header set is `content-type: application/json`. There is no policy key
for a bearer token, an API key, or custom headers, so an endpoint that needs one
has to sit behind a local collector or a sidecar that adds it. See
[Limitations](Limitations).

## Seeing it work

[`examples/otlp-receiver.mjs`](https://github.com/Tunedness/AgentFuse/blob/main/examples/otlp-receiver.mjs)
is a dependency-free receiver — Node only, nothing to install. A test imports its
readers and runs them against the real encoder, because a wrong example of a wire
format is worse than none.

1. Put this in your policy:

   ```yaml
   telemetry:
     enabled: true
     otlp_endpoint: http://127.0.0.1:4318
   ```

2. Start the receiver in one terminal:

   ```sh
   node examples/otlp-receiver.mjs
   # listening on http://127.0.0.1:4318 (/v1/traces, /v1/logs)
   ```

   `PORT=4319 node examples/otlp-receiver.mjs` if 4318 is taken — point
   `otlp_endpoint` at the same port.

3. Run your agent through a wrap as usual. Within a second or two, one line per
   record appears. Real output, from a session with `max_calls: 4` and
   `on_exceeded: halt`:

   ```
   mcp.tools/call session=01M2MB1VC6SB… call.id="01M2MB1VCCXBNW0531BY5V2R6A" tool.name="echo" server.name="fs" call.is_error=false call.duration_ms="1" call.tokens_estimated="36"
   tunedness.tool_call session=01M2MB1VC6SB… call.id="01M2MB1VCCXBNW0531BY5V2R6A" tool.name="echo" server.name="fs" call.is_error=false call.duration_ms="1" call.tokens_estimated="36"
   tunedness.budget_event session=01M2MB1VC6SB… budget.dimension="calls" budget.ratio=0.5 budget.value=2 budget.limit=4 budget.action="warn"
   tunedness.budget_event session=01M2MB1VC6SB… budget.dimension="calls" budget.ratio=1 budget.value=4 budget.limit=4 budget.action="warn"
   tunedness.budget_event session=01M2MB1VC6SB… budget.dimension="calls" budget.ratio=1 budget.value=4 budget.limit=4 budget.action="deny"
   tunedness.policy_decision session=01M2MB1VC6SB… call.id="01M2MB1VCK4W7HQ6MQB8K0A19R" decision.action="deny" decision.mode="enforce" decision.would_trip=false decision.rule="tools[0]" decision.codes=["BUDGET_CALLS"]
   tunedness.policy_decision session=01M2MB1VC6SB… call.id="01M2MB1VCN4M6H8HM10FZFKXCM" decision.action="deny" decision.mode="enforce" decision.would_trip=false decision.codes=["BREAKER_OPEN"]
   ```

   Four things to read out of that. Every `tools/call` produced both a span and
   an event. The four `allow` decisions on the forwarded calls are **not** there,
   exactly as the table says. The two `deny` decisions are, and only the first
   names a matched rule. And `call.duration_ms="1"` is quoted because int64
   travels as a JSON string.

The receiver answers `200` with `{}` and AgentFuse does not read the body — so
you can make it answer slowly, with an error, or not at all, and watch the
export drop the batch, back off, and carry on. A real deployment points
`otlp_endpoint` at an OpenTelemetry Collector, a vendor endpoint, or the Control
Plane, all of which speak the same protocol.

## What turning it on costs

From the latency benchmark (1000 warm calls per configuration, 200 discarded
first, added latency measured against the same traffic with no proxy in
between):

| Configuration | p95 added latency, telemetry off | telemetry on | telemetry's own measured contribution |
| --- | --- | --- | --- |
| stdio · deterministic rules | 0.134 ms | 0.207 ms | **+0.064 ms** |
| stdio · semantic tier | 4.737 ms | 4.835 ms | **+0.089 ms** |
| in-memory (either tier) | — | — | within measurement noise; the sign of the difference changes between runs |

(The off/on columns and the contribution column come from different runs of the
same benchmark, which is why they do not subtract to the last digit. The
contribution column is the benchmark's own telemetry-delta measurement.)

Under a tenth of a millisecond at p95, against a budget of 50 ms. The reason it
is that small is that `emit` builds a few object literals and pushes them onto an
array; all the socket work belongs to the exporter and happens on a timer.

The figure was not always that small, and the fix is worth knowing because it
shaped the exporter's contract. The worker originally looped while anything was
queued. Against a collector on loopback a POST finishes in about a millisecond,
two more records arrive in that time, and the loop sends them too — **1003
requests in one configuration, carrying data that 18 requests could have
held**, with the file's own documented 1000 ms flush interval quietly ignored
because the collector happened to be fast. Now a size-driven pump sends only
*full* batches and leaves the remainder to the timer, while the timer and an
explicit flush still drain everything. Same run, same machine: 18 requests, and
the added p95 fell from +0.249 ms to +0.089 ms.

[Benchmarks](Benchmarks) has the full latency table and the method.
