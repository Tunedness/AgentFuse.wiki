# Glossary

The vocabulary AgentFuse's documentation, reports and log lines assume. Each
entry is one breath long and points at the page that goes deeper.

---

### Anchor limit

A budget dimension AgentFuse can measure exactly: `max_duration` (wall clock,
`now - startedAt`) and `max_calls` (forwarded `tools/call` count). Documentation
and examples reach for these first, because the other two dimensions are
estimates. → [Budgets](Budgets)

### Answer staleness

The second axis of the semantic score: for each call in the window, the fraction
of its answer's distinct tokens that also appear in *some other* answer in the
same window, averaged over the window. It is a token-overlap statistic, not
another embedding — no model call, exactly reproducible, and legible in a report
("the last six answers contained nothing you had not already been shown"). Ten
pages of search results share only boilerplate and score low; an agent retrying
the same failing write scores 1. An **empty answer counts as fully stale**, so
the silent-tool loop is not the one case the tier cannot see. →
[Loop-Detection](Loop-Detection)

### Argument normalization

Turning "the same call" into "the same string" before fingerprinting: request
ids, trace ids, span ids, nonces, idempotency keys, CSRF tokens and ETags are
replaced wholesale; UUIDs, timestamps, epoch-looking integers, long hex runs and
JWTs are masked by shape; very long strings collapse in the middle. Masks are
narrow on purpose, because over-masking collapses distinct calls into one
fingerprint and halts an agent that was making progress. **`cursor` is never
masked at any depth** — a changing pagination cursor is evidence of progress. →
[Loop-Detection](Loop-Detection)

### `baggage`

The W3C propagation header/field carrying key-value context along a trace. In
AgentFuse it is read from a request's `_meta`, never from an HTTP header, and
only one member matters: `tunedness.session-id`. → [Architecture](Architecture)

### Breaker phases: `closed` · `open` · `half_open`

The circuit breaker's per-session state. **`closed`** is healthy and calls flow.
**`open`** denies everything, retaining the reason that opened it for every
subsequent denial. **`half_open`** lets calls through one at a time behind a
human approval — the human *is* the probe — and closes once
`loop_detection.cooldown.calls` consecutive calls have been approved (or, in
warn mode, forwarded) without re-tripping. Two paths lead into `half_open`
(`on_trip: require_approval`, and a cooldown expiring); `agentfuse approve
--session <id> --reset` is the third path out and goes all the way to `closed`,
because a person typed it. → [Approvals](Approvals)

### Cooldown

`loop_detection.cooldown`: how long or how many clean calls it takes to leave a
tripped state — `{ calls: 3, duration: 2m }` by default. Budget counters are
never reset by it. → [Configuration](Configuration)

### Deterministic tier

The first of the two loop detectors, also called the rule tier: **R1** exact
repeat (same tool, byte-identical normalized arguments, N times — *and* the
results have stopped changing), **R2** error repeat (the same masked error
signature N times), **R3** short cycle (A→B→A→B and longer rotations, where no
single tool ever reaches the exact-repeat threshold). No model, no network, no
second install; it catches 60 of the 87 loops in the benchmark corpus on its
own. → [Loop-Detection](Loop-Detection)

### `_estimated`

A binding naming convention: any quantity AgentFuse cannot measure exactly
carries this suffix in the schema, in reports and in telemetry —
`max_tokens_estimated`, `max_usd_estimated`. It marks a **lower bound on tool
I/O only**: a `tools/call` proxy never sees the model's system prompt,
completions, reasoning tokens, or any turn that called no tool. Reports print the
floor caveat as plain text beside the number. → [Budgets](Budgets)

### Era (protocol era)

The MCP wire protocol splits in two. **`legacy`** covers revisions `2024-10-07`
… `2025-11-25`: the connection is negotiated with `initialize`, sessions exist,
`ping` and `logging/setLevel` are part of the vocabulary. **`modern`** is
`2026-07-28` and later: `initialize` is gone (replaced by `server/discover`),
**sessions were removed along with the `Mcp-Session-Id` header**, the protocol is
stateless between requests, and every request carries its own `_meta` envelope.
Revisions are ISO dates, so comparing strings against `2026-07-28` is also
comparing chronology. **AgentFuse is era-transparent and does not translate**:
both sides must speak the same era, and a residual disagreement is reported
loudly rather than papered over — a proxy that translated would have to invent
the facts the other era deleted. → [Architecture](Architecture)

