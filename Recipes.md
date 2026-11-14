# Recipes

Policies written for situations, not for keys. Each recipe is a problem, the
fragment that addresses it, and what it costs — because every one of these costs
something.

Every fragment on this page is a complete, valid policy: each was checked with
`agentfuse validate` against the built CLI. Paste one into `fusepolicy.yaml` and
it will load. For what each key means, see [Configuration](Configuration); for
the commands, [CLI](CLI). v0.1.0 is not on npm yet — see
[Installation](Installation) for how to run the CLI today.

---

## 1. Observe a new agent safely before enforcing anything

**Problem.** You have an agent that works. You want to know whether AgentFuse
would break it before you let AgentFuse break anything.

```yaml
version: 1
mode: warn

report:
  dir: .agentfuse/reports
  recent_calls: 40
```

That is the whole thing. `mode: warn` is the default, so even `version: 1` alone
would do this — the explicit line exists so that turning it up later is an edit
to a visible setting rather than the discovery of a default.

`warn` is not a dry run. Every guard runs, every decision is computed, every trip
report is written to `report.dir`, and the call is forwarded anyway. A decision
that *would* have broken the circuit is recorded with `wouldTrip: true` and
printed on stderr as a `would_trip` line.

Run your agent normally for a while, then look:

```sh
agentfuse report list        # what would have tripped, newest first
agentfuse report last        # the most recent one, rendered
```

`recent_calls: 40` is raised from the default 20 because in this phase the report
is the whole product: you want to see enough of the call sequence before a trip
to judge whether the trip was right.

**What it costs.** Nothing is blocked, which means nothing is protected either. A
runaway loop during this phase costs you the full loop. It also costs disk: every
would-be trip writes a file.

**Where it ends.** Read the reports. If the trips are the ones you want, flip to
`mode: enforce` — or try it without editing the file:

```sh
agentfuse wrap --mode enforce --name filesystem -- <server command>
```

Nothing in this repository asks you to trust the measured false-positive rate on
*your* workload. The measured numbers are on a committed corpus; the `warn`-mode
counter is on your traffic. See [Benchmarks](Benchmarks).

---

## 2. Cap a runaway agent by wall clock and call count alone

**Problem.** You do not want to think about loop detection, install an embedding
model, or tune a threshold. You want a hard ceiling on how long an agent can run
and how many tool calls it can make, and you want that ceiling to be exactly what
it says.

```yaml
version: 1
mode: enforce

budgets:
  max_duration: 20m
  max_calls: 150
  on_exceeded: halt

loop_detection:
  semantic:
    provider: none
```

`max_duration` and `max_calls` are the two **exact** limits: wall clock
(`now - startedAt`, not summed tool time) and a count of forwarded `tools/call`.
No model, no network, no estimate, nothing to calibrate. In `wrap` mode one child
process is one session, so "per session" means precisely what you expect.

`provider: none` is the documented off switch for the semantic tier. Setting it
silences every warning about the optional package — without it, a policy asking
for `provider: local` under `mode: enforce` with the package absent is a **hard
failure, exit 4**.

`on_exceeded: halt` rather than the schema's `require_approval` default: a blown
budget never un-blows, so `require_approval` there means a prompt for every
remaining call of the session rather than one decision.

Note that `max_tokens_estimated` and `max_usd_estimated` still have their
defaults (400000 and $5) and will still trip. If you want the two anchors to be
the *only* limits, that is a deliberate raise:

```yaml
budgets:
  max_duration: 20m
  max_calls: 150
  max_tokens_estimated: 100000000
  max_usd_estimated: 10000
  on_exceeded: halt
```

**What it costs.** You get no semantic loop detection at all — the three
deterministic rules still run (see recipe 4), but the loop that changes shape
every turn and makes no progress will run until it hits `max_calls`. A budget
halt is also blunt: it stops the agent at 150 calls whether call 150 was the
loop's or the answer's.

---

## 3. Guard destructive tools by glob, leave reads alone

**Problem.** The agent needs to read anything and list anything. It must never
reach a shell. Deletes need a person. Writes you want to watch first.

