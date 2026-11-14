# Sessions and Identity

Every number AgentFuse enforces is scoped to a session. `budgets.max_calls: 200`
means two hundred calls *in one session*; a loop window of five means the last
five calls *of one session*; the breaker that trips is one session's breaker. So
"which session is this call part of" is not an implementation detail — it is the
denominator under every limit in `fusepolicy.yaml`, and getting it wrong breaks
enforcement in both directions at once.

That question used to have a protocol-level answer. **The MCP `2026-07-28`
revision removed sessions entirely**: there is no `Mcp-Session-Id` header, no
`initialize` handshake, the protocol is stateless between requests, and every
request carries its own `_meta` envelope. AgentFuse supports both protocol eras
(`legacy`, `2024-10-07` … `2025-11-25`, and `modern`, `2026-07-28` and later),
so the concept had to be rebuilt in a way that does not depend on the protocol
still having it. This page is that rebuild: what a session is here, how it is
decided in each mode, how honest each answer is, and what goes wrong when it is
wrong.

The short version:

- **In `wrap` mode the answer is exact and boring.** One wrapped child process
  is one downstream connection is one session. No heuristics, identical on both
  eras.
- **Over HTTP the answer is a ladder** of four rungs, tried in order, and only
  the bottom rung is a guess. The tool always says which rung answered.
