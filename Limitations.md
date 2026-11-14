# Limitations

This page is a feature. Everything below was measured or decided, and it is
collected here so nobody has to discover it in production.

For each item: **what it is**, **how it was found**, **what to do about it**, and
where it is known, **what would lift it**.

Nothing here is speculative. Every number traces to `bench/detection/results.md`,
`bench/latency/results.md`, `.ssot/PRD.md` §6, or a numbered architecture
decision record. [Benchmarks](Benchmarks) is the method behind them and
[Loop-Detection](Loop-Detection) is the mechanism they describe.

---

## Detection quality

### 1. The ≥90% detection target is not met — 87.0%

**What it is.** PRD §6's headline requirement is ≥90% loop detection at <5%
false positives. v0.1.0 measures **87.0% detection at 0.0% false positives**
(precision 1.000, F1 0.930, TP 87 / FN 13 / FP 0 / TN 100) on 200 labelled
sessions. The false-positive half is met with room to spare. The detection half
is not.

**How it was found.** The phase 9 threshold sweep over 3198 candidate operating
points. **None of them met both PRD §6 targets.** The chosen point is the best
of those that hold the false-positive line with a margin the model can actually
resolve.

**The exact trade, with the rows from the ROC table:**

| threshold | recall | FP rate | |
| --- | --- | --- | --- |
| 0.845 | 90.0% | **16.0%** | the only way to reach the target |
| 0.870 | 88.0% | 5.0% | excluded — PRD's cap is strict, `< 5%` |
| 0.890 | 88.0% | 1.0% | excluded — margin below the resolution floor |
| **0.905** | **87.0%** | **0.0%** | chosen |

So: **three points of recall, for 0% instead of 16% false positives.** That is a
deliberate product decision taken with the numbers on the table, not a rounding
afterwards. The justification is PRD §8's first risk: a circuit breaker that
cuts in the wrong place gets removed, and then it catches nothing at all, while
a loop it misses is only expensive.

The two in-between rows were rejected for two different reasons, neither of them
chosen after the fact. `0.870` fails PRD's own cap, which is strict: `< 5%`, not
`≤ 5%`. `0.890` passes that cap but fails the margin rule fixed in the runner
before any number was seen — a candidate must stand at least 0.004 from the
nearest session that would flip, twice the embedder's ±0.002 resolution floor,
and 0.890's margin to the nearest honest session falls below the floor itself.
Below that a threshold is not a calibration, it is a line through one particular
200 sessions.

**What to do about it.** Do not treat the breaker as complete coverage of loop
behaviour. Run `warn` mode on your own traffic first and read the `would_trip`
counts — that number is about your workload, where this one is not. Keep
`budgets.max_calls` and `budgets.max_duration` configured as the backstop; they
are exact and they catch what detection misses (see [Budgets](Budgets)).

**What would lift it.** Both routes are known and both are post-v0.1.0, recorded
in PRD §6 and ADR-002: (a) a **second tier for windows near the threshold** —
cheap and consistent with the existing design, and the preferred route; or (b) a
**stronger embedding model**, which reopens ADR-003's install-size decision and
would invalidate the current `threshold`. CI gates on the measured recall and
prints the PRD verdict on every run, so the number cannot drift quietly in
either direction. See [Roadmap](Roadmap).

---

### 2. Rewording is not separable with this embedder

**What it is.** All 13 missed sessions are one scenario. `reworded-retry` — the
same question asked again in different words, answered the same way — is caught
**7 of 20**. Every other positive scenario is 20/20.

**How it was found.** The per-scenario critical-threshold distribution. Read two
numbers together:

| | critical threshold |
| --- | --- |
| `reworded-retry` (positive) | min 0.6545 · **median 0.8491** · max 0.9561 |
| `list-traverse-process` (negative) | min 0.8229 · median 0.8573 · **max 0.8982** |

More than half the reworded sessions sit *below* the hardest honest session in
the corpus. No horizontal line separates them, at any value, so this is a
finding rather than a tuning problem. The seven that are caught are the ones
whose critical thresholds run up toward 0.9561.