```yaml
version: 1
mode: enforce

tools:
  # Reads first, and idempotent: repeating an identical read is wasteful, not
  # dangerous, so the exact-repeat threshold doubles (3 → 6) for these.
  - match: "fs__read_*"
    action: allow
    idempotent: true
  - match: "*__list_*"
    action: allow
    idempotent: true

  # Never.
  - match: "shell__*"
    action: deny
    note: "this agent has no shell"

  # A person, every time.
  - match: "*__delete_*"
    action: require_approval
    note: "deletes are not reversible here"
  - match: "*__drop_*"
    action: require_approval
    note: "deletes are not reversible here"

  # Watch these before refusing them.
  - match: "fs__write_*"
    action: warn
    note: "watching writes before enforcing them"

  # First match wins, so this is the default for everything unlisted.
  - match: "*"
    action: allow

approvals:
  timeout: 5m
  on_timeout: deny
  gateways: [cli]
```

Three things about `tools` that this recipe depends on:

**First match wins**, so **order is the policy**. If `- match: "*"` were at the
top, none of the rules below it would ever run. `agentfuse validate` prints the
rules in match order, which is the cheapest way to check you got it right.

**The subject is `"<server>__<tool>"`** — the server half is the alias from
`--name`. So `fs__read_*` governs `read_file` on the server you called `fs` and
nothing on any other server, and `*__delete_*` reaches deletes everywhere.

**The glob grammar is `*` and `?`, anchored at both ends.** `*` spans any
characters *including* `_`. So `shell__*` matches `shell__exec` and does **not**
match `my_shell__exec`. There is no globstar, no character class, no negation.

**What it costs.** Two things, and both bite in practice.

The `deny` and `require_approval` rules only take effect under `mode: enforce`.
In `warn` mode this whole block is computed and reported and every call is
forwarded, and nobody is ever prompted.

`require_approval` under `enforce` needs a channel that reaches somebody. With
`gateways: [cli]` that is the unix socket and the prompt on stderr — fine for an
operator watching a terminal, useless for an unattended run, where every delete
will hang for five minutes and then be denied. If the run is unattended, either
use `deny` (honest and instant) or add the webhook (recipe 7).

`idempotent: true` does exactly one thing: it doubles the exact-repeat threshold
for the matching rule. It is not a permission, it does not affect the semantic
tier, and it is **operator-asserted** — the server's own `idempotentHint` is a
separate switch with a different default (see the anti-recipes).

---

## 4. Run with no model at all, and know what you still get

**Problem.** You cannot or will not install ~301 MB of ONNX runtime binaries.
You want to know what a plain install actually protects you from.

```yaml
version: 1
mode: enforce

loop_detection:
  window: 5
  semantic:
    provider: none
  exact_repeat:
    count: 3
  error_repeat:
    count: 3
  cycle:
    max_period: 4
  on_trip: halt
```

The deterministic tier needs no model, no network, and has no measurable latency.
Three rules, and they are not a subset of a real product — the open-core rule is
that the core has to be genuinely useful without the commercial layer, and here
that cashes out as a rule tier that is complete on its own.

- **`exact_repeat`** — the same tool with byte-identical arguments N times,
  **and the earlier results agreeing too**. The answer condition is what keeps it
  off a converging build-test loop: an agent whose repeats keep returning
  something new is being told something new.
- **`error_repeat`** — the same error signature N times in a row, with volatile
  parts (temp paths, hex ids, numbers) masked so two instances of one failure
  land together. It counts the *trailing* run, so switching tools after three
  failures is not punished.
- **`cycle`** — A→B→A→B and longer rotations up to `max_period`, where no single
  tool ever reaches the exact-repeat threshold.

**What it costs, measured.** On the committed 200-session corpus, the rules catch
**60 of the 87** loops AgentFuse detects; the semantic tier accounts for the
other 27. So you keep roughly two thirds of the detection for none of the install
cost. What you give up is exactly the shape the rules cannot see: the agent that
asks the same thing in different words every turn, where no two fingerprints
match and no error repeats.

