# Design decisions

This is the readable index of *why*. [Architecture](Architecture) describes
*what* is built; this page records the reasoning, and — where it happened — **what
measurement overturned the original assumption.**

That last part is the point of the page. Several of these decisions were reversed
by evidence: an embedded model that turned out to be 292 MB, a similarity axis on
which the loops scored *lower* than the honest work, a rule whose own error
message made a claim nothing checked. The record of the reversal is worth more
than a tidy list of conclusions.

The authoritative source is the product SSOT — `.ssot/PRD.md` and `.ssot/ADR.md`
in the AgentFuse directory, with the umbrella records one level up in
`Tunedness/.ssot/`. Those files are in Turkish; this page is the substance in
English. Where the two disagree, the SSOT wins and this page is the bug.

---

## The umbrella decisions, which bind

Tool-level decisions cannot override these.

### Open core, and no crippleware

*Umbrella ADR-001.* Developer infrastructure lives or dies on distribution;
closed commercial tools never clear the adoption threshold, and fully open ones
produce no revenue. So each tool ships as an open-source core, with central
policy management, SSO, compliance reporting, signed audit and the Control Plane
as the commercial layer.

The binding half is the constraint: **the open core has to be genuinely useful
without the commercial layer — crippleware is forbidden**, and each tool has to
draw that boundary deliberately in its own records.

In AgentFuse this cashes out concretely. The deterministic loop-detection tier is
complete without the optional embedding package, and it catches 60 of the 87
loops the benchmark finds on its own. That is not a marketing line; it is the
reason the "package configured but missing" row of the decision table warns and
keeps running in `warn` mode instead of refusing to work.

AgentFuse's own boundary (PRD §7): **open** — the proxy, loop detection,
budget and action policies, CLI approval. **Commercial** — central policy
management, team-level reporting, SSO, Slack/Teams integration of approval flows.

### `.ssot` precedes code

*Umbrella ADR-002.* Each tool lives independently under `Tools/<ToolName>/` with
its own `.ssot/PRD.md` and `.ssot/ADR.md`, and **the documents come before the
code**: scope-changing work updates the PRD or adds an ADR *first*. Shared
behaviour between tools comes from contracts, not shared code.

