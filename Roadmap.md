# Roadmap

Not a wish list. Every item here is either a recorded P1 from the product
requirements or something the build explicitly deferred and wrote down. Each one
says **why it is not in v0.1.0** and **what it would take**.

Nothing on this page has a date. Where an item depends on a decision, the page
says so; the one that blocked the release, the CLI's published name, is now
decided.

---

## The release blocker: the CLI's published name

**Decided (ADR-012, which replaced ADR-011): the CLI is published as
`@tunedness/agentfuse`.** The command it installs stays `agentfuse`. **v0.1.0 is
prepared and still waiting to be published.**

`npm publish --dry-run` passed cleanly for the three scoped packages and failed
for the fourth (this was before the move to the `@tunedness` scope):

```
npm error Cannot implicitly apply the "latest" tag because previously
published version 0.0.1 is higher than the new version 0.0.0.
```

**The unscoped name `agentfuse` belongs to somebody else on npm.** Registered
2026-03-07, version 0.0.1, described as *"Intelligent LLM agent cost optimization
runtime. Coming soon."* — a placeholder squatting an adjacent problem space.
ADR-011 answered it by publishing the CLI as `@agentfuse/cli`, under a scope that
looked free (`@agentfuse/core` returned 404 — but a 404 on a package name says
nothing about who owns the scope). It was not free: npm refused to create the
`agentfuse` organization, because that name belongs to somebody else on npm.
That blocked all four packages, not only the CLI, so ADR-012 moved them all to
the `@tunedness` scope.

The alternatives that were measured, kept as a record:

| Option | Registry status | Outcome |
| --- | --- | --- |
| `@agentfuse/cli` | scope looked free | **Chosen in ADR-011, then replaced by `@tunedness/agentfuse` in ADR-012.** `npx @agentfuse/cli` was longer to type than the bare name. The command name stays `agentfuse` — the `bin` field is independent of the package name, so everything written in the docs as `agentfuse wrap …` keeps working. |
| `agent-fuse` | free | Rejected: the hyphen breaks readability and invites the wrong spelling. |
| `agentfuse-cli` | free | Rejected: unscoped, outside the scope the sibling packages share. |
| Dispute the name | unknown | Rejected: neither the outcome nor the timeline is guaranteed. |

What changes for a reader: the line that downloads the package now names
`@tunedness/agentfuse` (`npx @tunedness/agentfuse wrap …`), and a global install is
`npm i -g @tunedness/agentfuse`.
After that the command is `agentfuse` again. Telemetry's `service.name`, the
`.agentfuse/` directories, the `[agentfuse]` log prefix and the `AGENTFUSE_*`
environment variables do not change: they name the product, not the package.

**What is still pending.** Nothing has been published. The release itself, and
the removal of the "not published to npm yet" notes, wait for the publish step.

---

## The guarded HTTP gateway

**Why it is not in v0.1.0.** `agentfuse serve` binds a real endpoint, loads the
policy exactly as `wrap` does, and runs the session ladder on every request — but
it does **not** forward tool calls, and it says so in `--help`, in its startup
line and in every single response. That is a decision with its own record
(ADR-008), not an unfinished feature, and the reason is structural rather than
effort:

- Guarding traffic needs **one upstream connection per downstream connection**.
  Multiplexing callers onto one upstream would quietly break sampling,
  elicitation, roots and multi-round-trip requests, because in the legacy era the
  server pushes those *without naming the caller*.
- `createMcpHandler` creates one server instance **per HTTP request** — that is
  written into the SDK's own type. So a correct gateway needs an upstream
  connection **pool keyed by the resolved session**.
- The factory context carries the HTTP `Request` but **not the parsed `_meta`**, so
  the rungs of the session ladder that live in `_meta` can only be read while a
  request is being *handled*.