**Note the difference between `provider: none` and simply not installing the
package.** `provider: none` is a decision: nothing warns, nothing fails.
`provider: local` with the package absent is a warning in `warn` mode and a hard
**exit 4** in `enforce` — because you asked to be protected by a detector that
is not here, and starting anyway would be AgentFuse deciding on your behalf that
a subset was close enough.

---

## 5. A paginating or bulk-editing agent that must not be flagged

**Problem.** Your agent sweeps a search API page by page, or applies the same
edit to forty files. Every call looks like the last one. It is honest work, and
you do not want it halted.

First, know which tier you are fighting. **Pagination is a semantic-tier
problem** — the fingerprints differ (page 2 is not page 1), so `exact_repeat`
never sees it, but the embeddings are nearly identical. **Bulk editing is
usually neither**: the arguments differ and the answers differ, so both tiers
leave it alone. Check `agentfuse report last` for the `trigger.code` before
tuning anything: `LOOP_EXACT_REPEAT`, `LOOP_ERROR_REPEAT`, `LOOP_CYCLE` and
`LOOP_SEMANTIC` are four different problems with four different fixes.

Then fix it **per rule**, not globally:

```yaml
version: 1
mode: enforce

loop_detection:
  window: 5
  min_calls: 5
  semantic:
    threshold: 0.905

tools:
  # A paginated sweep. Demand a tighter score and demand it twice.
  - match: "search__search_*"
    action: allow
    loop_detection:
      window: 3
      semantic:
        threshold: 0.96
        consecutive_windows: 2

  # A bulk editor that legitimately repeats one call shape. Record the trip,
  # do not act on it.
  - match: "gh__update_issue"
    action: allow
    loop_detection:
      exact_repeat:
        count: 8
      on_trip: warn

  - match: "*"
    action: allow
```

**Which knobs actually help, in order of how much.**

1. **`semantic.threshold`, per rule.** The direct knob. But it is bounded from
   below by the embedder's own resolution floor: the int8 model is dynamically
   quantised, so one text embedded alongside different neighbours comes back
   slightly differently — worst measured, cosine `0.9983` against itself.
   A threshold moved by less than ±0.002 is not a change, it is noise. And a
   pagination sweep with the offset inside the SQL and no `cursor` argument
   reaches **0.99** on the cosine axis, so there may be no threshold that
   separates it: the only thing holding that shape is the staleness axis.
2. **`semantic.consecutive_windows: 2`, per rule.** Demands that the window stay
   converged as it slides, rather than converging once. Real protection against a
   momentary spike, at the cost of one extra turn of detection latency for that
   rule. Note the global default is `1` deliberately — the sweep preferred a
   higher threshold judged once — so this is a local exception, not a correction.
3. **`on_trip: warn`, per rule.** The honest answer when you *know* a tool is a
   sweeper. The trip is still computed, still reported, still exported — you just
   do not halt on it. This is usually the right recipe for a paginating tool and
   it is the one people skip because it feels like giving up.
4. **`exact_repeat.count`, per rule.** Only for the exact-repeat rule, only when
   the call really is byte-identical. Raising it is the same lever `idempotent:
   true` pulls (which doubles it); use whichever reads more clearly.
5. **A narrower `window` than `min_calls`, per rule.** `window: 3` under
   `min_calls: 5` means the window can never hold enough calls for the semantic
   rule to score, so the tier is off for that rule as a side effect. It works, and
   it is the wrong way to write it: say `semantic: { enabled: false }` and the
   next reader will know what you meant.

**Which knobs do not help.**

- **Lowering `min_calls`.** It gates the semantic tier and only the semantic
  tier, and lowering it makes the tier score *sooner* — more trips, not fewer.
- **`annotations.trust_hints: true`.** It affects only the exact-repeat
  threshold, and only via `idempotentHint`. It does nothing for pagination. See
  the anti-recipes.
- **Raising the global `window`.** It makes the deterministic rules see *further
  back* and fire *more* often. At `window: 8` the deterministic tier alone
  false-positives on 9% of the corpus's honest sessions.

