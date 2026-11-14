# Architecture

This page is for someone deciding whether to trust AgentFuse in front of their
agent, or to extend it. It describes *what* is built and how the pieces are held
apart. [Design-Decisions](Design-Decisions) covers *why*, including the several
decisions that measurement overturned.

Everything here is enforced by something. Where an invariant is kept by a test
rather than by a convention, the test is named — an architectural rule that is
only written down is an architectural rule that drifts.

---

## The shape: hexagonal, with one rule doing the work

The rule is: **the decision engine is pure.** `@tunedness/agentfuse-core` contains the
whole circuit breaker — policy evaluation, budget accounting, loop detection,
breaker state, trip reports — and it knows nothing about MCP, nothing about
files, sockets or processes, and it has no clock of its own.

```mermaid
flowchart LR
  subgraph agent["The agent"]
    A[MCP client]
  end

  subgraph proxy["@tunedness/agentfuse-proxy — the adapter"]
    S["low-level Server<br/>(downstream)"]
    G["tools/call guard"]
    C["Client<br/>(upstream)"]
  end

  subgraph core["@tunedness/agentfuse-core — pure"]
    E["FuseEngine<br/>guards · breaker · budgets · reports"]
  end

  subgraph cli["agentfuse — the host"]
    R["runtime: ports, report dir,<br/>approvals, telemetry"]
  end

  subgraph opt["@tunedness/agentfuse-embeddings-local — optional"]
    P["ONNX embedding provider"]
  end

  A <-->|"stdio JSON-RPC"| S
  S --> G
  G -->|"beforeCall / afterCall"| E
  G <-->|"forwarded call"| C
  C <-->|"stdio JSON-RPC"| W["the wrapped MCP server"]
  R -->|"injects Clock, IdGenerator,<br/>Tokenizer, CostModel,<br/>ApprovalGateway, TelemetrySink"| E
  R -.->|"dynamic import()"| P
  P -.->|"EmbeddingProvider port"| E
```

### What the purity rule buys

- **An in-process SDK later.** A Python or in-process JS wrapper (P1) needs the
  decisions, not the transport. Because the engine has no transport in it, that
  mode is a new adapter rather than a rewrite.
- **Reuse by the sibling tool.** McpGuard's decision records anticipate reusing
  this engine, and the proxy's transport skeleton, in a shared internal package.
- **A core that is testable without a 292 MB ONNX runtime.** The semantic tier
  consumes an injected `EmbeddingProvider`. The test suite uses
  `HashingProvider` from `@tunedness/agentfuse-core/testing` — a deterministic trigram
  hash double, explicitly "not an embedding model, never configure it as a
  production provider" — which covers the queue, the window, the detector and
  the breaker hand-off with zero native code installed.
- **Reproducibility.** Every decision replays identically under a fake clock,
  which is what makes the benchmark corpus replay through the *real* engine
  meaningful.

### What the rule actually forbids

`packages/core/src/purity.test.ts` walks every non-test source file in the
package and fails on:

| Rule | Detail |
| --- | --- |
| No protocol | `@modelcontextprotocol/*` — the engine must not know MCP exists |
| No siblings | `@tunedness/agentfuse-proxy`, `@tunedness/agentfuse`, `@tunedness/agentfuse-embeddings-local` |
| No I/O builtins | `node:fs`, `node:net`, `node:child_process`, `node:http(s)`, `node:dns`, `node:tls`, `node:dgram`, `node:worker_threads`, `node:os`, `node:process`, `node:readline`, `node:cluster`, `node:v8`, `node:vm`, `node:inspector` |
| One permitted builtin | `node:crypto` only, and a separate assertion pins the set of `node:` imports to exactly `['node:crypto']` — SHA-256 is computation, not I/O |
| One runtime dependency | the manifest's `dependencies` must equal `['zod']` |
| No ambient time or randomness | no `Date.now()`, no `Math.random()` outside `adapters/clock.ts` and `adapters/ulid.ts` |
| **No timers at all** | no `setTimeout`, `setInterval`, `setImmediate`, `queueMicrotask`, `process.hrtime`, `performance.now` |