**The half that is genuinely hopeless** is the sub-scenario where the tool echoes
the query back into its answer (`No issues matched "<query>" in <repo>.`). Both
the request *and* the response move every turn, and the only fact that would
identify the loop — "the intent is unchanged" — is present in no in-band signal
at all. The corpus splits `reworded-retry` 50/50 between a fixed answer phrasing
and this echoing form specifically so the easy case is not the only case
measured.

**What to do about it.** Rely on budgets for this shape. An agent rewording the
same failed question will hit `max_calls` or `max_duration`, and those limits
are exact. If your agents do this often, `max_calls` is the control that works.

**What would lift it.** A stronger embedding model, or a second tier that can
ask a different question about a borderline window. An LLM judge on windows near
the threshold would very likely separate these sessions — it is the one signal
that can read "same intent, new words" — and it is affordable precisely because
it would run on a small fraction of windows. Not in v0.1.0, and it needs an ADR.

---

### 3. One pagination shape is held by a single axis

**What it is.** The `pagination-sweep` variant where the offset lives inside the
SQL string (`… LIMIT 100 OFFSET 300`) and there is no `cursor` argument at all
reaches about **0.99 on the cosine axis**. The only thing holding it below the
threshold is answer staleness — the fact that each page returns different rows.

**How it was found.** The ablation and the per-scenario distributions. A third of
the 20 pagination sessions are built in exactly this shape on purpose, so the
`cursor` exemption cannot rescue them and only the second axis can.

**What it means in practice.** **A server that truncates its result text weakens
this protection.** If pages come back as "100 rows returned" with no row content,
the staleness axis sees identical answers, both axes converge, and an honest
pagination sweep can trip. The corpus's postgres pages carry real row ids
(`100 rows (ids 301–400), kinds: login, logout, refresh`), which is what keeps
staleness low.

**What to do about it.** If a wrapped server returns terse, content-free results
for paginated reads, give that tool a per-rule `loop_detection` override — raise
`semantic.threshold`, or set `semantic.enabled: false` for it and let the
deterministic rules handle it. Watch for `LOOP_SEMANTIC` trips on read/list tools
in `warn` mode; that is the symptom. See [Configuration](Configuration).

**What would lift it.** Nothing in-band. The proxy sees what the server returns;
a server that says nothing gives the detector nothing to measure.

---

### 4. `list-traverse-process` is the binding negative, and the corpus is harder than reality

**What it is.** The session that squeezes the threshold is a list-then-read-each-file
traversal — 7 to 13 `read_file` calls long enough to fill the window on their
own. Its maximum critical threshold, 0.8982, is the nearest negative to the
chosen 0.905, giving the operating point its measured margin of **0.0068**.

**How it was found.** The margin calculation in `pickOperatingPoint`, and then a
deliberate decision **not** to fix the corpus. The file contents the corpus
reads are templated, so they look more alike than real source files do. That
makes this negative *more* loop-like than reality.

Changing it would have improved the headline number and would have been
weakening the trap, so it stays — and the consequence is written down: **the
threshold errs conservative on purpose.** On real traffic, where files differ
from each other far more than templated ones do, the margin should be wider than
0.0068 and this shape should be further from tripping, not closer.

**What to do about it.** Nothing. This one is a limitation of the *measurement*
that biases the product in the safe direction: a real traversal is less likely
to trip than the corpus suggests. If you see one trip anyway, it is worth a bug
report, because the corpus predicted it would not.

---

## The embedder

### 5. Thresholds finer than ±0.002 are noise

**What it is.** `model_quantized.onnx` is **dynamically** quantised: the
activation scale is derived from the whole input tensor, so a text embedded
beside different neighbours comes back slightly different. One text embedded
alone versus inside a batch of six measured **cosine 0.9983 against itself**.
Inside the same batch the same input is bit-identical.

**How it was found.** Phase 4, measuring the embedder before phase 9 calibrated
anything against it — which is the only order in which the finding is useful
(ADR-003 records it).

**What it means.** The finest resolution at which a score means anything is
**±0.002**. No threshold may be calibrated finer. This is why the sweep's
threshold grid steps by 0.005, why the operating point had to stand 0.004 from
the nearest flip, and why the higher-recall rows at 0.870 and 0.890 were
rejected despite being real rows in a real table.