**What it costs.** Two real costs and one subtlety.

Every per-rule relaxation is a blind spot with a glob around it: a genuine loop
inside `search__search_*` now needs a score above 0.96 in two consecutive windows
to be caught, and `gh__update_issue` will not be halted at all.

A server that **truncates its result text** weakens the staleness axis, which is
the only axis holding the hardest pagination shape. If your search server returns
a one-line summary rather than the rows, expect that shape to score high on both
axes and plan on `on_trip: warn` for it.

The subtlety: the semantic window is **per session**, and each scored call
resizes it to whatever its own rule asked for, keeping the most recent vectors.
A session that alternates between a `window: 3` tool and a `window: 7` tool
therefore keeps resizing the window. It is correct and it is not free to reason
about — prefer a small number of distinct window sizes.

---

## 6. An agent whose tools are genuinely slow

**Problem.** One of your tools takes ten minutes, reports no progress, and used
to work. Now it fails, and AgentFuse looks like the thing that broke it.

This one is not a policy setting. It is a flag:

```sh
agentfuse wrap \
  --name reports \
  --request-timeout 600000 \
  -- node ./report-server.js
```

The MCP SDK's per-request default is 60 seconds. Every request AgentFuse forwards
is already sent with `resetTimeoutOnProgress`, so a tool that reports progress is
fine — but a tool that computes silently for ten minutes is killed by a timeout
the agent never asked for. `--request-timeout` raises it. The value is a positive
whole number of **milliseconds**.

In an MCP client's configuration:

```json
{
  "mcpServers": {
    "reports": {
      "command": "npx",
      "args": [
        "-y", "@tunedness/agentfuse", "wrap",
        "--name", "reports",
        "--request-timeout", "600000",
        "--", "node", "/absolute/path/to/server.js"
      ],
      "env": { "AGENTFUSE_POLICY": "/absolute/path/to/fusepolicy.yaml" }
    }
  }
}
```

While you are there: a slow-tool agent usually wants a longer `max_duration`
too, since that budget is wall clock and a tool that blocks for ten minutes
spends ten minutes of it.

```yaml
version: 1
mode: enforce
budgets:
  max_duration: 2h
  max_calls: 200
  on_exceeded: halt
```

**What it costs.** A raised request timeout means a genuinely hung tool hangs for
that long before anything notices, and the agent is blocked the whole time. Raise
it for the server that needs it, not globally across every entry in your client
configuration — the flag is per `wrap`, which is per server, which is exactly the
granularity you want.

---

## 7. Require a human for a narrow set of tools

**Problem.** Almost everything is fine unattended. Three tools are not.

```yaml
version: 1
mode: enforce

tools:
  - match: "prod__migrate_*"
    action: require_approval
    note: "a migration on prod needs a name against it"
  - match: "prod__delete_*"
    action: require_approval
    note: "a migration on prod needs a name against it"
  - match: "*"
    action: allow

approvals:
  timeout: 10m
  on_timeout: deny
  gateways: [cli, webhook]
  webhook:
    url: https://ops.example.internal/agentfuse/approvals
    secret_env: AGENTFUSE_WEBHOOK_SECRET
```

**Keep the set narrow.** Approval is expensive in the only currency that matters
here — somebody's attention — and an approval prompt that fires forty times a
session trains its reader to approve without looking, which is worse than no
approval at all.

**Write the `note` for the person who will be woken.** It is the policy's own
answer to "why is AgentFuse asking me about this?", and it appears in the prompt
and in the trip report. `"prod"` is not a reason; `"a migration on prod needs a
name against it"` is.

The prompt goes to **stderr**, with the tool, the note, the trimmed arguments,
the approval id and the exact command to answer it:

```sh
agentfuse approve <approval id> --reason "checked the migration by hand"
agentfuse deny    <approval id> --reason "not against prod during the freeze"
```

`--reason` is required on both. It reaches the wrap's log, the decision record,
the trip report and `agentfuse report` output — and **for denials only**, the
refusal text the agent reads, attributed: `A human denied this call. Reason
given: …`.