Time comes from an injected `Clock`; ids come from an `IdGenerator`. The
no-timers rule is the least obvious and the most load-bearing: the approval
timeout is owned by the gateway (the engine passes `timeoutMs` and waits for
`'timeout'` back), and the embedding queue backs off after a failed batch by
comparing `clock.now()` against a deadline and letting the next `enqueue` wake
the worker. A `Scheduler` port was drafted and rejected for exactly this reason.
Two consequences fall out for free: the package is deterministic under a fake
clock, and no background work in it can hold a process open.

The scanner strips comments first, so prose that *names* a forbidden call is not
mistaken for one — and every one of these modules explains in prose what it
refuses to do.

---

## The four packages, plus `bench`

| Package | Published as | Role |
| --- | --- | --- |
| `packages/core` | `@tunedness/agentfuse-core` | The pure decision engine. Policy schema (Zod), guards, breaker, budgets, loop detection, trip reports, renderer. |
| `packages/proxy` | `@tunedness/agentfuse-proxy` | The MCP adapter: the `Server`/`Client` pair, the guarded `tools/call` path, the era classifier, the `_meta` remapper, the two serving entries. |
| `packages/cli` | `@tunedness/agentfuse` | The command line and the host: policy loading, report directory, tokenizer, approval channels, OTLP exporter, process lifecycle. What `npx` downloads. |
| `packages/embeddings-local` | `@tunedness/agentfuse-embeddings-local` | **Optional.** The ONNX embedding backend. Nothing depends on it. |
| `bench` | *never published* | The detection corpus + replay + ROC sweep, and the latency harness. `private: true`, no `files` field. |

### The dependency-direction invariant

This is enforced in the manifests, not by convention, and tests pin the
manifests:

| Package | Declared `dependencies` |
| --- | --- |
| `@tunedness/agentfuse-core` | `zod` **only** |
| `@tunedness/agentfuse-proxy` | `@tunedness/agentfuse-core` + `@modelcontextprotocol/{server,client,core}` |
| `@tunedness/agentfuse` | `@tunedness/agentfuse-core`, `@tunedness/agentfuse-proxy`, `yaml`, `gpt-tokenizer` |
| `@tunedness/agentfuse-embeddings-local` | `@tunedness/agentfuse-core`, `onnxruntime-node`, `@huggingface/tokenizers` |

The sharpest edge: **the CLI never declares `@tunedness/agentfuse-embeddings-local`** — not
in `dependencies`, not in `devDependencies`, not in `peerDependencies`, not in
`optionalDependencies`. It finds the package at runtime through
`import(EMBEDDINGS_PACKAGE)`, where the specifier is a runtime constant so a
bundler cannot turn it back into a static edge. Two tests keep this honest from
both sides:

- `packages/cli/src/discipline.test.ts` — pins the CLI's declared dependency list
  to exactly those four, forbids a tsconfig project reference to the companion
  package, and requires that the package name appear in source only in the
  dynamic-import form.
- `packages/embeddings-local/src/discipline.test.ts` — extends the same rule to
  *every* manifest in the workspace, including the companion package's own, and
  pins its dependencies to exactly three.

The same file also pins the OpenTelemetry absence with four separate
assertions: no manifest declares `@opentelemetry/*`, no installed lockfile entry
has it, the directory is not present, and no source file names it. (The name does
appear in the lockfile *text* — Vitest lists `@opentelemetry/api` as an optional
peer, which is precisely an uninstalled dependency — so the test checks the
installed-package key rather than grepping.)

---

## The guard pipeline

`FuseEngine.beforeCall()` runs a chain. **The order is the design**, and every
step is synchronous:

```mermaid
flowchart TB
  start(["tools/call arrives"]) --> b
  b["1 · BreakerGuard<br/>open circuit, and the verdict<br/>the semantic tier left behind"] --> p
  p["2 · PolicyGuard<br/>glob tool rules:<br/>allow / warn / deny / require_approval"] --> bu
  bu["3 · BudgetGuard<br/>integer comparisons,<br/>50% / 80% / 100% events"] --> rl
  rl["4 · RuleLoopGuard<br/>R1 exact repeat · R2 error repeat · R3 short cycle"] --> ap
  ap{"some guard asked<br/>for a human?"}
  ap -->|"no"| d
  ap -->|"yes, and mode: enforce"| await["await ApprovalGateway<br/>— the only await"]
  await --> d
  d["Decision + trip report"] --> out(["forward, or refuse"])
```

The rationale, from `guards/pipeline.ts`: a broken circuit answers before
anything else is considered; permission is cheaper to check than behaviour and a
`deny` makes every later question moot; budgets are integer comparisons against
counters with no history walk; and the rule-loop guard is the only one that reads
the call window. `min_calls` deliberately gates the **semantic** rule only — with
the default `min_calls: 5`, honouring it in the deterministic rules would make
"the same call three times trips on the third" impossible.

**Everything except waiting for a human is synchronous.** The single `await` in
`beforeCall` is the approval, it happens after the chain, and only once some
guard has asked for it. The semantic tier is not in the chain at all: it
subscribes to `onRecordComplete`, embeds off the hot path, and when a window
converges it leaves a note via `markPendingTrip` that `breakerGuard` consumes on
the *next* call. That one-turn delay is a deliberate trade
([Design-Decisions](Design-Decisions)).

`warn` mode is a first-class code path through all of this, not a disabled one:
the machinery runs, every decision is computed, the trip report is written, and
the decision is reduced to `action: 'warn'` with `wouldTrip: true` before the
call is forwarded anyway.

---

## The proxy topology

### One upstream `Client` per downstream connection

A bridge is exactly one `Server`/`Client` pair, and a serving entry makes one
bridge per connection. Multiplexing several downstream connections onto one
upstream connection was **rejected**, and the reason is protocol-level rather
than aesthetic: in the legacy era the server pushes `sampling/createMessage`,
elicitation, roots and multi-round-trip requests **without naming the caller**.
On a shared upstream connection a `sampling/createMessage` cannot be attributed
to the agent that provoked it, so those four features would break quietly. This
constraint is also why a guarded HTTP gateway needs an upstream pool keyed by
resolved session, and why that is not in v0.1.0 ([Roadmap](Roadmap)).

### The low-level `Server`, and one passthrough seam

The proxy is built on the SDK's low-level `Server`, not `McpServer`. The
passthrough seam is the `fallbackRequestHandler` / `fallbackNotificationHandler`
pair, and there are only **two** explicit handlers:

```
downstream ⇄ Server ── explicit: tools/call, tools/list
                    ── fallbackRequestHandler      → client.request
                    ── fallbackNotificationHandler → client.notification
upstream   ⇄ Client ── fallbackRequestHandler      → server.request
                    ── fallbackNotificationHandler → server.notification
```

Everything else passes through blind, with no schema of the proxy's in the way.
The proxy is not a validator: a method it has never heard of has to work. (For
out-of-spec methods the SDK wants an explicit result schema, so `bridge.ts`
carries a ten-line `PASSTHROUGH_RESULT` that validates nothing — which is how
the proxy package avoids taking a `zod` dependency.)

### What does *not* pass through, and why