**What to do about it.** Do not hand-tune `semantic.threshold` in increments
below 0.005. A change of 0.001 is not a change.

**What would lift it.** An fp32 export of the model, roughly 90 MB against the
current ~23 MB. ADR-003 chose int8 for install size and phase 4 did not reopen
that decision.

---

### 6. The calibration belongs to exactly one model

**What it is.** `threshold: 0.905` is a property of `Xenova/all-MiniLM-L6-v2`
int8's embedding space, not of loop detection in general. **Changing
`loop_detection.semantic.model` invalidates `threshold`.**

**How it was found.** It follows from the method, and ADR-002's amendment states
it as a consequence: *"the calibration belongs to one model; if the operator
changes `semantic.model`, `threshold` becomes invalid and has to be
recalibrated."*

**The same applies to the embedded text.** `loop/embed-text.ts` is the single
place the text is spelled precisely because it is a contract: change the format
and every calibrated threshold loses its meaning, and two AgentFuse versions
would score the same session differently.

**What to do about it.** Nothing stops you pointing `semantic.model` somewhere
else — but do not expect 0.905 to survive it, and do not report a false-positive
rate measured under one model as if it applied to another. If you change the
model, you own the recalibration: the benchmark harness in `bench/` is the tool
for it, and it is in the repository.

**What would lift it.** Nothing; this is inherent. What *would* help is shipping
per-model calibration tables, which is a plausible future addition and not in
v0.1.0.

---

### 7. The semantic tier costs a deliberate second install step

**What it is.** The semantic tier needs `@tunedness/agentfuse-embeddings-local`, which no
published AgentFuse package depends on. Installing it is not free.

**How it was found.** Measured in phase 4, and it changed ADR-003 twice.

| What | Measured |
| --- | --- |
| `onnxruntime-node` tarball, compressed | **113,507,888 B (113.5 MB)** |
| the same, unpacked | **292 MB** (registry reports `dist.unpackedSize` 301,068,136) |
| `node_modules` growth for the two packages | 177 MB → 472 MB (**+295 MB**) |
| on **linux/x64**, a CUDA runtime fetched from nuget.org by postinstall | **236,037,232 B (236 MB)** — for a GPU runtime this code never loads |
| the model itself, three files | **23,684,397 B (~23.7 MB)**, downloaded on first use |
| session open (sha256 of 23 MB + graph optimisation) | 75 ms |
| one batch of eight embeddings | 10.7 ms |

The 236 MB is the sharp edge: `onnxruntime-node`'s postinstall reads a platform
manifest whose `linux/x64` entry asks for `cuda12`, those binaries are
deliberately absent from the npm tarball, so every install downloads them —
outside any npm cache, so once per install and once per CI job. Before the fix
that was roughly **944 MB per CI run** across four jobs.

**What to do about it.** On linux/x64, install with
`ONNXRUNTIME_NODE_INSTALL=skip`. Nothing is lost: the session is pinned to
`executionProviders: ['cpu']` because this is a background embedding queue on a
developer's machine, not a training rig. [Installation](Installation) is the
authoritative page.

**If you skip the tier entirely**, the deterministic rules remain fully
functional and catch 60 of the 87 loops the benchmark detects. In `mode: warn` a
configured-but-missing package prints a warning and runs rule-only; in
`mode: enforce` it **refuses to start** (exit 4), because you asked to be
protected by something named in your policy and silently substituting a subset
would be the wrong call. `semantic.provider: none` turns the tier off
deliberately and silences both.

---

## The architecture of detection

### 8. Semantic detection is always one turn late

**What it is.** The semantic tier's verdict is applied on the **next** call of
the session, never the call that completed the window. A window that converges
after call `i` stops call `i + 1`.

**How it was found.** It is the design, not a defect: ADR-002 puts the embedding
computation on an asynchronous queue precisely so an ONNX forward pass cannot sit
inside the 50 ms p95 budget, and accepts the one-turn cost explicitly — a loop
caught one call late is far cheaper than a loop not caught at all.

**What it costs, measured.** Detection latency is mean **3.53 turns**, p50 3,
**p95 5**, max 5 — counted from where the loop actually starts, since the corpus
gives every positive a prelude of unrelated calls so the number cannot be
flattered.