- And the CLI could not have written it: `createBridge` wants a pre-connected
  `Client`, `createMcpHandler` lives in `@modelcontextprotocol/server`, and the
  CLI's declared dependency list is pinned by a test to four packages — the list
  `npx @tunedness/agentfuse` downloads.

**What it would take.** The entry point's home is already decided:
`packages/proxy/src/http-serve.ts`, not the CLI, because the serving entry is
where the era codec gets bound and the upstream pool belongs to the proxy's
knowledge of topology. P0's Node→Fetch bridge (`packages/cli/src/http.ts`) was
written against exactly the contract `createMcpHandler` answers, so the gateway
plugs in **behind** the same endpoint — a handler substitution, same flags, same
policy loading, same ladder. A configuration written today keeps working.

**The open question, and it is the real work: what keys the upstream pool.** The
constraint is known — at most as coarse as the session id, because of the
one-upstream-per-downstream rule — but the design deserves its own decision
record. Keyed on the session id, what happens when the best-effort rung of the
ladder answers? What is the pool's eviction policy, and what does a pool miss cost
when the upstream is a process spawn? A handler that quietly opens one upstream
per HTTP request would *look* like it worked and would cost a process spawn per
tool call.

`@modelcontextprotocol/node` also gets reconsidered here. It was rejected for P0
because it pulls `@hono/node-server` into the tree `npx @tunedness/agentfuse` downloads; on
the day the gateway is built, the dependency belongs to the proxy package, not the
CLI, and the calculation changes.

**Until then, protection lives in `wrap` mode**, and that is where the
documentation teaches installation from. What `serve` is good for today: proving
the endpoint is reachable through your proxy or load balancer, and seeing which
session key your agent's requests resolve to before a budget depends on it.

---

## Lifting detection above the ≥90% target

**Where it stands.** Measured **87.0% detection at 0.0% false positives**,
precision 1.000, F1 0.930, on a committed 200-session corpus. The false-positive
half of the requirement (<5%) is met with room to spare. **The detection half is
not met, and that is a deliberate trade rather than a rounding.**

All 13 missed sessions are one scenario — the same request asked again in
different words — and on every axis measured they sit *below* the hardest honest
sessions in the corpus (median 0.8491 against a negative maximum of 0.8982). The
only threshold that catches them is 0.845, where the false-positive rate becomes
**16%**. The in-between points exist (0.890 gives 88% at 1%) but their margin to
the nearest honest session falls below the ±0.002 resolution floor of the
quantised model, which makes them properties of this corpus rather than of the
product.

**Three points of recall, for 0% instead of 16% false positives.** CI gates on
the measured recall and prints the verdict against the target on every run: the
target was not softened, where we stand was written down.

Both routes to 90% are known, and both are post-v0.1.0:

**Route 1 — a second tier for borderline windows.** Cheap and aligned with the
existing design: windows scoring near the threshold get a second, more expensive
judgement instead of a verdict. This is the route the decision record itself
names first. What it would take: deciding what the second judgement *is* (a
larger window? a second embedding of request and answer separately, which the
ablation already measured at 27/100 above the highest negative? an LLM judge,
which the original decision rejected as expensive and slow?), and a fresh
calibration — the operating point is a property of the whole scoring function, so
adding a tier invalidates `threshold: 0.905`.

**Route 2 — a stronger embedding model.** This **reopens the install-size
decision** (ADR-003), which is the expensive part. `all-MiniLM-L6-v2` int8 is
~23 MB and the reason the companion package is 23 MB of model on top of a runtime
that is already 292 MB unpacked. A stronger model is a larger download, possibly
an fp32 export (≈90 MB for this same model), and it also lifts the ±0.002
resolution floor that currently bounds how finely any threshold can be
calibrated. What it would take: an install-size decision recorded in `.ssot`
first, then a full recalibration, because **the calibration belongs to one
model** — `threshold: 0.905` is a property of `Xenova/all-MiniLM-L6-v2`'s
embedding space, not of loop detection in general.