### Fingerprint

A call's identity: `sha256(serverName \0 toolName \0 normalizedArgs)`, NUL-
separated so `("a b", "c")` cannot collide with `("a", "b c")`. Reports show the
first 12 characters. The related **error signature** is the stable identity of a
*failure*: a structured code when the upstream gave one, otherwise the first
line of the message with paths, long hex runs and numbers masked to
`«path»` / `«hex»` / `«n»` — only the first line, because stack traces differ
between attempts and would defeat the exercise. → [Loop-Detection](Loop-Detection)

### `idempotent`

A per-tool rule flag. Marking a rule `idempotent: true` doubles the exact-repeat
threshold for the tools it matches: re-reading a file is cheap and often
legitimate. A server's own `idempotentHint` has the same effect, but only if the
policy opted into believing server hints (`annotations.trust_hints`) — the flag
is an operator's assertion, the hint is somebody else's. →
[Configuration](Configuration)

### Identity ladder

How a session is decided over HTTP, tried in order, with the tool always
reporting which rung answered: **(1)** the `traceparent` in the request's `_meta`
→ session is the trace id (exact); **(2)** the `tunedness.session-id` member of
`baggage` (exact, chained from an outer proxy); **(3)** the `Mcp-Session-Id`
header on a legacy-era request (exact, legacy only — the modern era has no such
header); **(4)** a best-effort hash of the client identity and remote address,
bounded by `session.idle_timeout` (default 10 minutes) — documented as
best-effort, never as a guarantee. HTTP `traceparent` and `baggage` *headers* are
deliberately not read: a second source would mean two answers to "which session
is this" with no rule for which wins. `session.key` (`auto` by default, or
`connection`, `traceparent`, `baggage:<name>`) chooses which rungs apply. →
[Configuration](Configuration)

### `isError`

The field on an MCP tool result that marks a tool-level failure, as opposed to a
JSON-RPC protocol error. AgentFuse's refusals are returned as results with
`isError: true` — a readable answer the agent can act on — never as transport
errors. On the modern era the refusal is also explicitly
`resultType: 'complete'`, so no client driver mistakes it for an MRTR
continuation. → [Trip-Reports](Trip-Reports)

### MCP (Model Context Protocol)

The JSON-RPC protocol agents use to reach tool servers. AgentFuse positions
itself as a transparent MCP proxy rather than as a plugin per agent framework,
so one codebase works with LangGraph, CrewAI, the Claude Agent SDK or a
hand-rolled loop — at the cost of not seeing non-MCP agent traffic at all. →
[Architecture](Architecture)

### Mode: `warn` · `enforce`

`warn` is the default and a first-class code path, not a disabled one: the
breaker machinery runs, every decision is computed, trip reports are written —
and the call is forwarded anyway. `enforce` acts on the decision. Approvals are
only ever resolved in `enforce`; warn mode never asks anybody. →
[Trip-Reports](Trip-Reports)

### MRTR (multi-round-trip request)

An MCP exchange that is not finished in one round trip — the server comes back
asking for more input (`input_required`) rather than with an answer. It matters
twice: an `input_required` result belongs to the agent's own client and the proxy
must not fulfil it, and multiplexing several downstream connections onto one
upstream would break MRTR along with sampling, elicitation and roots, because on
the legacy era the server pushes those *without naming the caller*. That
constraint is why one wrapped child process is exactly one upstream connection,
and why a guarded HTTP gateway needs a connection pool it does not yet have. →
[Design-Decisions](Design-Decisions)

### Open-core

The platform rule that the open core must be genuinely useful without the
commercial layer — no crippleware. Open: the proxy, loop detection, budget and
action policies, CLI approval. Commercial: central policy management, team
reporting, SSO, Slack/Teams approval integration. The rule is what makes the
deterministic tier complete without the optional embedding package. →
[Roadmap](Roadmap)

### Semantic tier