**One corollary worth knowing:** a window that converges on the **last** call of
a session stops nothing, because there is no next call to land on. That is
correct behaviour — the agent stopped by itself — and the benchmark scores it
that way.

**What to do about it.** Nothing, unless one wasted turn is intolerable for your
workload, in which case the deterministic rules are the tier that answers
synchronously and `exact_repeat.count: 2` is the most aggressive honest setting.

---

### 9. The embedding queue never batches under steady load

**What it is.** The queue batches up to 8 texts per `embed()` call, and in
practice it almost never gets to. Measured through a real pipe: **300 batches
for 300 jobs.**

**How it was found.** The latency benchmark prints the queue's own counters.
Under a steady arrival rate the worker is always idle when the next call
completes, so it takes a batch of one and pays the model's fixed per-inference
cost every single time. Phase 4 measured a batch of eight at 10.7 ms, so eight
batches of one cost several times what one batch of eight would.

**What it costs.** This is most of the gap between the rule-only and semantic
rows over a pipe: **p95 0.134 ms rules-only versus 4.737 ms with the semantic
tier**, against a 50 ms budget.

**Why it was not fixed.** The queue cannot wait for company because it owns no
timer — core has no clock of its own, and phase 3 rejected a `Scheduler` port for
that reason. The only alternative, holding jobs until a deadline checked on the
*next* `enqueue`, would leave the tail of a short session unscored. That trades
detection coverage for latency in a budget with ten times the headroom it needs,
so **it was recorded rather than taken.**

**What to do about it.** Read the ~4.8 ms figure, not the 0.2 ms figure, as the
cost of a real installation with the semantic tier on. The rule-only rows are
what you pay without it.

**What would lift it.** An injected scheduler port, or a host-provided timer
that the queue could use without core growing a clock. It is a small change with
a real architectural cost, and it needs a decision record.

---

### 10. A session can be scored incompletely, and says so

**What it is.** The queue is bounded at 64 jobs and sheds load. An agent calling
faster than the model can embed loses calls out of the semantic window —
measured in the in-memory tier as **1135 of 1200 jobs dropped on overflow**. A
provider that fails loses them entirely.

**How it was found.** By design, and confirmed by the latency benchmark's
counters. Shedding is the decoupling working, not a fault.

**What it means.** The session is marked `degraded`, with two distinct causes so
a report cannot mislead:

| Cause | Meaning |
| --- | --- |
| `sampled` | Load was shed. The window is sparser than the policy asked for. |
| `unavailable` | The provider failed. **Nothing** was scored; only the deterministic rules ran. |

`unavailable` overrides `sampled` and cannot be downgraded later. The
deterministic rules keep working in both cases, and **no failure path here can
ever fail a tool call.**

**What to do about it.** Check for `degraded` in the session summary before
trusting an absence of semantic trips. See [Trip-Reports](Trip-Reports).

---

## What the proxy structurally cannot see

### 11. It cannot see the model's own tokens

**What it is.** AgentFuse stands on `tools/call`. It sees the arguments going
into a tool and the result coming back. It does **not** see the system prompt,
the completion, reasoning tokens, or any turn that called no tool.

**How it was found.** ADR-007 records it as a decision rather than a gap to be
papered over: PRD promises token and USD limits, so the shortfall has to be
named.

**What it means.** Every token and dollar figure AgentFuse produces measures one
thing — the content your tools injected into the context — and is a **lower
bound** on real usage, sometimes by a lot. The naming convention is binding
across the schema, the reports and the telemetry: anything estimated carries the
`_estimated` suffix, and every report that prints one prints the floor warning
in plain text beside it.

| Limit | Status |
| --- | --- |
| `budgets.max_duration` | **exact** — wall clock |
| `budgets.max_calls` | **exact** — forwarded `tools/call` count |
| `budgets.max_tokens_estimated` | an estimate of tool I/O only |
| `budgets.max_usd_estimated` | that estimate × your own `pricing` table |

The token count is at least not a `bytes/4` guess — it comes from a real
tokenizer (`gpt-tokenizer`, `o200k_base`) over the serialised arguments and
results, because that heuristic drifts badly on the code and JSON tools actually
carry. The dollar figure needs your `pricing` table because a `tools/call` proxy
cannot know which model is running.