**Two gateways means redundancy, not consensus.** The first definite answer wins;
a channel timing out does not end the request, and a channel that throws denies.
Requiring both to agree would make a silent channel refuse everything.

`secret_env` names an **environment variable**, never the secret. This file is
meant to be committed and diffed. Export it where AgentFuse runs.
[`examples/approval-webhook.mjs`](https://github.com/Tunedness/AgentFuse/blob/main/examples/approval-webhook.mjs)
is a dependency-free receiver, and the three things a receiver must get right —
verify the raw body, compare in constant time, check the age of the *signed*
timestamp — are written at the top of it.

**What it costs.** Latency on every matching call, bounded by
`approvals.timeout`, and a denial at the end of it if nobody answers. Also
remember that in `mode: warn` none of this resolves: the channel is not even
opened, and every `require_approval` is forwarded. Approvals are an `enforce`
feature.

See [Approvals](Approvals) for the socket location, the `--reset` escape hatch,
and what happens when a channel cannot be opened.

---

## 8. Send everything to a collector

**Problem.** You want one place that shows what the breaker allowed and refused,
correlated with the rest of your agent's traces.

```yaml
version: 1
mode: warn

telemetry:
  enabled: true
  otlp_endpoint: http://localhost:4318
  service_name: agentfuse-filesystem
```

Three keys, and that is the entire surface. Spans go to `<endpoint>/v1/traces`,
events to `<endpoint>/v1/logs`, as OTLP/HTTP JSON. Four event types, all under
the `tunedness.*` attribute namespace: `tunedness.tool_call`,
`tunedness.policy_decision`, `tunedness.budget_event`,
`tunedness.loop_detection`. There is no fifth, and a test makes a fifth
impossible.

`service_name` is worth setting per wrapped server rather than leaving at
`agentfuse`: collectors route on `service.name`, and "which server was this" is
the first question you will ask of the data.

Pairing this with `mode: warn` is the point of recipe 1 done at scale: the
`tunedness.loop_detection` event carries warn-mode `wouldTrip` decisions with
`enforced: false`, so you can count on your own traffic what `enforce` would have
stopped — across every session, not just the ones you happened to read a report
for.

To see it work with no collector to install:

```sh
node examples/otlp-receiver.mjs            # prints what arrives
agentfuse wrap --name fs -- <server>       # with telemetry.enabled: true
```

**What it costs.** Measured: **+0.089 ms at p95** with the semantic tier also on.
Enabling it installs nothing — the OTLP JSON encoding is hand-written and the
transport is Node's global `fetch`, so no OpenTelemetry package is in the
dependency tree and the install size is identical either way.

A dead collector costs one diagnostic line per outage and one on recovery. Failed
batches are dropped and counted, never retried — retrying piles load onto a
collector that is already struggling, and the data is observational: the
decisions themselves are on stderr and in the trip reports. A typo in
`otlp_endpoint` warns and keeps running, because taking your MCP server down over
a telemetry misconfiguration would leave the agent with no fuse.

`--quiet` does **not** silence export. `--quiet` is about a terminal; it is not an
instruction to stop recording what the circuit breaker did.

See [Telemetry](Telemetry) for the attribute schema and how trace context is
joined.

---

## 9. Chain behind McpGuard

**Problem.** You run both platform tools and want them in one pipeline without
them fighting over ownership of the message.

The division is clean and deliberate:

| | AgentFuse | McpGuard |
| --- | --- | --- |
| Decides **whether a call happens** | loops, budgets, per-tool policy, human approval | — |
| **Rewrites** content in flight | never | PII masking, injection strip |
| **Egress** and content control | out of scope | injection scanning, manifest pinning, audit log |

That line is enforced in code, not by convention: AgentFuse's `onDecision` hook
can raise or lower an action and add a reason, and **cannot change the
arguments** — the engine reads only those two fields, so an `args` field on a
hook's result is ignored by construction. And AgentFuse never emits
`security_event`; that event type is McpGuard's, and a test keeps AgentFuse from
sending one.

**In `wrap` mode there is nothing to configure about session identity.** Each
stdio proxy is one child process and one downstream connection, so each resolves
its own session exactly, with no heuristics.

**Over HTTP the contract is one baggage entry**, `tunedness.session-id`: the
outermost proxy resolves the session and injects it, and inner proxies adopt it.
If you want to name that explicitly rather than rely on the `auto` ladder:

```yaml
version: 1
mode: enforce

session:
  key: baggage:tunedness.session-id
  idle_timeout: 15m
```

`baggage` sits *above* `Mcp-Session-Id` in the `auto` ladder for exactly this
reason: a baggage entry names one session for the whole chain, while
`Mcp-Session-Id` names only that transport hop, and an inner proxy should defer
to the outer one's answer rather than prefer its own transport's identity.

Both tools emit into the same `tunedness.*` OTLP namespace, so one collector sees
one story.

**What it costs.** Honesty about what is shipping: `session` is read only by
`agentfuse serve`, and **`serve` in v0.1.0 is not a guarded gateway** — it binds
an endpoint, resolves session identity, reports which rung answered, and answers
every MCP method with an error pointing at `agentfuse wrap`. So today this
recipe is how you verify the session key your chain resolves to *before* you
depend on it. The protection lives in `wrap`. See
[Design Decisions](Design-Decisions) and [Limitations](Limitations).

Each proxy in a chain is also a process and a pipe. Measured added latency for
AgentFuse alone is p95 **4.84 ms** in the worst configuration (stdio, semantic
tier on, telemetry on) against a 50 ms budget — but that budget is AgentFuse's,
not the chain's, and two proxies cost two hops.

---

## Anti-recipes

Configurations that look sensible and are not.

### `approvals.on_timeout: allow`

```yaml
# Don't.
version: 1
mode: enforce
approvals:
  on_timeout: allow
```

This validates. It also makes AgentFuse fail **open**: the one call your policy
singled out for a human is forwarded, unattended, which is the exact opposite of
what asking was for. AgentFuse prints a warning about it on every start.

The tempting reasoning is "I do not want the agent to stall if nobody is
watching". The honest configuration for that situation is not `allow` — it is
either `deny` (the agent is told a person could not be reached, and told not to
retry) or not using `require_approval` for that tool at all. `allow` buys you
throughput by silently removing the control you wrote down.

Worth knowing: a *broken* channel does not go through `on_timeout` at all — it
denies. So an attacker who can break your network cannot convert this setting
into blanket consent, and an aborted request resolves as `denied` rather than as
a timeout. The failure mode `allow` actually creates is the ordinary one: nobody
was at their desk.

### Enforcing with a semantic provider that is not installed

```yaml
# This exits 4 before the first call.
version: 1
mode: enforce
loop_detection:
  semantic:
    provider: local        # and @tunedness/agentfuse-embeddings-local is not installed
```

This is not a trap so much as a thing people discover at the worst moment: in an
MCP client, `wrap` exiting 4 looks like a server that will not start.

The decision table is deliberate. Under `mode: warn` a missing backend is a
warning on stderr and the run proceeds with the deterministic rules at full
strength. Under `mode: enforce` it is fatal, because you asked AgentFuse to break
the circuit using a detector that is not here, and starting anyway would be the
tool quietly deciding a subset of the requested protection was close enough.

The fix is one of two things, and "which" is a real decision:

```yaml
# Either: install it and keep the tier.
#   npm install @tunedness/agentfuse-embeddings-local
#   agentfuse models install
loop_detection:
  semantic:
    provider: local
```

```yaml
# Or: turn it off deliberately, and get no warnings about it.
loop_detection:
  semantic:
    provider: none
```

The same applies to `provider: openai`: it is in the schema because API embedding
is kept as a future option, but no backend for it ships in v0.1.0 — a warning in
`warn`, an error in `enforce`. Saying so is better than attaching nothing and
letting the report imply it scored.

### A threshold tuned finer than the embedder can resolve

```yaml
# 0.9032 is not a number this model can tell from 0.905.
version: 1
loop_detection:
  semantic:
    threshold: 0.9032
```

The int8 model is dynamically quantised, so the same text embedded alongside
different neighbours comes back slightly differently — worst measured, cosine
`0.9983` against itself. **Anything finer than ±0.002 is not measurement.** A
policy that distinguishes 0.9032 from 0.905 is describing your corpus, not the
product, and it will not reproduce.

There is a worked example of exactly this in the calibration record. Intermediate
operating points between the shipped 0.905 and the one that catches the missed
scenario do exist — 0.890 gives 88% detection at 1% false positives — and they
were **rejected** because their margin to the nearest honest session falls below
that floor. That made them properties of the corpus rather than of the product.
The shipped point has a margin of 0.0068, more than three times the floor.

The other half of the same mistake: **changing `semantic.model` and keeping
`threshold`.** `0.905` is a property of `Xenova/all-MiniLM-L6-v2`'s embedding
space, not of loop detection. Nothing stops you swapping the model; the threshold
does not survive it, and nothing will tell you it has stopped meaning anything.
Recalibrate or do not swap.

### Trusting server-supplied annotation hints

```yaml
# The server is the thing being metered.
version: 1
annotations:
  trust_hints: true
```

`trust_hints` defaults to `false` on purpose. Turning it on means believing the
upstream server's own `idempotentHint` about its own tools — and the server is
precisely the component AgentFuse exists to be sceptical of.

What it actually buys is narrow: the one thing the engine does with those hints
is **double the exact-repeat threshold** for a tool the server marks
`idempotentHint: true`. That is the same effect as `tools[].idempotent`, except
asserted by the server rather than by you. It does nothing for the semantic
tier, nothing for budgets, nothing for permissions.

So the trade is: a doubled repeat threshold on tools you did not choose, in
exchange for an unrequested `tools/list` against somebody's server on every
connection — which with `trust_hints: false` is never sent at all.

If you want a tool's repeats treated leniently, say so yourself:

```yaml
tools:
  - match: "fs__read_*"
    action: allow
    idempotent: true       # your assertion, in your file, in your diff
  - match: "*"
    action: allow
```

AgentFuse does at least validate rather than believe what arrives: a
`readOnlyHint: "yes"` is dropped rather than coerced, and a hint that has not
arrived yet means the *tighter* threshold, so the race between the first tool
call and the catalogue arriving cannot let through a call that should have been
blocked. Note also that in v0.1.0 only `idempotentHint` changes a decision —
`readOnlyHint`, `destructiveHint` and `openWorldHint` are parsed and recorded and
affect nothing. If you want read-only tools treated differently, write a `tools`
rule.

### Widening the window because trips are being missed

```yaml
# This makes false positives, not detection.
version: 1
loop_detection:
  window: 8
```

The intuition is that a wider window sees more and therefore catches more. What
it actually does is let the **deterministic** rules — which consult no threshold
and cannot be tuned away — see three runs of one unchanging build command across
two rounds of edits, and halt an agent that is fixing things. Measured on the
corpus: at `window: 8` the deterministic tier alone false-positives on 9% of
honest sessions, and no candidate with `window >= 6` could hold the ≤5%
false-positive line at any threshold.

`window: 5` is the calibrated value and it is the single most consequential
number in the file. If you are missing trips, the lever is the semantic tier's
threshold or a second look at which shape you are actually missing — see
[Loop Detection](Loop-Detection) and [Benchmarks](Benchmarks) — not this.

---

## See also

- [Configuration](Configuration) — every key, its type, its default, and why
- [CLI](CLI) — the flags these recipes reach for
- [Loop Detection](Loop-Detection) · [Budgets](Budgets) · [Approvals](Approvals) · [Telemetry](Telemetry)
- [Benchmarks](Benchmarks) — the measurements the numbers on this page come from
- [Limitations](Limitations) — the shapes none of these recipes will catch
- [Troubleshooting](Troubleshooting) — when a recipe does not do what it says