| Method | Who answers | Why that is correct, not a gap |
| --- | --- | --- |
| `initialize` | the SDK's `Server` | The handshake *is* the connection. It must be answered locally or the SDK never learns its own era, and every later request is decoded with the wrong codec. The bridge answers it with the identity, capabilities and `instructions` **mirrored from upstream** — more truthful than blind forwarding, because the agent then negotiates against the real server's capabilities. |
| `server/discover` | the serving entry | Same reasoning, modern era. On a legacy connection it cannot pass through at all: the method is not in the era registry, so `Protocol.request` throws **synchronously, before the transport**. |
| `ping` | `Protocol` | A liveness check on the connection it was sent on, and the proxy *is* alive. Upstream liveness is a different question, and not one `ping` asks. |
| `notifications/cancelled` | `Protocol` | Aborts the matching request handler, which is what makes cancellation propagate upstream for free. |
| `notifications/progress` | `Protocol` | Routed to the `onprogress` callback of the request that asked for it. |
| `subscriptions/listen` | `serveStdio` | The entry owns the subscription router on a modern stdio connection. |

That last column matters for reading the decision records: ADR-005's phrase
"every other request and notification is forwarded as-is" does not hold for
lifecycle methods, and cannot. This is recorded in the code rather than worked
around, because every alternative needs SDK internals that are not public
surface.

Two identity maps the original plan called for turned out to be unnecessary,
because the SDK does the wire-level translation itself: `progressToken` is
overwritten by `Protocol.request` with its own outgoing message id, and
cancellation propagates by chaining a single `AbortSignal` rather than by mapping
request ids. The one table that remains is keyed by downstream request id, and
`RequestRemap.size` must return to zero after every settled request — released
in a `finally`, so no success, error or cancellation path can leak, with five
tests pinning it including one after twenty concurrent calls.

### Protocol eras

The wire protocol splits in two. `legacy` is `2024-10-07` … `2025-11-25`:
negotiated by `initialize`, sessions exist, `ping` and `logging/setLevel` are
part of the vocabulary. `modern` is `2026-07-28` and later: `initialize` is gone,
`server/discover` replaces it, sessions were removed, and every request carries
its own `_meta` envelope.

**AgentFuse supports both and translates between neither.** Era *translation* is
explicitly out of scope: a proxy that rewrote one era into the other would have
to invent the facts the other era deleted — a session id where the spec says
there is none, a negotiated version where there is no handshake — and every such
invention is a lie the user only finds during an incident. So the proxy is
era-*transparent*: the serving entry decides the downstream era, the upstream
`Client` is negotiated to match, and a residual disagreement is reported loudly
by `assertSameEra()` rather than papered over. That single check is still needed
because the SDK's `versionNegotiation: { mode: 'auto' }` is allowed to *fall back*
to a legacy handshake; `stdio-wrap.ts` therefore pins `{ pin: '2026-07-28' }`
instead of using `auto`.

Era classification is a string comparison. Revisions are ISO dates, so
`version >= '2026-07-28'` is chronological: no version parsing, and an unknown
future revision sorts into `modern` rather than being rejected.

One structural consequence worth knowing if you extend the serving layer: the
low-level `Server` **cannot serve the modern era** on its own. Inbound dispatch
resolves the codec from a negotiated-version field that only the `initialize`
handshake or an SDK-internal setter binds, so a hand-rolled `new Server()` plus
transport is stuck on the legacy codec. Modern era must be served through
`serveStdio` / `createMcpHandler`.

---

## Session identity

Budgets are per session, and the modern revision removed sessions entirely — no
`Mcp-Session-Id`, no `initialize`, stateless between requests. So session
identity is decided per mode.

**`wrap` (stdio) is exact.** One wrapped child process is one downstream
connection is one session, identified by a ULID minted when the transport
connects and ended when the pipe closes. Identical on both eras, no heuristics,
nothing to configure. This is why the installation story is told through `wrap`.

**HTTP resolves a ladder**, in this order:

1. the `traceparent` in the request's `_meta` (SEP-414) → session = trace id
2. the `tunedness.session-id` member of `baggage`
3. `Mcp-Session-Id`, **legacy era only** (the header does not exist in modern)
4. best effort: a hash of `io.modelcontextprotocol/clientInfo` and the remote
   address, bounded by `session.idle_timeout` (default 10 minutes)