**What to do about it.** Reach for `max_duration` and `max_calls` first and trust
them. Use the estimates as a tripwire — "something is very wrong" — never as an
invoice. [Budgets](Budgets) has the detail.

**What would lift it.** A local usage-ingest endpoint (`POST /v1/usage`) that an
LLM gateway or agent framework pushes real usage to, replacing the estimate.
Named in ADR-007, deliberately not in v0.1.0.

---

### 12. It cannot see traffic that does not go over MCP

**What it is.** AgentFuse is positioned as a transparent MCP proxy (ADR-001).
An agent that reaches a capability by any other route — a direct HTTP client, a
framework's built-in tool, a shell call from inside the agent process — is
invisible to it, and so are the loops and the spend that happen there.

**How it was found.** It is the consequence ADR-001 accepts in exchange for not
maintaining an N-frameworks × M-versions plugin matrix. PRD §8 lists it as a
risk with its own mitigation path.

**What to do about it.** Route what you want guarded through MCP, and wrap each
server (see [Recipes](Recipes)). Treat anything else as unguarded, and remember
budgets are per session, so a partially-routed agent produces partial counts.

**What would lift it.** The P1 in-process SDK / library mode — no proxy, a
wrapper inside the agent process — and, longer term, A2A support.

---

## Scope boundaries in v0.1.0

### 13. `serve` is not a guarded gateway

**What it is.** `agentfuse serve` binds a real HTTP endpoint (default
`127.0.0.1:8765/mcp`), loads the policy exactly as `wrap` does, resolves session
identity through the documented ladder, reports which rung answered, and serves
`GET /healthz`. **It does not forward tool calls.** Every MCP method is answered
with a JSON-RPC error that names the resolved session and points at
`agentfuse wrap`.

**How it was found.** Phase 6b, writing the command, and recorded as ADR-008.
The boundary is structural rather than a missing feature: guarding traffic needs
one upstream connection per downstream connection, and multiplexing callers onto
one upstream would quietly break sampling, elicitation and roots, because on the
legacy protocol era the server pushes those without naming the caller. Over HTTP
that means an upstream pool keyed by resolved session — a design that deserves
its own decision record.

**Why it ships at all.** Because publishing a gateway that does not guard would
be worse than publishing an endpoint that says so. The limits are printed in
`--help`, in the startup line, and **in every single response**, so nobody
deploys it believing they are covered. What it is good for today: proving the
endpoint is reachable through your proxy or load balancer, and seeing which
session key your requests resolve to before you depend on it. The command line
is already the one the future gateway will take.

**What to do about it.** **Protection lives in `wrap` mode.** Install it there.

**What would lift it.** The P1 gateway, whose entry point is already decided
(`packages/proxy/src/http-serve.ts`, not the CLI) and which plugs in *behind*
the existing Fetch bridge rather than replacing it — a handler substitution, not
a rewrite. The one open decision is the upstream pool key, and the constraint is
already known: one upstream client per downstream connection, so the key can be
at most as coarse as the session id.

---

### 14. Protocol era translation is out of scope

**What it is.** The MCP SDK groups spec revisions into two eras: `legacy`
(`2024-10-07` … `2025-11-25`) and `modern` (`2026-07-28`). AgentFuse supports
both — **but it does not translate between them.** The proxy is transparent to
era, which means **both sides must speak the same era.** A legacy client in front
of a modern server, or the reverse, is not a supported topology.

**How it was found.** ADR-005 states it as an explicit scope exclusion, taken
when the official SDK split into v2 packages.

**What to do about it.** Match the eras. In `wrap` mode this is rarely an issue
because you are wrapping a specific server for a specific client; if they
disagree, the fix is on one of the two ends, not in AgentFuse.

Related, and also deliberate: the frozen HTTP+SSE transport
(`@modelcontextprotocol/server-legacy`) is **not supported**. The supported
transport set is stdio and Streamable HTTP.

---

### 15. No A2A, and no Python in-process SDK

**A2A traffic** is P1 in PRD §5 and absent from v0.1.0. Agent-to-agent calls are
not `tools/call` and nothing in the proxy sees them.