This is not ceremony, and the build record shows it working. Phase 0 of the
implementation was *only* SSOT corrections, because research had already
invalidated three assumptions before a line was written. And three of
AgentFuse's ten decision records exist because a build phase hit a question it
was not authorised to answer, stopped, and escalated — see
[the escalated three](#the-three-that-were-escalated-rather-than-decided) below.

### One telemetry contract

*Umbrella ADR-003.* The Control Plane's whole value is joining data from every
tool on one plane; ad-hoc per-tool log formats would make that join cost more
than the platform is worth. So every tool emits over OTLP under a shared
`tunedness.*` semantic-convention namespace, with fixed base event types —
`tool_call`, `policy_decision`, `budget_event`, `security_event`,
`loop_detection` — and telemetry is **opt-in and off by default** in every tool.

AgentFuse emits four of those five. `security_event` belongs to McpGuard and
AgentFuse never sends it; a test asserts the name appears in no source file
outside a comment, that there is exactly one place in the sink that produces a log
record, and that its name comes from the shared table. A fifth event type is not
just discouraged, it is a failing build.

### No invented protocols

*Umbrella ADR-004.* MCP (agent-to-tool) and A2A (agent-to-agent) are the industry
standards. Tunedness tools sit **on top of** them as proxies, middleware and
observers; no tool defines a communication protocol of its own, and spec-version
churn is absorbed in each tool's adapter layer.

This is why AgentFuse is a proxy rather than a plugin, and why era *translation*
is out of scope rather than a feature: a translating proxy would have to invent
the facts the other era deleted.

---

## AgentFuse's own decisions

### ADR-001 · A proxy, not per-framework plugins

**Context.** A loop breaker can be a plugin per agent framework (a LangGraph
node, a CrewAI callback, …) or a single proxy at the point all the traffic passes
through. The plugin route produces an N-frameworks × M-versions maintenance
matrix.

**Decision.** AgentFuse is a transparent proxy between the client and its MCP
servers. Framework integrations are thin adapters, not core, and can be left to
the community.

**Consequence.** Agents that do not speak MCP are out of scope for the MVP — the
P1 in-process SDK mode closes that. In exchange, one codebase works with every
framework and needs no code change on either side.

### ADR-002 · Two-tier detection, with the trip applied on the next call

**Context.** `max_iterations`-style counters cannot see a semantic loop — the
same attempt in superficially different words each turn. A pure LLM-judge
approach is expensive and slow.

**Decision.** Two tiers. A cheap rule tier: exact tool+argument repeats, repeated
error codes, short cycles. Then a semantic tier: each completed tool call is
embedded locally (name + normalized arguments + result summary), and a sliding
window's score crossing a threshold breaks the circuit. **The embedding is not on
the critical path** — it runs on an asynchronous queue, and the trip is applied on
the *next* call.

**Consequence.** The p95 < 50 ms latency target holds; the worst configuration
measured is 4.84 ms. One turn of delay is accepted: the loop's extra turn is
cheaper than no detection at all. And the calibration belongs to **one model** —
change `semantic.model` and `threshold` is invalid until you recalibrate.

**What measurement overturned (amendment, 2026-09-16, from the phase 9 sweep).**
The original decision described the semantic tier as one embedding plus a
window-average cosine threshold. The first full ROC sweep produced a flat
rejection: of 2337 candidate operating points, **zero** held both of PRD §6's
targets, because the positive sessions sat *below* the negatives on that axis.
The critical-threshold distributions said it plainly:

| scenario | median | max |
| --- | --- | --- |
| `drifting-loop` (positive) | 0.9965 | 0.9976 |
| `bulk-edit` (negative) | 0.9115 | **0.9970** |
| `reworded-retry` (positive) | 0.8999 | 0.9460 |
| `list-traverse-process` (negative) | 0.8584 | 0.9109 |
| `pagination-sweep` (negative) | 0.8202 | **0.9952** |

Page 1 versus page 2 of a paginated search scored 0.9971; the same tool asked
"login bug" then "login error" scored 0.9791. **The pair that should have been
furthest apart was the closest.** In the combined text the tool name and
arguments dominate, and the answer is one line at the end of a long string. An
ablation on the same corpus measured four alternatives, counting positives that
stay above the highest negative:

| axis | highest negative | positives above it |
| --- | --- | --- |
| combined cosine (the original) | 0.9968 | 19/100 |
| request and answer embedded separately, then `min` | 0.9904 | 27/100 |
| answer token overlap (staleness) alone | 0.9000 | 62/100 |
| **`min(combined cosine, staleness)`** | **0.8881** | **46/100** |

The second costs two embeddings per call and still does not fix pagination's
worst case. The third would remove embedding from the product entirely, which
would revoke this decision rather than amend it. The fourth was chosen.

The decision was narrowed in two places, and **both are narrowing changes** — they
trip nowhere the old rule did not:

1. **Request and answer are measured on separate axes.** The window score is now
   `min(average pairwise cosine, answer staleness)`. No extra model call,
   deterministic, pure. The justification was already inside this ADR's own
   logic: the result summary was put into the embedding text *for this reason*,
   and what was missing was measuring it on its own axis. Being present in the
   text is not enough.
2. **R1 (exact repeat) now asks whether the answers have stopped moving too.**
   The rule's own message said "the result will not change" and nothing checked
   it. As written it halted **every** converging build-test session in the corpus
   and half the try-then-fix ones — **31% false positives from the deterministic
   tier alone** at `window: 8`, the then-default, on the single most common shape
   a working agent produces (the fix took it to 9% there; at the shipped
   `window: 5` that tier produces none on this corpus). The
   count is now over the largest group that agrees on its *answer* as well as its
   fingerprint, where answer identity is the error signature on failures and a
   masked summary on successes, so a tool that stamps a timestamp into its output
   does not blind the rule. After the fix: **9%.**

The other consequential number from that calibration: `window: 5`. **No candidate
with a window of 6 or more held PRD §6's false-positive line at any threshold**,
because the rule tier's false positives do not look at the threshold at all, and
an 8-call window sees the same command run three times across two rounds of
fixes. `consecutive_windows` also came *down* from 2 to 1, which is a reversal:
"one spike is noise" was true only for a cosine-only score, and the staleness
term flattens the score enough that the sweep preferred a high threshold judged
once over a low one judged twice.

### ADR-003 · The local embedding runtime is an optional companion package

**Context.** A cost-control tool that generates API cost contradicts its own
thesis, and tool-call contents can be sensitive. So the embedding runs locally.

**What measurement overturned, twice.** The original decision assumed an
"embedded ~100 MB model". It was wrong by a factor of three:
`onnxruntime-node@1.30.0` ships **every** platform's binaries in one tarball with
no per-platform `optionalDependencies` — 113.5 MB compressed, **292 MB unpacked**
(`dist.unpackedSize = 301068136`). A 300 MB `npx @tunedness/agentfuse` ends adoption for a
tool whose entire pitch is a frictionless drop-in.

Then, in phase 4, the estimate was short *again*, inside the companion package
this time. The package's postinstall reads a per-platform manifest, and the
**`linux/x64` entry asks for `cuda12`** — binaries deliberately absent from the
npm tarball. So every `npm install` on linux/x64 fetches
`Microsoft.ML.OnnxRuntime.Gpu.Linux` from nuget.org: measured at
**236,037,232 bytes**, outside any npm cache, for a GPU runtime this code never
loads. In CI that was four jobs × 236 MB ≈ 944 MB per run.

**Decision.** The embedding runtime lives in a separate, optional companion
package: `@tunedness/agentfuse-embeddings-local`. **No published AgentFuse package depends
on it.** The CLI finds it by dynamic `import()` and, failing that, turns the
semantic tier off and runs the rule tier at full strength — which is how umbrella
ADR-001's no-crippleware rule is satisfied on a plain install.

The stack is raw `onnxruntime-node` plus `@huggingface/tokenizers` (600 KB, zero
dependencies). `@huggingface/transformers` was rejected — it drags `sharp` into
the tree and pins an older ORT. `fastembed` was rejected — unmaintained, pinned to
ORT 1.21. The model is `Xenova/all-MiniLM-L6-v2` int8, about 23 MB across three
files, downloaded on first use into `~/.cache/agentfuse/models/` and verified
against a pinned sha256; `AGENTFUSE_OFFLINE=1` turns downloading off.

The CUDA finding did not change the decision — it changed the **install
instructions**. `ONNXRUNTIME_NODE_INSTALL=skip` skips the postinstall and costs
nothing at all, because `session.ts` already pins
`executionProviders: ['cpu']`. CI sets it workflow-wide, and the documentation has
to tell linux/x64 users the same thing.

**Consequence.** The default install stays light; semantic detection now requires
a deliberate second step, and a user who does not take it gets the rule tier. A
side effect of int8 is recorded here too, because it bounds everything downstream:
`model_quantized.onnx` is *dynamically* quantised, so the activation scale is
derived from the whole input tensor and one text embedded alongside different
neighbours comes back slightly differently — worst measured, cosine 0.9983
against itself. **The finest resolution at which a score means anything is
±0.002**, and thresholds are not calibrated finer than that.

### ADR-004 · Declarative YAML, with one escape hatch

**Context.** Policies as code (callbacks, hooks) are flexible but not auditable.
Security and FinOps teams do not read code; they want diffable configuration. And
the Control Plane will eventually need to distribute policies centrally.

**Decision.** One declarative `fusepolicy.yaml`: budget limits, glob tool
patterns, actions (`allow` / `warn` / `deny` / `require_approval`), loop
thresholds. One programmatic escape hatch: an `onDecision` hook.

**Consequence.** The policy file becomes the Control Plane's unit of
distribution, matching the `policy_decision` events of the telemetry contract.
The YAML schema is published as JSON Schema and versioned.

Three implementation consequences are worth stating because they are load-bearing:

- **The `onDecision` hook may raise or lower an action and add a reason. It
  cannot rewrite the arguments.** Being the proxy that rewrites content is
  McpGuard's job, and keeping that line sharp is what lets the two tools sit in
  the same pipeline without fighting over ownership of the message. A hook that
  throws is caught, written to telemetry, and treated as a no-op.
- **Policy objects are Zod `strict`.** A misspelled key is a load-time error with
  a line number, not a silently ignored setting.
- **Secrets never appear in the policy.** `approvals.webhook.secret_env` carries
  the *name* of an environment variable. This file exists to be committed and
  diffed, and a schema that accepted a secret would invite people to commit one.

### ADR-005 · TypeScript on the SDK's v2 packages, and the two-era stance

**Context.** Umbrella ADR-005 chose TypeScript for protocol-layer tools, and the
official MCP SDK's most mature implementation is TypeScript. **But after the
original decision was recorded, that SDK split from a monolith into a multi-package
v2 layout** — so the base-package choice had to be re-recorded.

**Decision.** The core proxy sits on the official SDK's v2 packages:
`@modelcontextprotocol/server`, `/client` and `/core`, all `2.0.0`. The monolithic
`@modelcontextprotocol/sdk` (v1, last release 1.30.0) is not the base; it has
roughly six months of bug-and-security-fix-only life left.

The SDK groups spec revisions into two eras, `legacy` (`2024-10-07` …
`2025-11-25`) and `modern` (`2026-07-28`). **AgentFuse supports both; era
*translation* is explicitly out of scope** — the proxy is era-transparent and both
sides must speak the same era. Transports: stdio and Streamable HTTP. The frozen
HTTP+SSE transport is deprecated and unsupported. The Python in-process SDK is
deferred to P1, until the core API settles.

The proxy is built on the low-level `Server` rather than `McpServer`, with
`fallbackRequestHandler` / `fallbackNotificationHandler` as the passthrough seam
and explicit handlers only for `tools/call` and `tools/list`.

**Consequence.** Spec updates are tracked cheaply through the official SDK. And
because `@modelcontextprotocol/server@2.0.0` depends on `zod@^4.2.0` itself, Zod
v4 is in the dependency tree regardless — which is what lets ADR-004's policy
schema be defined in Zod and published as JSON Schema with no added dependency
and no version tension.

**Where the code found the ADR's wording too broad.** "Every other request and
notification is forwarded as-is" does not hold for lifecycle methods and cannot.
`initialize` must be answered locally or the SDK never learns its own era;
`server/discover` on a legacy connection is rejected synchronously by the SDK's
era registry before it ever reaches the transport. The proxy therefore answers the
handshake with the identity and capabilities it **mirrors from upstream**. See
[Architecture](Architecture) for the full table.

### ADR-006 · Session identity, after the spec removed sessions

**Context.** MCP's `2026-07-28` revision removed the session concept entirely: no
`Mcp-Session-Id`, no `initialize`, stateless between requests, every request
carrying its own `_meta`. The PRD promises per-task/per-session budget limits, so
those limits needed a new basis for deciding which calls belong to one task.

**Decision.** Session identity depends on the mode.

*stdio wrap mode* (the MVP's primary mode): one wrapped child process = one
downstream connection = one session. A ULID is minted when the transport
connects, and the session ends when the pipe closes. Identical on both eras, no
heuristics, no gaps.

*HTTP mode*: a configurable resolution ladder (`session.key`, default `auto`),
tried in order — `traceparent` in `_meta` (SEP-414) → the `tunedness.session-id`
member of `baggage` → `Mcp-Session-Id` on a legacy-era request → a best-effort
hash of `clientInfo` and the remote address, bounded by `session.idle_timeout`
(default 10 minutes), documented explicitly as best-effort rather than as a
guarantee.

`Mcp-Session-Id` sits **below** `baggage` deliberately: the baggage member is the
cross-tool chaining contract and names one session for the whole chain, while
`Mcp-Session-Id` names only that transport hop. An inner proxy should adopt the
outer one's answer. The header still outranks the best-effort rung, because it is
an explicit client declaration.

**Consequence.** Budget scope is exact in wrap mode and heuristic over HTTP, and
the tool states which regime is in force in its report and its log. The
`tunedness.session-id` baggage convention becomes a small inter-tool contract; its
eventual home is the `tunedness.*` schema package the telemetry contract
anticipates.

**A recorded tension, not yet resolved in the SSOT.** The ADR's prose says that on
legacy HTTP, "if the request carries `Mcp-Session-Id`, that is used" — while the
same ADR defines the baggage member as the chaining contract that inner proxies
adopt. With both present, letting a transport-level id override baggage makes the
contract meaningless. The implementation uses
`traceparent → baggage → Mcp-Session-Id → clientInfo+address`. Per umbrella
ADR-002 the code did not change the ADR on its own; it recorded the tension and
left it for a clarifying amendment.

### ADR-007 · Budget accounting is an estimate, and says so

**Context.** A proxy standing on `tools/call` sees the tool's input and output.
It does **not** see the model's prompt and completion tokens. Every token figure
produced from that vantage point measures only the content injected into the
context through tools, and is a **lower bound** on real usage: it misses system
prompts, reasoning tokens and every turn that called no tool entirely. Since the
PRD promises token and USD limits, that gap had to be recorded rather than
papered over.

**Decision.** `max_duration` and `max_calls` are exactly measurable. They are the
**anchor limits**, and the documentation and examples lead with them.

`max_tokens_estimated` is computed with a real tokenizer (`gpt-tokenizer`,
`o200k_base`) over the serialised arguments and results — **not** a `bytes/4`
heuristic, because that heuristic drifts badly on the code- and JSON-heavy
payloads tools actually carry. `max_usd_estimated` derives from that estimate
times the operator's own declared `pricing` table, because the proxy cannot know
which model is running.

**The naming convention is binding across the schema, the reports and the
telemetry: every estimated quantity carries the `_estimated` suffix.** Reports
also print the lower-bound warning as plain text. The route to an exact figure is
an optional local usage-ingest endpoint (`POST /v1/usage`) that an LLM gateway or
agent framework pushes real usage to; it is deliberately P1.

**Consequence.** The product stays honest about a number the user would otherwise
over-trust. This serves PRD §8's first risk directly — "false-positive cuts
destroy trust" — because a quietly wrong cost figure burns trust the same way.

### ADR-008 · `serve` is an endpoint in P0, not a gateway

*One of [the three that were escalated](#the-three-that-were-escalated-rather-than-decided).*

**Context.** The approved topology built the MVP on `agentfuse wrap -- <command>`
and left gateway mode to P1. Writing the `serve` command in phase 6b revealed
exactly where the boundary was: `createBridge` requires a pre-connected `Client`,
and `ToolCallGuardOptions.resolveSessionId` is reachable only from a serving entry
*inside* the proxy (`StdioWrapOptions` does not surface it). Standing up a guarded
HTTP gateway from inside `packages/cli` would have meant widening the CLI's
dependency list with `@modelcontextprotocol/*` — and that list is what
`npx @tunedness/agentfuse` downloads, deliberately held to four packages.

**Decision.** In P0 `agentfuse serve` **is not** a guarded MCP gateway and does
not behave as though it were. What it does: binds the HTTP endpoint (default
`127.0.0.1:8765/mcp`, loopback), loads the policy exactly as `wrap` does, runs the
ADR-006 ladder on every request, reports which rung answered in the response and
in the diagnostics, and serves `GET /healthz`. Its limits are stated in `--help`,
in the startup line, and **in every single response** — so nobody deploys it
believing they are covered.

The gateway's entry point belongs in `packages/proxy/src/http-serve.ts`, not the
CLI. Same reasoning as ADR-005's seam: the serving entry is where the era codec
gets bound (the low-level `Server` cannot serve the modern era; only `serveStdio`
/ `createMcpHandler` bind it), and the upstream `Client` pool belongs to the
proxy's knowledge of topology. The CLI calls that entry; it does not build it.

P0's HTTP bridge (`packages/cli/src/http.ts`) was written against exactly the
Fetch contract `createMcpHandler` answers, so in P1 the gateway plugs in **behind**
the bridge rather than replacing it — a handler substitution, not a rewrite.

**This narrows ADR-005 in one place.** ADR-005 also listed
`@modelcontextprotocol/node` alongside the base packages, but that package pulls
`@hono/node-server` in transitively. Rather than put a web framework into the tree
`npx @tunedness/agentfuse` downloads — in a security-adjacent tool, for P0 groundwork only —
the bridge was hand-written; Node ≥ 20 carries `Request`, `Response` and
`ReadableStream` as globals. `@modelcontextprotocol/node` gets reconsidered in P1
with the gateway entry, and on that day the dependency belongs to the proxy
package, not the CLI.

**Consequence.** In v0.1.0 an HTTP user gets no breaker protection; protection is
in `wrap` mode and the docs teach installation from there. In exchange `serve`
arrives with the ADR-006 ladder exercised against real traffic and the contract
P1 will sit on already fixed. The wrong move would have been publishing a
non-working gateway as though it worked.

The **upstream pool key** is left to a P1 decision. The constraint is already
known: one upstream `Client` per downstream connection (ADR-005's multiplexing
prohibition), so the pool key can be at most as coarse as the session id. See
[Roadmap](Roadmap).

### ADR-009 · Human-override semantics

*One of [the three that were escalated](#the-three-that-were-escalated-rather-than-decided).*

**Context.** The breaker's `half_open` phase has two entrances: an
`on_trip: require_approval` policy, and `cooldown.duration` expiring. Writing a
third — `agentfuse approve --session <id> --reset` — in phase 7 exposed a
disagreement between the implementation plan and the engine: the plan said
`open → half_open`, while `resetBreaker` goes to `closed`.

**Decision.** `--reset` **closes** the breaker, all the way to `closed`. The
reason is what the other two entrances to `half_open` have in common: **in both,
nobody looked.** One is an instruction the policy gave in advance; the other is a
counter expiring. A `--reset` typed by hand is a different signal entirely — a
person read the trip report and overruled it. Waking that person again for the
next three calls adds friction, not information; they are already the party who
knows.

Safety is not left empty. **Budget counters are not reset** (a budget is a
cumulative fact), and if the loop is genuinely still running the rule tier trips
again within three calls. A mistaken `--reset` costs three calls, not unlimited
licence. `half_open` keeps its meaning on its own two entrances. The command
states what it did — "The breaker is now closed." — because the two readings
promise the operator different things and leaving it ambiguous would be the worst
outcome.

**The second half: the approval reason was not reaching the audit record.**
`approve` and `deny` require `--reason`, but `ApprovalGateway.requestApproval`
returned a bare verdict string, so the reason reached only the
`approval_resolved` diagnostic — not the trip report, not what the agent saw.
That was called a gap and closed: the port was **widened, not changed**, to return
`verdict | { verdict, reason? }`, so a gateway with nothing else to say (core's
`DenyAllApprovalGateway`, test doubles, an embedder's three-line adapter) does not
have to be rewritten. Both shapes normalise in one place in the engine, where the
sanitisation runs once. An unreadable verdict is `'denied'`: an answer the engine
does not understand is not consent.

Closing it changed exactly one behaviour beyond the plumbing: **when a report gets
written to disk.** Previously only blocked calls produced a file. Because a report
is an audit artefact and "why was this call allowed" is precisely what an audit
asks, a call that was put to a human now writes a report **when it is approved
too**. The widening is narrow — the condition is `decision.approval !== undefined`,
so a rule-level `require_approval` that does not trip the breaker still writes
nothing, and in `warn` mode approvals are never resolved at all.

A phase-7 observation turned out to be **wrong**, and the correction is worth
recording: it was believed the report is built before the gateway answers. The
actual order inside `beforeCall` is `runGuards` → approval → `buildTripReport`, so
the reason is not attached afterwards — the report is constructed already knowing
it. No reordering was needed.

**Clarification (added 2026-09-16).** Closing the gap exposed an ambiguity in this
ADR: whether the reason also enters **the refusal text the agent reads**. Decision:
**it does, for denials only.**

The refusal text is a product surface, and its job is to put the agent in a
position to correct itself. "A human denied this call" is measurably less useful
than "A human denied this call. Reason given: we do not permit calls that delete
production data." On approval there is no refusal text; the call is forwarded.

Because the text is an operator's free prose, it is given to the model
**attributed** — `A human denied this call. Reason given: …` — so it reads as a
person's statement rather than as an instruction. The sanitisation already applied
stands: ANSI sequences and control characters (including newlines) stripped, lone
surrogates removed, whitespace collapsed, truncated at 500 characters. The
reason for that much cleaning is the journey: the text is typed in a terminal,
arrives over a socket or over HTTP, is written into a JSON file, and is rendered in
**somebody else's** terminal.

A reason arriving over the webhook is written remotely and is therefore an
injection surface — true, but whoever has taken over your approval webhook can
already **allow** arbitrary calls, which is far heavier. The marginal risk is in
the channel, not in the text.

**Consequence.** The operator uses `--reset` knowing it does not remove protection
entirely. The audit trail now carries the reason: in the trip report, in
`agentfuse report` output, and — for denials — in the text the agent reads.
Telemetry deliberately does **not** copy the reason; there is no reason for an
operator's free prose to reach a collector.

### ADR-010 · The OTLP exporter is hand-written; the OTel SDK is not a dependency

*One of [the three that were escalated](#the-three-that-were-escalated-rather-than-decided).*

**Context.** The umbrella telemetry contract binds telemetry to OTLP and the
`tunedness.*` namespace, and keeps it off by default. On implementation, the
official OTel stack was measured: `@opentelemetry/semantic-conventions` is 12 MB
on its own, `@opentelemetry/api` 1 MB, plus `sdk-trace-node`,
`exporter-trace-otlp-http`, `otlp-transformer` and their dependencies. ADR-003's
reasoning about `onnxruntime-node` applies verbatim: the tree `npx @tunedness/agentfuse`
downloads must not swell for a feature that is off by default.

**Decision.** OTLP export is written without the OTel SDK, producing OTLP/HTTP's
JSON encoding directly. The transport is Node ≥ 20's global `fetch`. Zero
dependencies.

The second and more decisive half of the reasoning: **the semconv package has
nothing to sell us.** The umbrella contract fixed the attributes under
`tunedness.*`, so OTel's own convention names are not used. What remains of the
SDK's value is exporter plumbing and a context API, and at this scale — four event
types, one span kind, a W3C `traceparent` string — both are hand-writable.

Side benefit: the claim "zero OTel modules load when it is off" no longer rests on
dynamic-import discipline but on the package not being in the tree at all. Both
testing it and proving it become trivial.

**Consequence.** Install size is identical whether telemetry is on or off, and
the user does not have to install a second package — the second install step
ADR-003 accepted for embedding was unnecessary here, because there it was a 301 MB
runtime and here it is an HTTP body. In exchange the correctness of the JSON
encoding is ours, so the payload shape is verified field by field against an
in-process receiver fixture; if the wire format breaks, the cost is fixing one
module. `security_event` continues not to be emitted; that event belongs to
McpGuard.

Two encoding details are easy to get wrong and are pinned by tests: **64-bit
integers are strings in JSON** (proto3's JSON mapping, not a style choice — and it
matters most for timestamps, since ms × 1e6 ≈ 1.7e18, far past
`Number.MAX_SAFE_INTEGER`, so `unixNano` goes through `BigInt`); and **trace and
span ids are hex, not base64** (the OTLP JSON spec overrides proto3's `bytes`
default for exactly those fields). Attribute types are chosen at the **call site**
rather than inferred from the runtime value, so a `budget.ratio` that happens to be
exactly 1 is still a `double` and a backend does not see two columns for one field.

---

## The three that were escalated rather than decided

ADR-008, ADR-009 and ADR-010 exist because a build phase reached a question it was
not authorised to settle, **stopped, and reported** — which is what umbrella
ADR-002 asks for, and the briefings said so explicitly ("genuinely infeasible →
stop and report").

- **ADR-008** — phase 6b was briefed to write the bridge on top of
  `createMcpHandler`. The bridge was written and tested, but `createMcpHandler`
  is unreachable from the CLI under two constraints the repository enforces with
  tests: the CLI's dependency list is pinned to four packages, and the correct home
  for a guarded HTTP entry is the proxy package. The phase shipped `serve` as an
  endpoint, wrote down why, and the decision record followed.
- **ADR-009** — phase 7's briefing said `open → half_open`; core's `resetBreaker`
  goes to `closed`, and core's own TSDoc names this exact command. Rather than
  quietly implementing either reading, the phase implemented the one that was real,
  documented it, and flagged the question. The decision record settled it, and then
  a clarification settled the part the decision record itself had left ambiguous.
- **ADR-010** — the cost of the official OTel stack was measured before it was
  adopted, and the finding was large enough to be a decision rather than an
  implementation detail.

Two further notes on how decisions behaved during the build. Several phases were
explicitly not allowed to touch `core` or `proxy`, and reported that they had not
changed a single line — which is how the gaps that phases 7 and 8 left behind
(the span not being re-injected into upstream `_meta`, the approval reason not
reaching the audit record) were left open on purpose and then closed in one
narrow follow-up rather than smuggled in. And one rejected workaround is worth
recording: closing the span gap from the CLI would have meant wrapping the
downstream transport and rewriting the incoming `_meta` — that is not "the
smallest honest stopgap", it is altering the message the agent sent, and it would
have broken `bridge.ts`'s single-ownership rule for `_meta`. The right answer was
to open a hook in the proxy.

---

## Decisions recorded in the build that are not in the ADRs

These were settled during implementation rather than in advance, and they are
the ones most likely to surprise a reader of the code.

- **`warn` is a first-class code path, not a disabled one.** The breaker machinery
  still runs and every decision is computed; the result is reduced to
  `action: 'warn'` with `wouldTrip: true` and the call is forwarded. That counter,
  on your own traffic, is the mechanism that lets you measure your false-positive
  rate before enforcing — the mitigation for PRD §8's first risk.
- **A human's "no" in `half_open` re-opens the breaker.** The spec said only
  "re-trip"; a person saying no is at least as strong a signal as the rule firing
  again.
- **`TripCode` has a `POLICY_WARN`.** A rule's action can be `warn`, and reporting
  that as `POLICY_DENY` would make the telemetry lie.
- **A channel that cannot be opened warns loudly and keeps running** — and this is
  the one place the approval table deliberately parts company with the embedding
  table. There, `provider: local` + `enforce` + missing package is a hard exit,
  because starting anyway would be AgentFuse quietly deciding a *subset* of the
  requested protection is close enough. An approval channel fails the other way:
  with no channel, `require_approval` resolves to a denial — stricter than asked
  for, never looser. Refusing to start would take the user's MCP server down with
  it and leave the agent with no fuse at all. The same reasoning governs an
  unparseable `otlp_endpoint`: warn and keep running.
- **A broken channel does not go through `on_timeout`.** An HTTP error, a
  transport error, a redirect or an oversized body all deny. An operator setting
  `on_timeout: allow` is saying "a slow human should not block my agent", not
  "approve everything when the network breaks" — and an attacker who can break the
  network must not be able to convert that setting into blanket consent.
- **Two gateways: the first definite answer wins.** A timeout is not an answer, so
  one channel giving up does not end the request; a channel that throws denies.
  Configuring two channels means "either of these reaches somebody who can answer
  for me" — redundancy — so requiring both to agree would bind every approval to
  the slowest channel and make a silent channel refuse everything.
- **`--quiet` silences neither the approval prompt nor telemetry export.**
  `--quiet` exists to stop AgentFuse being chatty in a terminal somebody is
  reading. A prompt is not chatter: it is the policy's own question, and silencing
  it turns every `require_approval` into a two-minute hang followed by a denial
  nobody can explain. Export is not chatter either: it is the record of what the
  breaker did. The machine-readable `approval_pending` event *does* respect
  `--quiet`, so the human line and the machine line stay separable.
- **The webhook timestamp is inside the signed body.** A receiver that checks the
  request's age to stop replay needs the age it checks to be covered by the MAC,
  or an attacker replays an old body with a fresh header and the check proves
  nothing.
- **The embedding text is a contract.** `<server>__<tool>` / normalized arguments
  (≤ 800 chars) / `result: <summary ≤ 256 chars>`, built from
  `record.argsNormalized` rather than re-normalized — because the exact-repeat rule
  and the semantic rule must agree on what "the same call" means, and two
  normalisers would drift. **If this text changes, every threshold phase 9
  calibrated loses its meaning.**
- **The download is written as a gate, not a convenience.** Offline is a wall
  before any socket opens; the pinned byte count is a ceiling enforced mid-stream
  with an `AbortController`; the temp file is in the destination directory with a
  random suffix so the `rename` is atomic and two concurrent installers cannot
  interleave; and the digest is checked **before** the rename, with no "try it
  anyway" path. Verification is a precondition of *loading* rather than a side
  effect of downloading — which is why `agentfuse models install` doubles as a
  repair tool. A model id not in the pinned table is refused: "we have no digest,
  so skip verification" is not a gate.
- **The failed-export batch is dropped, never retried.** Retrying piles load onto a
  collector that is already struggling, and the data is observational — the
  decisions themselves are on stderr and in the trip reports.
- **The queue does not batch under steady arrival, and that was left alone.**
  Measured: 300 calls, 300 batches. Under a regular arrival rate the worker is
  always idle when the next call finishes, so it takes a batch of one and pays the
  model's fixed per-call cost every time. The queue cannot wait for company because
  it deliberately owns no timer. With ten times the latency budget still unspent,
  trading detection coverage for that was declined — and recorded.
- **The corpus was fixed once, after the numbers were seen, and once it was not.**
  `reworded-retry`'s result text originally picked randomly among four ways of
  saying "nothing found"; **no tool rephrases its own output between calls** — the
  agent rephrases, a search API returns the same sentence for an empty result every
  time. That was corrected. `list-traverse-process`'s file contents are templated,
  which makes that negative look *more* loop-like than reality and is exactly what
  squeezes the threshold — changing it would have improved the number by weakening
  the trap, so it stands. The 0.905 threshold errs conservative as a result.
- **The benchmark numbers are not softened.** CI gates on the measured recall
  (`GATE.recall = 0.85`, against 0.87 measured, with the gap allowing for int8
  kernels not being bit-identical across platforms) and prints the PRD verdict
  unconditionally on every run. Gating at 90% would make the workflow permanently
  red, and a gate nobody reads is not a gate. **Lowering that number is not how a
  change gets through** — it is the record of what was achieved, and if detection
  gets worse the thing to discuss is the algorithm.