There is one honest caveat in the other direction. The negative that squeezes the
threshold, `list-traverse-process`, reads templated file contents in the corpus —
real files diverge far more — so the measured 0.0068 margin is narrower than
reality and 0.905 errs conservative. Real traffic may already be better than the
number says. That is a reason to measure on real traffic (which is what `warn`
mode is for), not a reason to move the threshold.

See [Benchmarks](Benchmarks) for the full sweep and [Limitations](Limitations) for
the shapes the current design cannot separate.

---

## Usage ingest: the route from estimated to exact tokens

**Why it is not in v0.1.0.** A proxy standing on `tools/call` sees the tool's
input and output and **not** the model's tokens — no system prompt, no
completion, no reasoning tokens, no turn that called no tool. So every token and
dollar figure AgentFuse produces is a **lower bound** on real usage, and the
`_estimated` suffix is binding across the schema, the reports and the telemetry
precisely so that nobody mistakes it for an invoice. `max_duration` and
`max_calls` are the exact anchors and the documentation leads with them.

**What it would take.** The shape is already recorded: an optional **local
usage-ingest endpoint**, `POST /v1/usage`, that an LLM gateway or an agent
framework pushes real usage to, with the incoming data replacing the estimate.
Open questions: what authenticates it, how a pushed figure reconciles against the
estimate already counted for the same session, and whether the estimate remains
as a floor when ingest is configured but silent. It also needs a home — the CLI
already owns an HTTP server shape (`http.ts`), and `serve`'s existing `/healthz`
route is the precedent for adding a route.

Until it exists, use the estimates as a tripwire — *something is very wrong* —
never as an invoice. [Budgets](Budgets) has the full semantics.

---

## The Python in-process SDK

**Why it is not in v0.1.0.** Deferred by ADR-005 **until the core API settles.**
The umbrella language decision is explicit that a second-language SDK is only
considered once the core is stable in the first.

**What it would take.** Less than it looks, and that is the payoff of the purity
rule: the engine imports no MCP, does no I/O, and takes its time from an injected
`Clock` and its ids from an `IdGenerator`. An in-process mode is a new adapter
against the same decision surface rather than a second implementation of the
breaker. What is genuinely open: whether the Python side reimplements the engine
against the published JSON Schema, or drives the Node engine over a local
boundary; and which pieces of the surface — `beforeCall`/`afterCall`,
`onRecordComplete`, `markPendingTrip` — become the stable contract, because
naming them stable is what "the core API has settled" means.

This is also the item that closes the scope gap ADR-001 accepted: agents that do
not speak MCP are out of scope for the MVP, and in-process mode is what brings
them in.

---

## A2A traffic

**Why it is not in v0.1.0.** Recorded as P1 in the product requirements, and it is
a different protocol with a different shape. Umbrella ADR-004 makes A2A a
first-class citizen alongside MCP, so this is a commitment rather than an
aspiration — but agent-to-agent traffic is not `tools/call`, and most of what the
engine decides about is a tool call.

**What it would take.** An adapter layer, per umbrella ADR-004's rule that spec
churn is absorbed in the adapter. The harder question is semantic rather than
structural: what a "loop" and a "budget" mean when the unit of traffic is a
message to another agent rather than a call to a tool, and whether the existing
fingerprint and embedding-text contracts generalise or need siblings. Until that
is answered, an A2A adapter would be guessing at what to detect.

---

## The queue that does not batch

**Why it is as it is.** Measured: 300 calls, **300 batches**. Under a steady
arrival rate the embedding worker is always idle when the next call finishes, so
it takes a batch of one and pays the model's fixed per-call cost every time — and
a batch of eight costs 10.7 ms against a batch of one costing a comparable
fixed amount. That is where roughly four of the 4.84 ms p95 come from. The queue
cannot wait for company because **it deliberately owns no timer**: core's only
source of time is the injected `Clock`, a `Scheduler` port was drafted and
rejected on exactly that ground, and `purity.test.ts` makes it a failing build.