**A Python in-process SDK** — library mode, no proxy, a wrapper inside the agent
process — is deferred by ADR-005 until the core API settles. The reasoning is
that publishing a second language binding against an API that is still moving
would fix the API prematurely.

Also deliberately absent, for completeness: framework plugins (ADR-001's whole
point is to avoid that matrix) and a cost dashboard, which belongs to the
platform's Control Plane rather than here. See [Roadmap](Roadmap).

---

### 16. v0.1.0 is prepared but not published to npm

Every `npx @tunedness/agentfuse …` line in this wiki describes the intended shape of the
command rather than something you can run today. To try it now: clone,
`npm install && npm run build`, and run `node packages/cli/dist/main.js`.

[Installation](Installation) is the authoritative page for this, including the
naming decision behind it (`@tunedness/agentfuse`, ADR-012). It is not repeated here.

---

## The measurement itself

### 17. The corpus is synthetic, and real-traffic recall is unknown

**What it is.** Every number on [Benchmarks](Benchmarks) comes from 200
generated sessions written by the same people who wrote the detector. No
measurement on real agent traffic exists.

**What has been done to make it worth something anyway:**

- The **negatives were written to be hard**, and one of them was deliberately
  left *harder than reality* rather than softened after the numbers came in.
- Two positive scenarios (`reworded-retry`, `drifting-loop`) are
  **semantic-only by construction** — no repeated fingerprint, no error, no
  periodicity — so the deterministic rules cannot take credit for them.
- The corpus is **seeded and byte-reproducible**, pinned by a sha256 test, so
  the numbers are falsifiable rather than anecdotal.
- The chosen point is re-run through the **real engine with the real detector**,
  and the sweep model and the engine agree on all 200 sessions.
- The **selection rule was written before the numbers were seen** and not
  changed afterwards.

**What it still does not establish.** That 87.0% and 0.0% describe your traffic.
Real agents produce shapes this corpus does not contain, and a synthetic corpus
cannot tell you which.

**What to do about it.** Use `warn` mode. Everything runs, every decision is
computed, every trip report is written, `wouldTrip: true` is recorded, and the
call is forwarded anyway. That counter, on your traffic, is the only
false-positive rate that should decide whether you enforce. Nothing in this
project asks you to trust ours on your workload.

**What would lift it.** Recall and false-positive rates from real deployments,
which is what the adoption half of PRD §6 is for. It is also why `warn` is the
default rather than an opt-in.

---

## Summary

| Limitation | Severity | Mitigation available today |
| --- | --- | --- |
| 87.0% detection, not 90% | known trade | budgets as backstop; `warn` mode to measure your own rate |
| `reworded-retry` not separable | hard limit of this embedder | `max_calls` / `max_duration` |
| Terse paginated results weaken one axis | conditional | per-rule `loop_detection` override |
| ±0.002 threshold resolution floor | hard limit | do not tune below 0.005 steps |
| Calibration is model-specific | hard limit | recalibrate with `bench/` if you change the model |
| One-turn semantic delay | by design | deterministic rules answer synchronously |
| Queue never batches | recorded, not fixed | budget has 10× headroom; read 4.8 ms not 0.2 ms |
| Blind to the model's own tokens | structural | use `max_duration` / `max_calls`, the exact anchors |
| Blind to non-MCP traffic | structural | route what matters over MCP |
| `serve` does not guard | v0.1.0 scope | use `wrap` |
| No era translation | scope | match eras on both sides |
| No A2A, no Python SDK | scope | — |
| Semantic tier install cost | measured | `ONNXRUNTIME_NODE_INSTALL=skip`, or run rule-only |
| Synthetic corpus | measurement limit | `warn` mode on your own traffic |

---

## Where to go next

- [Loop-Detection](Loop-Detection) — the mechanism, and which knob addresses
  which symptom.
- [Benchmarks](Benchmarks) — the corpus, the sweep, the selection rule, and the
  full latency table.
- [Design-Decisions](Design-Decisions) — the decision records behind the scope
  boundaries above.
- [Roadmap](Roadmap) — what is deliberately absent and what comes next.
- [Troubleshooting](Troubleshooting) — if something on this page is happening to
  you right now.