- **The HTTP ladder is live today; the guarded HTTP gateway is not.**
  `agentfuse serve` runs the ladder on every request and reports the result, but
  it does not forward tool calls. See [what is live today](#what-is-live-today-and-what-is-groundwork).

---

## What a session is here

A session is **one agent working on one task through one AgentFuse instance**,
from the moment it is identified until it ends or falls idle. It is not a
protocol object and it is not persisted anywhere: it is a record the engine
keeps in memory, keyed by a session id, and everything stateful hangs off it.

Concretely, this is what one session owns — the fields of `SessionState` in
`packages/core/src/domain/session.ts`:

| What | Field | Why it is per-session |
| --- | --- | --- |
| **Budget counters** | `counters` — calls, wall-clock duration, estimated tokens, estimated USD, split into args and results | `budgets.*` are per-session limits. Wall clock is `lastActivityAt - startedAt`, not the sum of call durations. |
| **Budget notifications** | `budgetNotified` | So the 50% / 80% / 100% crossings are announced once each, not on every call after the crossing. |
| **The loop window** | `window` — a ring buffer of completed calls, newest last | Every loop rule and the trip report read this window. A window shared between two agents is a window of interleaved noise. |
| **Breaker state** | `breaker` | `closed` / `open` / `half_open` belongs to the agent that tripped it, not to the process. |
| **The pending semantic verdict** | `pendingTrip` | The semantic tier scores off the hot path and leaves a note for that session's next call. |
| **Degradation** | `degraded` — `'sampled'` or `'unavailable'` | A report that says detection was complete when the embedding queue shed load would be a lie about *that* session. |
| **Trip history and in-flight calls** | `trips`, `inFlight`, `errorCalls` | The trip report is built out of these. |
| **Pending approvals** | `pendingApprovals` | Ending a session aborts the humans it was waiting on. |

Trip reports are written per session and name it: the JSON carries `sessionId`
and the rendered header line reads
`<CODE>  session=<id>  <timestamp>  mode=<mode>`. `agentfuse approve --session
<id> --reset` takes a session id for the same reason — the thing it resets is
one session's breaker. See [Budgets](Budgets), [Loop-Detection](Loop-Detection)
and [Trip-Reports](Trip-Reports) for what each of those does with the scope.

---

## `wrap` mode: exact, and that is the point

```
agentfuse wrap --name filesystem -- npx -y @modelcontextprotocol/server-filesystem /srv
```

In this mode the identity question has a factual answer rather than an inferred
one:

1. The agent's MCP client launches `agentfuse wrap` as if it were the server.
   AgentFuse's stdin/stdout **is** that one downstream connection.
2. When the agent opens the connection, AgentFuse spawns the wrapped child and
   mints a **ULID** for the session (`packages/proxy/src/stdio-wrap.ts` —
   `options.engine.ports.ids.next()`, immediately after the upstream client
   connects and the era check passes). A `session_start` diagnostic records the
   id, the era, the server name and the negotiated protocol version.
3. Every `tools/call` on that connection is metered against that id.
4. When the pipe closes, the session ends: `endSession()` computes the totals
   first, then the connections are dropped, and a `session_end` diagnostic
   carries the calls, the error count, the duration, the estimated token and USD
   totals, the final breaker phase and any `degraded` cause.

One child process, one connection, one session. There is nothing to configure,
nothing to guess and no window in which two agents could be confused for one —
because on a stdio pipe there is only ever one agent. **This is identical on
both protocol eras**, which is exactly why `wrap` is the mode the documentation
installs you into: the modern revision removed sessions from the protocol, but
it did not remove the pipe.

`session.key` and `session.idle_timeout` do not apply in `wrap` mode. They are
HTTP settings.

---

## HTTP mode: the resolution ladder

Over HTTP there is no pipe to lean on. Requests arrive independently, and on the
modern era they are stateless by design. So the session has to be read out of
what the requests themselves carry, and `session.key` decides how:

| `session.key` | Behaviour |
| --- | --- |
| `auto` (default) | Run the whole ladder below, in order, first answer wins. |
| `traceparent` | The `traceparent` rung only. Unresolvable means unresolved. |
| `baggage:<name>` | One named baggage member only. `<name>` must match `^[A-Za-z0-9._-]+$`. |
| `connection` | The transport's own id only — `Mcp-Session-Id`, which exists on the legacy era and not on the modern one. This is why it cannot be the default. |

`session.idle_timeout` defaults to `10m` and bounds the bottom rung only.

With `session.key: auto`, this is the order the code actually tries
(`SessionKeyResolver#auto` in `packages/proxy/src/http-serve.ts`):

```mermaid
flowchart TD
    A["Request arrives"] --> B{"traceparent in _meta?<br/>(SEP-414)"}
    B -->|"valid trace id"| B1["session = trace id<br/>source: traceparent · exact"]
    B -->|no| C{"baggage member<br/>tunedness.session-id?"}
    C -->|present| C1["session = that value<br/>source: baggage · exact"]
    C -->|no| D{"Mcp-Session-Id header?<br/>legacy era only"}
    D -->|present| D1["session = header value<br/>source: mcp-session-id · exact"]
    D -->|"no, or modern era"| E{"clientInfo and/or<br/>remote address?"}
    E -->|"either present"| E1["session = remembered id for<br/>sha256(name · version · address)<br/>source: client-address · BEST EFFORT"]
    E -->|neither| F["unresolved<br/>(no session invented)"]
```

### Rung 1 — `traceparent` in `_meta` (SEP-414)

The W3C trace context carried inside the request's `_meta` envelope. The session
id is the **trace id**, so a whole agent task that is already one trace is
already one session, for free.

The parse is strict (`traceIdOf`): the field must be the second of at least four
`-`-separated fields and must match 32 lowercase hex digits, and an all-zero
trace id is rejected — the spec calls it invalid, and accepting it would merge
every badly instrumented caller on the network into one session and one budget.

### Rung 2 — the `tunedness.session-id` member of `baggage`

Also read out of `_meta`. This is the cross-tool chaining contract; see
[the chaining contract](#the-chaining-contract-with-mcpguard) below.

### Rung 3 — `Mcp-Session-Id`, legacy era only

If the request arrived on a legacy-era connection carrying the header, its value
is the session. On the modern era **this rung does not exist**, because the
header does not: `serve` only consults it when `detectRequestEra` says `legacy`,
and honouring it on a modern request would invent a session the protocol says
is gone.

### Rung 4 — best effort: `clientInfo` + remote address

The bottom rung is a guess and is documented as one. The key is
`sha256(clientInfo.name ␀ clientInfo.version ␀ remoteAddress)` — NUL-separated,
because a client name or an address may contain any of the obvious separators
and cannot contain NUL. `clientInfo` comes from
`io.modelcontextprotocol/clientInfo` in `_meta`, or from `initialize` on a
legacy connection. The remote address has to be supplied by the serving entry,
because a web-standard `Request` has no notion of one.

That key is remembered in a map so the same caller lands on the same session id
across requests, and the binding expires after `session.idle_timeout` of
inactivity. Expiry is lazy — compared against an injected clock on the next
resolution, because the proxy holds no timers of its own.

**What this rung cannot do:** two agents behind one NAT running the same client
build are one session, and therefore share one budget and one loop window. An
agent that idles longer than `session.idle_timeout` and comes back is a new
session with fresh counters. Neither is a bug; both are what "best effort"
means, and they are the reason the resolution is labelled rather than hidden.

### When nothing resolves

`resolve()` returns `undefined`. It does **not** mint a fresh id to paper over
the gap — metering a call against a session that exists only for that call turns
every budget into no budget. The caller refuses the request instead. For a
strict `session.key` that resolves to nothing, that rejection belongs to the
serving entry, which is P1.

### HTTP headers are deliberately not a source

`traceparent` and `baggage` arriving as HTTP **headers** are not read. The ladder
lives in `_meta`, and a second source would mean two answers to "which session
is this" with no rule for which wins. A test pins this.

---

## Why `Mcp-Session-Id` sits below `baggage`

This is the one ordering in the ladder that looks backwards at first glance, and
ADR-006 decided it on purpose. The header is a protocol-native, explicitly
declared id; the baggage member is a convention two tools agreed on. Yet the
convention wins.

The reason is scope. **The baggage member names one session for the whole
chain; `Mcp-Session-Id` names only that one transport hop.** When AgentFuse sits
inside a chain — behind McpGuard, behind a load balancer, behind another
proxy — the outermost component is the one that saw the agent. Its resolution
is the one that spans the chain. An inner proxy that preferred its own
transport's id would meter the same task under a different name at each hop, and
chaining would stop meaning anything the moment both signals were present.

So an inner proxy **adopts** the outer proxy's answer rather than asserting its
own. That is the whole content of the decision.

It still sits **above** the best-effort rung, and for the mirror-image reason:
`Mcp-Session-Id` is something a client explicitly declared, while the bottom
rung is something AgentFuse inferred from a name and an address. A declaration,
even a hop-scoped one, beats an inference.

> **Note for readers of the ADR history.** ADR-006's ladder ordering was
> amended on 2026-09-16 to match this reasoning, and the code comment in
> `http-serve.ts` that still says the ADR "reads the other way round" predates
> that amendment. The implemented order is the one shown on this page.

---

## The chaining contract with McpGuard

**McpGuard** is the sibling tool in the same platform — an MCP security proxy
that scans for prompt injection, masks PII, pins server manifests and keeps a
tamper-evident audit log. Its own requirements
document puts loop and budget enforcement out of its scope and names AgentFuse,
and says the two tools can be chained. When they are, they need to agree about
sessions, or one collector sees two unrelated stories about one task.

The contract is one baggage member:

```
tunedness.session-id
```

exported as `SESSION_BAGGAGE_KEY` from `@tunedness/agentfuse-proxy`. The convention is:

1. **The outermost proxy resolves the session** — by whatever means it has —
   **and injects the member** into the `_meta` it passes inward.
2. **Every inner proxy adopts it.** For AgentFuse that adoption is rung 2 of the
   ladder above, and it is why rung 2 outranks rung 3.

Both tools also emit into the same `tunedness.*` OTLP attribute namespace, so
`tunedness.session_id` correlates them in one collector even with no trace
context on the wire. See [Telemetry](Telemetry).

**Where this convention will live.** It is a constant in AgentFuse's proxy
package today. The umbrella's telemetry decision (Tunedness ADR-003) says the
shared schema will be published as a separate contract package under
`Tunedness/`; when it ships, the home of `tunedness.session-id` is there, next
to the event names, rather than in either tool's source. Until then, treat
AgentFuse's exported constant as the reference spelling.

One honest caveat about today's implementation: AgentFuse **reads** the baggage
member but does not itself inject it, because in v0.1.0 it is never the
outermost proxy in a guarded HTTP chain — `serve` forwards nothing. Injection
belongs to the gateway entry and arrives with it.

---

## Exact versus heuristic, and saying which

Three of the four rungs produce an id the caller actually declared; one infers
it. `SessionKeyResolution` carries that difference as a field rather than
leaving it to be guessed:

```ts
interface SessionKeyResolution {
  readonly sessionId: string;
  readonly source: 'traceparent' | 'baggage' | 'mcp-session-id' | 'client-address';
  readonly exact: boolean;   // false only on the bottom rung
}
```

ADR-006's consequence clause is that **a budget which is exact in one mode and
heuristic in another must never look the same**, so `@tunedness/agentfuse-proxy` exports
one function whose entire job is to say so in words —
`describeSessionRegime(resolution)`:

| Rung | The sentence it produces |
| --- | --- |
| `traceparent` | `session from the W3C traceparent trace id (exact)` |
| `baggage` | `session from the tunedness.session-id baggage member (exact, chained from an outer proxy)` |
| `mcp-session-id` | `session from the Mcp-Session-Id header (exact, legacy era only)` |
| `client-address` | `session inferred from clientInfo and remote address, bounded by session.idle_timeout — best effort, not a guarantee` |
| unresolved | `session unresolved: the configured session.key produced nothing for this request` |

### Where that surfaces today

Be precise about this, because it is narrower than it sounds.

**In `serve`, on every request, in two places.** The structured diagnostic line
carries the machine-readable half:

```
http_request  method=tools/call era=modern sessionId=<id> source=traceparent exact=true
```

and the JSON-RPC response carries both halves in `error.data`:

```json
{
  "era": "modern",
  "session": { "id": "4bf92f3577b34da6a3ce929d0e0e4736", "source": "traceparent", "exact": true },
  "regime": "session from the W3C traceparent trace id (exact)",
  "guardedPath": "agentfuse wrap -- <command>"
}
```

When nothing resolves, the diagnostic carries `sessionId=null` and `session` in
the response is `null`, with the `regime` sentence saying so.

**In `wrap`, there is no regime sentence — because there is no ladder.**
`describeSessionRegime` takes a ladder resolution, and `wrap` does not run one.
What `wrap` shows instead is the session itself: the ULID in the `session_start`
and `session_end` diagnostics, and `session=<id>` in every trip report. The
exactness is structural rather than reported.

**Trip reports do not currently carry a regime field.** `TripReport` has
`sessionId`, `mode`, the trigger, the counters and the recent calls — it does
not have a `session.source` or `session.exact`. Today that costs nothing,
because every report is written by `wrap`, where the regime is always exact. It
is the obvious thing to add alongside the P1 gateway, when a report can come
from a heuristic session for the first time.

---

## What is live today, and what is groundwork

This matters more than usual here, because the ladder is finished and the thing
it was built for is not.

**Live and exercised against real traffic.** `agentfuse serve` binds a real HTTP
endpoint — default `127.0.0.1:8765/mcp`, loopback rather than `0.0.0.0` — loads
the policy exactly as `wrap` does, and runs the full ladder on **every**
request, reporting the rung in the response and in the diagnostics as shown
above. `GET /healthz` reports the effective policy. It shuts down on `SIGINT` /
`SIGTERM`, clearing the resolver's bindings.

**Not live: the guarded gateway.** Per ADR-008, `serve` in v0.1.0 is **not** a
guarded MCP gateway and does not pretend to be one. It does not forward tool
calls. Every MCP method is answered with a JSON-RPC `-32601` that names the
session it resolved and points at `agentfuse wrap`; a message with no `id` gets
`202`; `GET` and `DELETE` on the MCP path get `405`. The limits are stated in
`--help`, in the startup line, and in **every single response**, so nobody
deploys it and believes they are covered.

The reason is structural, not a matter of effort. Guarding traffic needs one
upstream MCP connection per downstream connection — multiplexing callers onto
one upstream would quietly break sampling, elicitation, roots and multi-round-trip
requests, because on the legacy era the server pushes those without naming the
caller. Over HTTP the SDK's entry builds a server instance per HTTP request, and
its factory context carries the HTTP `Request` but not the parsed `_meta`, so
the `_meta` rungs can only be read while a request is being *handled*. A correct
gateway therefore needs an upstream connection pool keyed by the session this
ladder resolves — a design that deserves its own decision record, and is
deliberately post-v0.1.0.

So the honest summary is: **the ladder is proven, the gateway is P1.** What
`serve` is good for today is proving the endpoint is reachable through your proxy
or load balancer, and seeing which rung your agent's requests actually resolve to
*before* a budget depends on it. Its command line is already the one the gateway
will take, so a configuration written today keeps working.

**Protection lives in `wrap` mode.** Install it there. See
[Installation](Installation) and [CLI](CLI).

---

## What breaks when identity is wrong

This is the practical reason an operator should care, and the failure is
asymmetric: the two directions break enforcement in opposite, equally useless
ways.

### Fused together — two agents sharing one session

One agent's traffic consumes another's budget. `max_calls: 200` is reached after
a hundred calls each, and the agent that gets halted is whichever one happened to
make call 201 — not the one that misbehaved. Loop windows interleave: five calls
from two agents doing sensible, different work can look like one agent
oscillating, and the semantic window scores a similarity that belongs to neither
of them. A breaker tripped by agent A halts agent B. Trip reports name a session
that is really two, so the "last 20 calls" are a shuffled deck and the report
cannot be read.

The symptoms to watch for: budgets exhausted much earlier than the call volume
of any single agent explains, and `warn`-mode `would_trip` lines whose recent
calls do not look like one task.

### Split apart — one agent spread across many sessions

Strictly worse, because it fails silently. Every session's counters start at
zero, so `max_calls`, `max_duration`, `max_tokens_estimated` and
`max_usd_estimated` are **never reached** — the exact overrun the tool exists to
stop runs to completion with the breaker sitting at `closed`. Loop windows never
fill: `loop_detection.window: 5` with `min_calls: 5` needs five calls in one
session, and an agent split across sessions of two or three calls produces no
window for any rule to score. The deterministic rules go the same way — three
identical calls spread over three sessions are one call each.

The symptoms: an agent that visibly loops while AgentFuse reports nothing, no
trip reports at all under load, and `session_start` lines (or `http_request`
`sessionId` values) appearing far more often than tasks actually start.

### Which is likelier where

| Mode | Fusing risk | Splitting risk |
| --- | --- | --- |
| `wrap` (stdio) | None — one pipe, one agent. | None — the session ends with the pipe. |
| HTTP, rungs 1–3 | Only if callers share a trace id or baggage member that is coarser than a task. | Only if the chosen signal is *finer* than a task — e.g. a `traceparent` minted per request rather than per task. |
| HTTP, rung 4 | Real: shared NAT plus identical client name and version. | Real: a task that idles past `session.idle_timeout`; also a client whose reported version changes mid-task. |

The operator's lever is `session.key`. If your agent already propagates W3C
trace context per *task*, `session.key: traceparent` makes the scope exact and
makes an unresolvable request an error rather than a guess. If AgentFuse sits
inside a chain, `session.key: baggage:tunedness.session-id` pins it to the
chain's answer. Either way, run `serve` first and read the `regime` line before
you trust a budget to it.

---

## See also

- [Budgets](Budgets) — what the counters measure, and what is exact versus estimated
- [Loop-Detection](Loop-Detection) — what the per-session window is used for
- [Trip-Reports](Trip-Reports) — what a report says about its session
- [Approvals](Approvals) — `--reset` takes a session id
- [Telemetry](Telemetry) — `tunedness.session_id` as the correlation key
- [Configuration](Configuration) — the `session` block in `fusepolicy.yaml`
- [CLI](CLI) — `serve` flags, and the exit codes
- [Design-Decisions](Design-Decisions) — ADR-006 and ADR-008 in full
- [Architecture](Architecture) — where `http-serve.ts` sits in the package graph
- [Glossary](Glossary) — era, session, regime
- [README](https://github.com/Tunedness/AgentFuse/blob/main/README.md) — the quickstart