Rung 2 sits **above** rung 3 deliberately: the baggage member is the chaining
contract with McpGuard — the outermost proxy resolves the session and injects it,
inner proxies adopt it — and it names one session for the whole chain, while
`Mcp-Session-Id` names only that transport hop. An inner proxy should defer to
the outer one's answer rather than prefer its own transport's identity. The
header still ranks above the best-effort rung because it is an explicit client
declaration.

HTTP `traceparent` and `baggage` **headers** are deliberately not read. The
ladder lives in `_meta`, and a second source would mean two answers to "which
session is this" with no rule for which wins. A test pins that.

The last rung is documented as best-effort rather than as a guarantee, and the
tool always reports which rung answered — in the response (`error.data.session`
plus `regime`), in the `http_request` diagnostic, and through the proxy's own
`describeSessionRegime()`.

---

## Where the boundary with the sibling tool sits

McpGuard's decision records anticipate lifting the proxy's transport skeleton
into a shared internal package. Keeping it clean today makes that day a **move**
rather than a rewrite, so four modules in `packages/proxy/src` deliberately do
not import `@tunedness/agentfuse-core`:

| Engine-free | What it is |
| --- | --- |
| `bridge.ts` | the `Server`/`Client` pair and the passthrough seams |
| `era.ts` | era classification and the same-era assertion |
| `remap.ts` | the pure `_meta` helpers — the single owner of outbound `_meta` |
| `diagnostics.ts` | the stderr writer: prefix, rate limit, `emit()`, `block()` |

`packages/proxy/src/boundary.test.ts` makes that a failing test, in four ways: no
engine-free file imports `@tunedness/agentfuse-core`; none imports a sibling that does;
every name on the list must still exist, so the list cannot rot silently; and the
list of files that *do* import the engine is pinned to exactly
`http-serve.ts`, `stdio-wrap.ts`, `tools-call.ts`, `trip-result.ts`. Adding a
fifth is a decision, not a formality — every entry is one more thing McpGuard
cannot lift without rewriting.

The same file also pins **stdout discipline** for the whole package: no source
file may touch `console.*` or `process.stdout`. In wrap mode stdout is the
agent's JSON-RPC stream, and a single `console.log` in a shared module corrupts
every frame after it — with the blame landing on the wrapped server.

The CLI carries the same rule with one exception: `packages/cli/src/discipline.test.ts`
forbids `console.*`, `process.stdout`, `process.stderr` and `process.exit`
outside `main.ts`, and `host.test.ts` forbids `process.stdin`, `process.on`,
`process.off` and `process.kill` outside `main.ts` and `host.ts`. That is why
every command takes a `CliContext` and returns a number. (`process.exitCode`
rather than `process.exit()`: `exit()` can truncate the last write, which is the
message explaining what went wrong.)

---

## The three optional hooks in the proxy

They share one shape — *the proxy knows an event happened, the host knows what to
do about it* — and all three are optional, with today's behaviour preserved
bit-for-bit in their absence.

| Hook | Status | What it is for |
| --- | --- | --- |
| `ToolCallGuardOptions.traceparentFor(call, decision)` | **exists** | Injects the exporting process's real span id into the upstream `_meta`, so the wrapped server's work hangs beneath AgentFuse's span instead of beside it. It takes `decision` as well as `call` because the span id is stamped at `policy_decision` time — before that, the string to inject does not exist. |
| `StdioWrapOptions.onChildExit(code, signal)` | **proposed** | Would let `wrap` mirror the wrapped server's own exit status. Today the SDK's `StdioClientTransport` drops the code (`_process.on("close", (_code) => …)`) and keeps `_process` private, so `wrap.ts` uses a four-row exit-code table instead of reading a dependency's private field. |
| `StdioWrapHandle.onConnect` | **proposed** | Would remove the CLI's 25 ms unref'd `watchForConnection` interval, which exists only because the bridge is exposed as a getter with no callback and the CLI needs the moment of connection for the `tools/list` catalogue. |