**Why nothing was done about it.** The only available alternative inside the
constraint — a deadline checked on the next `enqueue` — would leave a short
session's queue entirely unscored. That is trading detection coverage for latency
in a budget with ten times the headroom still unspent. **Declined, and recorded.**

**What it would take.** Either a host-side scheduler (the CLI has no no-timer
constraint; the OTLP exporter already owns an unref'd flush timer for exactly this
reason, and it is the same "bounded background work" shape by design), or a
measurement showing the latency actually matters to somebody. It is a real
improvement waiting for a real reason.

One adjacent candidate is already written down: **fingerprint-sensitive
sampling.** When the queue sheds load it currently accepts every second offer —
plain alternation, easy to explain and easy to test. An earlier draft sampled only
offers whose fingerprint was already in the queue, which is smarter and
unvalidated. It is listed as a candidate to measure in a ROC sweep, not as a
pending change.

---

## Consolidating the three proxy hooks

**Where it stands.** The proxy has three optional host hooks that share one shape
— *the proxy knows an event happened, the host knows what to do about it* — and
all three preserve today's behaviour bit-for-bit in their absence:

| Hook | Status |
| --- | --- |
| `ToolCallGuardOptions.traceparentFor(call, decision)` | **exists** |
| `StdioWrapOptions.onChildExit(code, signal)` | proposed |
| `StdioWrapHandle.onConnect` | proposed |

The two proposed ones each have a documented workaround standing in for them
today: `wrap`'s four-row exit-code table exists because the SDK's
`StdioClientTransport` drops the child's exit code and keeps `_process` private
(reading a dependency's private field would silently produce a wrong exit code
after an SDK upgrade), and the CLI's 25 ms unref'd `watchForConnection` interval
exists because the bridge is exposed as a getter with no callback.

**Why they have not been folded into one `hooks` object.** Two belong to the
connection lifecycle and one to the tool-call path, and those are different
lifetimes: once per connection against once per `tools/call`. Three separate
optional fields is the readable shape until the other two are actually written.

**What it would take, and when.** Write the remaining two hooks, delete both
workarounds, and consolidate **at the same time as the transport skeleton moves
into the shared internal package** that McpGuard's records anticipate — not
before. Doing it earlier means churning a frozen public surface twice.

---

## Two more recorded P1 items

**Automatic strategy suggestion after a trip.** The product requirements list
"post-trip automatic strategy suggestion" — something like *prune the context and
retry* — as a P1. The groundwork is already in place and is not a placeholder:
the agent-facing refusal text has a distinct variant for **every one** of the
fourteen trip codes, each offering two or three concrete alternatives rather than
a wall, and the build breaks when a new `TripCode` is added until advice is
written for it. It also always carries a retry warning, which is the one
load-bearing sentence in the package: without it the agent retries the breaker in
a tight loop and builds a second loop on top of the first. What is missing is
anything *adaptive* — the current advice is per-code, not per-situation. What it
would take: a way to say something specific about *this* session's history without
handing the model an instruction it will mistake for its own, and a decision about
whether that inference belongs in the pure engine at all.