The second loop detector: each completed call is embedded off the hot path
(tool name + normalized arguments + result summary), and a sliding window is
scored as `min(average pairwise cosine similarity, answer staleness)`. Crossing
the threshold leaves a verdict the *next* call consumes — detection is one turn
late by design. Two axes rather than one because on similarity alone the
positives sat *below* the negatives: page 1 versus page 2 of a paginated search
scores 0.9971, while a genuinely reworded retry scores 0.9791. Requires the
optional `@tunedness/agentfuse-embeddings-local` package. → [Loop-Detection](Loop-Detection),
[Installation](Installation)

### Session

The scope a budget is metered against. **In `wrap` (stdio) mode it is exact**:
one wrapped child process is one downstream connection is one session, given a
ULID when the transport connects and ended when the pipe closes — identical on
both eras, no heuristics. It had to be re-solved because the modern era
**deleted the concept**: no `Mcp-Session-Id`, no `initialize`, stateless between
requests. Over HTTP there is nothing to lean on, so identity is resolved through
the ladder above and the tool states plainly which regime is in force — a budget
that is exact in one mode and heuristic in another must never look the same in a
report. → [Budgets](Budgets)

### `traceparent`

The W3C trace-context field identifying a trace and a span. AgentFuse **joins
trace context, never invents it**: if the agent's request carries a
`traceparent`, the proxy's span is its child and the wrapped server's work hangs
beneath it; if not, the span is the root of a new trace and nothing is written to
the wire. It is also rung 1 of the identity ladder, read from `_meta`. →
[Telemetry](Telemetry)

### Trip

The event of the breaker breaking the circuit: a decision whose action is not a
plain `allow` and which moves the breaker out of `closed`. It produces a **trip
report** — one document rendered both machine-readably (`--json`) and
human-readably from a single renderer, carrying the trigger, the breaker phase,
the budget state, the recent calls, the policy's sha256 and, when a human was
asked, their verdict and reason. Each one has a **trip id** that
`agentfuse report <trip id>` takes. → [Trip-Reports](Trip-Reports)

### Trip code

The stable, switchable identity of a reason, carried in reports and telemetry.
Loops: `LOOP_EXACT_REPEAT`, `LOOP_ERROR_REPEAT`, `LOOP_CYCLE`, `LOOP_SEMANTIC`.
Budgets: `BUDGET_TOKENS`, `BUDGET_USD`, `BUDGET_DURATION`, `BUDGET_CALLS`.
Policy: `POLICY_DENY`, `POLICY_APPROVAL`, `POLICY_WARN`. Human and breaker:
`APPROVAL_DENIED`, `APPROVAL_TIMEOUT`, `BREAKER_OPEN`. The prose beside a code is
deliberately not localised: it is fed back to the agent as a tool error. →
[Trip-Reports](Trip-Reports)

### `tunedness.session-id`

The chaining contract between AgentFuse and its sibling tool McpGuard, carried as
a `baggage` member in `_meta`: the **outermost** proxy resolves the session and
injects it, and inner proxies adopt it. That is why it sits *above*
`Mcp-Session-Id` in the ladder — a baggage member names one session for the whole
chain, while the header names only that transport hop — and why both tools emit
into the same `tunedness.*` OTLP namespace, so one collector sees one story. →
[Telemetry](Telemetry)

### `wouldTrip`

The flag on a decision that says: the policy is in `warn` mode, and `enforce`
would have broken the circuit here. It is emitted on stderr as a `would_trip`
line and appears in the `tunedness.loop_detection` telemetry event. **This is the
number to watch on your own traffic** — nothing in the repository asks you to
trust a false-positive rate measured on somebody else's corpus. →
[Trip-Reports](Trip-Reports)

### `wrap` · `serve`

The two serving modes. **`wrap -- <command>`** runs one stdio MCP server behind
the breaker and is the guarded, exact path. **`serve`** binds an HTTP endpoint
and resolves session identity, and in v0.1.0 **does not forward tool calls** —
every MCP method is answered with a JSON-RPC error naming the session it
resolved and pointing at `wrap`. It is useful today for proving the endpoint is
reachable and seeing which session key your requests resolve to. →
[CLI](CLI), [Design-Decisions](Design-Decisions)