**They have not been consolidated, on purpose.** Two belong to the connection
lifecycle (`StdioWrapOptions`) and one to the tool-call path
(`ToolCallGuardOptions`), and those are different lifetimes: once per connection
against once per `tools/call`. Folding them into a single `hooks` object is work
worth doing when the other two are written *and* the skeleton moves into the
shared package — not before. Three separate optional fields is the readable shape
until then.

---

## Build and test topology

- **ESM only**, `"type": "module"` everywhere, `engines: node >=20.19`.
- **npm workspaces**, not pnpm. `packages/*` plus `bench`.
- **TypeScript project references.** The root `tsconfig.json` has `files: []` and
  references the five projects; `npm run build` is `tsc -b`.
- **Strictness** from `tsconfig.base.json`: `strict` plus
  `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`,
  `verbatimModuleSyntax`, `noImplicitOverride`, `noImplicitReturns`,
  `noFallthroughCasesInSwitch`, `noUnusedLocals`, `noUnusedParameters`,
  `isolatedModules`. `module`/`moduleResolution` are `nodenext`. TypeScript is
  pinned to `^5.9.3`.
- **Tests are typechecked separately.** Each package's tsconfig `exclude`s
  `**/*.test.ts` so `dist/` stays publishable, which would leave tests
  unchecked — so `npm run typecheck` is `tsc -b && tsc -p tsconfig.test.json`.
- **Vitest 5**, configured through the `test.projects` array in
  `vitest.config.ts` (the standalone `vitest.workspace.ts` form is gone).
  **1728 tests across 78 files** at the time of writing.
- **`src/testing/` is excluded** from coverage *and* from the package builds:
  harnesses, scenario doubles, the in-process OTLP receiver, the raw JSON-RPC
  wire client and a forty-line JSON Schema validator. Publishing them would turn
  every test scenario into public contract.
- **Coverage is gated at 90% on `packages/core/src/**` only** — lines, functions,
  branches and statements. The config states the reason: core is the whole
  product's safety net, and if its decisions are wrong then a working agent gets
  halted or a runaway one does not. The proxy and CLI are thin; padding their
  numbers would tell nobody anything. The gate genuinely bites — it was pushed to
  100% and deliberately broken once to prove it.
- **Biome 2.5** for lint and format (`biome check .`). `packages/core/schemas/`
  and `bench/*/results.json` are exempt: those files are a generator's output, so
  their formatting is the generator's business.
- **Changesets 3** with independent per-package versions.

Two test shapes are worth knowing about because they behave differently from the
rest:

- **Real-process tests.** `wrap-process.test.ts`, `cli.test.ts` and
  `approve-process.test.ts` spawn the built `dist/main.js` as an actual process
  over actual pipes, because three of wrap mode's promises are properties of file
  descriptors and cannot be observed in-process: that stdout carries protocol
  frames and nothing else *in raw bytes* (a diagnostic that happens to be valid
  JSON still corrupts the stream), that the child's stderr passes through
  byte-for-byte, and that the exit code says what happened. They carry
  `vi.setConfig({ testTimeout: 20_000 })` — they wait on the machine, not on the
  code.
- **The network-only test.** `model.test.ts`'s cold-download case is the only
  test in the repository that opens a socket to the internet, and it runs only
  under `AGENTFUSE_TEST_DOWNLOAD=1`. Its sibling real-model cases run
  automatically when the model is already in the cache, so a developer who has
  run `agentfuse models install` gets them free and CI does not.

CI runs the five-command gate on Node 20, 22 and 24, with a separate
schema-drift job; the benchmarks live in their own workflow because they need a
23 MB model and minutes rather than seconds. See [Contributing](Contributing) for
the gate itself and [Benchmarks](Benchmarks) for what the benchmark workflow
measures.