**Control Plane integration** — central policy distribution and a fleet view — is
the commercial layer, recorded as P1 in the requirements. Two of its
prerequisites are already deliberately in place: the policy file is a
self-contained, versioned, JSON-Schema-published artifact designed to be a
distribution unit, and the telemetry is already emitted into the shared
`tunedness.*` namespace so one collector sees one story across tools. See
[the commercial boundary](#the-commercial-boundary) for what stays free.

---

## Smaller things the build left open

- **The session-ladder tension in the decision records.** ADR-006's prose says
  that on legacy HTTP a present `Mcp-Session-Id` is used, while the same record
  defines the `tunedness.session-id` baggage member as the cross-tool chaining
  contract that inner proxies adopt. With both present, a transport-level id
  overriding baggage makes the contract meaningless. The implementation uses
  `traceparent → baggage → Mcp-Session-Id → clientInfo+address`. Per umbrella
  ADR-002 the code recorded the tension rather than amending the record on its
  own; it deserves a clarifying amendment.
- **Whether `--reset` should reach `half_open` instead of `closed`.** ADR-009
  settled this in favour of `closed`, and the implementation and the command's own
  output say so. The alternative reading — the operator opens the circuit but every
  subsequent call still asks for approval — would need a new entry point into the
  engine (`resetBreaker(sessionId, { to: 'half_open' })`, or
  `cooldownElapsed(sessionId)`). Recorded as a point somebody could reasonably
  reopen, not as a defect.
- **An HTTP surface for approvals**, independent of the gateway. `serve` currently
  answers every MCP method with a JSON-RPC error, but its `/healthz` route is the
  pattern, and an approval route could slot in beside it.
- **The `tunedness.*` schema contract package.** The umbrella telemetry record
  says the event schema will eventually be published as a separate contract
  package under `Tunedness/`. When it is, the `tunedness.session-id` baggage
  convention belongs there too.
- **`bench`'s own candidate list.** Fingerprint-sensitive sampling (above), and
  re-measuring whether the `cursor` masking exemption still earns its keep — it was
  measured to carry real weight in the deterministic tier (15 of 20
  `pagination-sweep` sessions use a `cursor`, and 12 would be halted by R1 on the
  third page without the exemption) and **none at all** in the semantic tier, where
  a changed cursor moves the embedding by about 0.003.

---

## Explicitly out of scope, not deferred

These are not "later". They belong somewhere else, and the boundary is drawn on
purpose so the two tools in the platform do not fight over ownership of the
message.

- **Rewriting content in flight.** PII masking and prompt-injection stripping are
  **McpGuard's** job. AgentFuse decides *whether a call happens*; its `onDecision`
  hook may raise or lower an action and add a reason, and **cannot change the
  arguments**. The two chain, and the contract between them is the
  `tunedness.session-id` baggage member: the outermost proxy resolves the session
  and injects it, inner proxies adopt it. AgentFuse also never emits
  `security_event` — that event type is McpGuard's, and a test makes a fifth event
  type impossible.
- **Egress control, injection scanning, manifest pinning, tamper-evident audit
  log.** All McpGuard.
- **A cost dashboard or any visualisation.** The Control Plane's job.
- **Agent orchestration.** The frameworks' job.
- **Outcome attribution.** The Control Plane's job.
- **Framework plugins as core.** Thin adapters per framework are explicitly
  allowed and explicitly not core — they can be left to the community. The whole
  point of being a proxy is that one codebase works with every framework.

---

## The commercial boundary

Umbrella ADR-001 makes AgentFuse open-core, and the constraint it puts on that is
what a reader of this page should take away: **the open-source core has to be
genuinely useful without the commercial layer — crippleware is forbidden**, and
each tool has to draw the line deliberately in its own records.

AgentFuse's line (product requirements §7):

| Stays open | Commercial |
| --- | --- |
| The proxy | Central policy management |
| Loop detection — both tiers | Team-level reporting |
| Budget and action policies | SSO |
| CLI approval | Slack / Teams integration of approval flows |

Everything described on this page and everywhere else in this wiki is in the
first column unless it is named in the second. The Control Plane and its
central policy distribution and fleet view are the commercial product; the tools
are **fully functional without it**, and telemetry is opt-in and off by default in
every tool precisely so that being useful does not require being connected.

Two concrete places the no-crippleware rule is already visible in the code rather
than in a promise: the deterministic loop-detection tier is complete without the
optional embedding package and catches 60 of the 87 loops the benchmark finds on
its own; and the OTLP exporter is hand-written so that turning telemetry on
installs nothing and costs no install size at all.
