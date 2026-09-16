# AgentFuse

AgentFuse is a **circuit breaker for an agent's tool calls**. It runs as a
transparent MCP proxy between an agent and one of its tool servers, sees every
`tools/call`, and decides — before the call leaves — whether it happens. It
stops semantic loops (the agent asking the same thing over and over in
slightly different words), enforces per-session budgets, and applies per-tool
allow / warn / deny / approve rules from one YAML file. When nothing trips,
results pass through untouched; when something trips, the agent gets a refusal
it can read and act on instead of another wasted round trip. No code change on
either side, and no framework to adopt: if the agent reaches its tools over
MCP, AgentFuse gets in between.

The default mode is `warn`. Every decision is computed, every report is built
and rendered, and the call is forwarded anyway — so you can measure what
enforcement *would* have done to your own traffic before you switch it on. Note
that warn mode leaves **no report files**: the signal is a `would_trip` line on
stderr, or a `loop_detection` event if you turn on telemetry. See
[Trip-Reports](Trip-Reports).

## Where the project actually stands

> **v0.1.0 is prepared but not published to npm.** Every `npx agentfuse …`
> command in this wiki describes the intended shape of the tool, not something
> you can run today. There are two reasons: no release has been cut, and the
> unscoped npm name `agentfuse` belongs to somebody else — registered
> 2026-03-07, version 0.0.1, described as "Intelligent LLM agent cost
> optimization runtime. Coming soon." The `@agentfuse` scope is free, so the
> three scoped packages have no obstacle; the published name of the CLI is an
> open decision. **To try it today: clone, `npm install && npm run build`, and
> run `node packages/cli/dist/main.js`.** See [Installation](Installation) for
> the whole picture.

## The headline numbers, as measured

All of these come from benchmarks in the repository, run against the real
engine — not from a design document.

| | |
| --- | --- |
| Loop detection (recall) | **87.0%** |
| False positive rate | **0.0%** (precision 1.000, F1 0.930) |
| Detection latency | mean 3.53 turns · p50 3 · **p95 5** |
| Added latency per call | **p95 4.84 ms** worst measured · ~0.13 ms rules-only over a pipe |
| Latency budget | p95 < 50 ms — met; 4.84 ms is under a tenth of it |
| Corpus | 200 labelled sessions · 2084 calls · 100 positive / 100 negative, committed to the repo |
| Caught by | deterministic rules 60 · semantic tier 27 |

**The detection target is not met, deliberately.** The product requirements ask
for ≥90% detection at <5% false positives. The false-positive half is met with
room to spare; the detection half is 87.0%, not 90%. Buying those three points
on this corpus means dropping the threshold to 0.845, where the false-positive
rate becomes **16%** — and that trade was declined, because a breaker that cuts
in the wrong place gets removed, and then it catches nothing at all. CI gates on
the measured recall and prints the verdict against the target on every run.
[Benchmarks](Benchmarks) has the full method; [Limitations](Limitations) has the
shapes it misses.

Token and USD figures are **lower-bound estimates** of tool I/O and carry an
`_estimated` suffix everywhere they appear. `max_duration` and `max_calls` are
the exact anchors. A `tools/call` proxy cannot see the model's own tokens —
[Budgets](Budgets) explains what that does and does not buy you.

## Start here

**If you are evaluating it.** Read this page, then [Loop-Detection](Loop-Detection)
for what it can actually catch and [Limitations](Limitations) for what it
cannot. [Benchmarks](Benchmarks) shows how the numbers above were produced and
what they would cost to move. [Design-Decisions](Design-Decisions) is where the
trade-offs are recorded, including the ones that went against the plan.

**If you are installing it.** [Installation](Installation) first — it is the
authoritative page for the npm caveat and for the optional semantic tier, which
is a deliberate second install step with a real cost. Then
[Configuration](Configuration) for the policy file, [CLI](CLI) for the commands,
and [Recipes](Recipes) for worked setups. Start in `warn` mode and read
[Trip-Reports](Trip-Reports) before you go anywhere near `enforce`. If something
misbehaves, [Troubleshooting](Troubleshooting).

**If you are hacking on it.** [Architecture](Architecture) for the package
boundaries and the dependency direction that is enforced by tests,
[Design-Decisions](Design-Decisions) for why things are the way they are, and
[Contributing](Contributing) for the gate every change has to pass.
[Roadmap](Roadmap) lists what is deliberately absent from v0.1.0 and where it
is headed.

The root [README](https://github.com/Tunedness/AgentFuse/blob/main/README.md)
is the quickstart and the feature tour, and this wiki does not repeat it. The
wiki is for the depth a README cannot hold.

## The pages

| Page | What it answers |
| --- | --- |
| [Installation](Installation) | How to get it today, what the optional semantic tier costs, every environment variable, and how to wire it into an MCP client. |
| [Configuration](Configuration) | Every key of `fusepolicy.yaml`, what it defaults to, and how the policy file is found. |
| [CLI](CLI) | Every command, flag, exit code and output stream. |
| [Recipes](Recipes) | Worked configurations for real situations, end to end. |
| [Loop-Detection](Loop-Detection) | How the deterministic rules and the semantic tier work, and why the calibrated defaults are what they are. |
| [Sessions and identity](Sessions-and-Identity) | What a session scopes, and how it is decided now that the protocol has none. |
| [Budgets](Budgets) | What is exact, what is estimated, and what happens when a limit is crossed. |
| [Approvals](Approvals) | Putting a human in the loop: the socket, the webhook, and the semantics of a reset. |
| [Trip-Reports](Trip-Reports) | What a report contains, how to read it, and what the agent is told. |
| [Telemetry](Telemetry) | The four OTLP event types, what they carry, and what enabling them does not install. |
| [Architecture](Architecture) | The four packages, the decision pipeline, and the boundaries tests enforce. |
| [Security](Security) | Trust boundaries, the fail-open and fail-closed ledger, and what is deliberately not claimed. |
| [Design-Decisions](Design-Decisions) | The architecture decision records in prose, including the ones that were revised under measurement. |
| [Benchmarks](Benchmarks) | The corpus, the ROC sweep, the chosen operating point, and the latency table. |
| [Limitations](Limitations) | What it misses, what it cannot see, and where the design is at its edge. |
| [Troubleshooting](Troubleshooting) | Symptoms, causes, and the diagnostics that tell them apart. |
| [Contributing](Contributing) | Repository layout, the verification gate, and the house rules. |
| [Roadmap](Roadmap) | What is out of scope for v0.1.0 on purpose, and what comes next. |
| [Glossary](Glossary) | The vocabulary — MCP eras, sessions, fingerprints, tiers, trip codes, staleness. |

## What v0.1.0 is not

- **A guarded HTTP gateway.** `agentfuse serve` binds an endpoint and resolves
  session identity, but it does **not** forward tool calls; it says so in
  `--help`, on startup, and in every response. Protection lives in `wrap` mode.
- **A Python in-process SDK**, deferred until the core API settles.
- **Exact token accounting.** The route to it is a local usage-ingest endpoint,
  and it is not in this release.
- **≥90% loop detection**, as above.
- **A2A traffic, framework plugins, or a cost dashboard.**

Licensed Apache-2.0.
