# Configuration

The complete `fusepolicy.yaml` reference. This page is generated from the
schema, not from memory: the Zod source is
[`packages/core/src/policy/schema.ts`](https://github.com/Tunedness/AgentFuse/blob/main/packages/core/src/policy/schema.ts)
and the published artifact is
[`packages/core/schemas/fusepolicy.v1.schema.json`](https://github.com/Tunedness/AgentFuse/blob/main/packages/core/schemas/fusepolicy.v1.schema.json),
generated from it by `scripts/generate-schema.mts` with CI failing if the two
drift.

For the quickstart and the feature tour, read the
[README](https://github.com/Tunedness/AgentFuse/blob/main/README.md). For the
commands that consume this file, see [CLI](CLI). For policies written around a
specific problem, see [Recipes](Recipes). Note that v0.1.0 is not on npm yet —
see [Installation](Installation) for how to run the CLI today.

---

## The shortest valid policy

```yaml
version: 1
```

That is a complete, usable policy. Every other key has a default, and this page
is a list of what those defaults are and why. The most consequential one is
`mode: warn`.

`agentfuse init` writes a longer starter file that spells the defaults out in
comments; `agentfuse validate` prints what any file resolves to, including the
durations converted to milliseconds and the defaults filled in.

---

## Editor completion

`agentfuse init` puts this on the first line, and it is what makes an editor
validate the document as you type:

```yaml
# yaml-language-server: $schema=https://schemas.tunedness.com/agentfuse/fusepolicy.v1.schema.json
```

That URL is the schema's declared `$id`. The same document also ships inside the
`@tunedness/agentfuse-core` package as an export
(`@tunedness/agentfuse-core/schemas/fusepolicy.v1.schema.json`) and lives in the
repository at `packages/core/schemas/fusepolicy.v1.schema.json`. If your editor
cannot fetch the remote copy, point the `$schema=` at the local file instead —
it is byte-identical, because CI regenerates and compares it.

The schema is Draft 2020-12.

---

## `version`

| | |
| --- | --- |
| type | the literal number `1` |
| required | **yes** — the only required key in the document |

```yaml
version: 1
```

What `version: 1` promises: a document that validates against v1 keeps
validating, and the meaning of a key does not change under you. New optional
keys may appear within v1 — they arrive with defaults that preserve current
behaviour. A change that would reinterpret or remove an existing key is what a
`version: 2` would be for.

The number is also what lets the loader tell a FusePolicy from some other YAML
file it was pointed at by mistake.

---

## Strictness: a misspelled key is an error

Every object in the schema is `strict` (`additionalProperties: false` in the
JSON Schema). An unknown or misspelled key **fails at load time**. It is not
ignored, and it does not silently leave the setting you thought you had written
at its default.

```
$ agentfuse validate ./fusepolicy.yaml
agentfuse: /srv/app/fusepolicy.yaml is not a valid FusePolicy
  /srv/app/fusepolicy.yaml:5:3  budgets.max_duraton: unrecognized key — this setting does not exist
  The published JSON Schema is at https://schemas.tunedness.com/agentfuse/fusepolicy.v1.schema.json — adding the `# yaml-language-server: $schema=` line to the file makes an editor catch this before AgentFuse does.
```

`validate` exits `3` for an invalid policy. The line and column point at the
offending **key**, not at the object containing it. Value errors are reported
the same way:

```
  /srv/app/fusepolicy.yaml:3:17  budgets.max_duration: expected a duration like "500ms", "120s", "30m", "1h" or "7d", or a non-negative number of milliseconds
```

This is the same loader `wrap` and `serve` use, so a policy that `validate`
accepts is a policy they will start with.

---

## Durations

Wherever a key takes a duration, two forms are accepted:

- a string matching `^[0-9]+(ms|s|m|h|d)$` — `500ms`, `120s`, `30m`, `2h`, `7d`
- a non-negative integer, meaning **milliseconds**

There are no compound forms: `1h30m` does not parse, `90m` does. Internally
every duration is milliseconds, which is what `validate` prints back.

The duration keys are exactly four:

| Key | Default |
| --- | --- |
| `session.idle_timeout` | `10m` |
| `budgets.max_duration` | `30m` |
| `loop_detection.cooldown.duration` | `2m` |
| `approvals.timeout` | `120s` |

Plus `loop_detection.cooldown.duration` inside a per-rule
`tools[].loop_detection` override.

---

## `mode`

| | |
| --- | --- |
| type | `warn` \| `enforce` |
| default | **`warn`** |

```yaml
mode: warn
```

**`warn` is not a dry run.** It is a first-class code path: the breaker
machinery runs, every guard is evaluated, every decision is computed, every trip
report is written — and then the call is forwarded anyway. A decision that
*would* have broken the circuit is recorded with `wouldTrip: true` and emitted
on stderr as a `would_trip` line, and it reaches [Telemetry](Telemetry) as a
`tunedness.loop_detection` event with `enforced: false`.

The reason this is the default is the product's first-listed risk: a circuit
breaker that cuts in the wrong place gets removed, and then it catches nothing
at all. A loop it misses is only expensive. So the adoption path is: run in
`warn`, read what it would have stopped on your own traffic, then flip the line.

Two things do not happen in `warn` mode:

- **Approvals are never resolved.** The engine only asks a human under
  `enforce`. A `require_approval` rule in `warn` mode is computed, reported and
  forwarded; nobody is prompted. The approval channel is not even opened.
- **A missing semantic backend is a warning, not a failure.** See
  `loop_detection.semantic.provider` below.

`--mode warn|enforce` on `wrap`, `serve` and `validate` overrides this key
without editing the file.

---

## `session`

Session identity. **Only `agentfuse serve` reads this block.** In `wrap` mode
one child process is one downstream connection is one session, identified by a
ULID when the transport connects — there is nothing to configure and nothing
heuristic about it.

```yaml
session:
  key: auto
  idle_timeout: 10m
```

### `session.key`

| | |
| --- | --- |
| type | `auto` \| `connection` \| `traceparent` \| `baggage:<name>` |
| default | `auto` |

The `baggage:` form must match `^baggage:[A-Za-z0-9._-]+$`.

| Value | What resolves the session |
| --- | --- |
| `auto` | The ladder, in order: the `traceparent` trace id in the request's `_meta`, then the `tunedness.session-id` baggage member, then `Mcp-Session-Id` on a legacy-era request, then a hash of the caller's self-reported identity and remote address. |
| `traceparent` | The trace id out of `_meta`'s `traceparent`, and nothing else. An all-zero trace id is rejected. |
| `baggage:<name>` | That named baggage member in `_meta`. `baggage:tunedness.session-id` is the chaining contract with McpGuard. |
| `connection` | The transport's own connection id — `Mcp-Session-Id` on legacy HTTP. The current protocol revision has no such thing, which is why this cannot be the default. |

Only the bottom rung of `auto` is inferred rather than declared, and the tool
always says which rung answered. Two agents behind one NAT running the same
client build share that rung's key, and therefore share a budget — it is
documented as best effort, not as a guarantee.

If the configured key cannot be resolved, the request is refused rather than
given a fresh id. Metering a call against a session that exists only for that
call turns every budget into no budget.

HTTP `traceparent` and `baggage` **headers** are deliberately not read: the
ladder lives in `_meta`, and a second source would mean two answers to "which
session is this" with no rule for which wins.

### `session.idle_timeout`

| | |
| --- | --- |
| type | duration |
| default | `10m` |

How long a bottom-rung (client-plus-address) binding survives without traffic
before the same caller is treated as a new session. Bounds the memory a
long-running endpoint holds; expiry is lazy.

---

## `budgets`

Per-session limits. See [Budgets](Budgets) for what each one can and cannot see.

```yaml
budgets:
  max_duration: 30m
  max_calls: 200
  max_tokens_estimated: 400000
  max_usd_estimated: 5
  on_exceeded: require_approval
```

| Key | Type | Default | What it is |
| --- | --- | --- | --- |
| `max_duration` | duration | `30m` | **Exact.** Wall clock, `now - startedAt` — not summed tool time. |
| `max_calls` | positive integer | `200` | **Exact.** Forwarded `tools/call` count. |
| `max_tokens_estimated` | positive integer | `400000` | A **lower-bound estimate** of tool I/O only. |
| `max_usd_estimated` | number ≥ 0 | `5` | That estimate priced through the `pricing` table below. |
| `on_exceeded` | `halt` \| `require_approval` \| `warn` | **`require_approval`** | What happens when any of the four is reached. |

`max_duration` and `max_calls` are the **anchor limits**: reach for them first
and trust them. The two `_estimated` names are binding — AgentFuse stands on
`tools/call` and sees only the arguments going into a tool and the result coming
back. It does not see your model's prompt, its completion, its reasoning tokens
or any turn that called no tool. Every surface that prints one of those numbers
prints the floor caveat beside it.

The token figure is not a `bytes/4` guess: it comes from a real tokenizer
(`gpt-tokenizer`, `o200k_base`) over the serialised arguments and results.

A limit of `0` disables that gauge — the guard skips any gauge whose limit is
not greater than zero. (The schema forbids `0` for `max_calls` and
`max_tokens_estimated`, which are `exclusiveMinimum: 0`; `max_duration` and
`max_usd_estimated` accept it.)

Crossing **50%**, **80%** and **100%** of a limit announces itself exactly once
per dimension per session. Repeating the 80% warning on every subsequent call
would train you to ignore it.

### Why `on_exceeded` defaults to `require_approval`, and why `init` writes `halt`

The schema's default is `require_approval`. The starter file `agentfuse init`
writes sets `halt` instead, and says why in a comment: a blown budget is not a
transient fault. It never un-blows, so `require_approval` there means a prompt
for *every remaining call of the session* rather than one decision. Approval is
the right answer for a *tool*, not for an exhausted budget.

Either is defensible. Pick deliberately; do not inherit it.

---

## `loop_detection`

Two tiers. See [Loop Detection](Loop-Detection) for how each one works and what
it catches.

```yaml
loop_detection:
  window: 5
  min_calls: 5
  exact_repeat: { count: 3 }
  error_repeat: { count: 3 }
  cycle: { max_period: 4 }
  semantic:
    enabled: true
    provider: local
    model: Xenova/all-MiniLM-L6-v2
    threshold: 0.905
    consecutive_windows: 1
  on_trip: halt
  cooldown: { calls: 3, duration: 2m }
```

### `loop_detection.window`

| | |
| --- | --- |
| type | positive integer |
| default | `5` |

How many recent completed calls the rules look at. This is the single most
consequential number in the file, and it is calibrated rather than chosen.

At `8` — the original placeholder — **the deterministic tier alone**
false-positives on 9% of the benchmark corpus's honest sessions: a window that
wide sees three runs of one unchanging build command across two rounds of edits
and halts an agent that is fixing things. No semantic threshold can undo that,
because the deterministic rules do not consult one. On the measured corpus, no
candidate with `window >= 6` could hold the ≤5% false-positive line at any
threshold.

Raising it makes AgentFuse see further back and trip more often. Lower it if you
want the rules to look only at the immediate past.

### `loop_detection.min_calls`

| | |
| --- | --- |
| type | positive integer |
| default | `5` |

Minimum number of calls in the window before the **semantic** rule is allowed to
score.

**It gates the semantic tier and nothing else.** The three deterministic rules —
exact repeat, error repeat, short cycle — ignore it by design. Gating them behind
it would make "the same call three times, trip on the third" impossible under the
default `min_calls: 5`, and that is the single most common thing AgentFuse exists
to catch.

### `loop_detection.exact_repeat.count`

| | |
| --- | --- |
| type | integer ≥ 2 |
| default | `3` |

How many identical calls — same tool, byte-identical arguments — trip R1. The
count includes the call being decided.

It is not a bare repeat count. The rule also requires that the earlier identical
calls **agreed on their answer**; the count is over the largest group of previous
identical calls that returned the same thing. An agent hammering something broken
still trips on the third attempt; an agent whose repeats keep returning something
new does not, because it is being told something new. Without that condition the
rule halted every converging build-test session in the corpus — 31% false
positives from the deterministic tier alone at `window: 8`, the then-default, on
the single most common shape a *working* agent produces.

The threshold **doubles** for a rule the operator declared `idempotent` (see
`tools[].idempotent`).

### `loop_detection.error_repeat.count`

| | |
| --- | --- |
| type | integer ≥ 2 |
| default | `3` |

How many consecutive identical failures trip R2. Volatile parts of the error —
temp paths, hex ids, numbers — are masked so two instances of one failure land
together.

It counts the **trailing run**: the run only continues while the agent keeps
hammering the same tool with the same error signature. Switching tools after
three failures is a recovery attempt, and punishing it would punish exactly the
behaviour you want.

### `loop_detection.cycle.max_period`

| | |
| --- | --- |
| type | integer ≥ 2 |
| default | `4` |

The longest rotation R3 looks for. It scans periods `2..max_period` over the
last `2 × period` fingerprints, so `4` catches A→B→A→B up to
A→B→C→D→A→B→C→D. A "cycle" made of a single repeated fingerprint is ignored —
that is a plain repeat and belongs to `exact_repeat`.

### `loop_detection.semantic`

The tier that catches the loop which changes shape every turn and makes no
progress. It requires the optional
[`@tunedness/agentfuse-embeddings-local`](https://github.com/Tunedness/AgentFuse/tree/main/packages/embeddings-local)
package; the deterministic tier is fully functional without it.

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Whether the tier is attached at all. |
| `provider` | `local` \| `openai` \| `none` | `local` | Which backend. |
| `model` | non-empty string | `Xenova/all-MiniLM-L6-v2` | The embedding model. |
| `threshold` | number 0..1 | `0.905` | Window score above which the calls count as the same work. |
| `consecutive_windows` | positive integer | `1` | How many consecutive windows must score above the threshold to trip. |

**`provider`.** `local` loads the companion package. `none` is the documented off
switch — it turns the tier off deliberately and silences every warning about it.
`openai` is in the schema because API embedding is kept as a future option, but
**no backend for it ships in v0.1.0**: it warns in `warn` mode and is a hard
error in `enforce`.

What happens when `provider: local` is configured and the package is not
installed:

| mode | outcome |
| --- | --- |
| `warn` | a multi-line warning on stderr, **the run proceeds**, the deterministic rules keep working at full strength |
| `enforce` | a hard error before the first call, **exit 4** |

The `enforce` row is the only one with a judgement in it: you asked AgentFuse to
break the circuit using a detector that is not here, and starting anyway would
be the tool quietly deciding a subset of the requested protection was close
enough.

**`threshold` is calibrated, not chosen.** The window score is
`min(similarity, staleness)` — the mean pairwise cosine of the window's
embeddings, capped by how much of each answer was already present in one of the
others. A ROC sweep of 3198 candidates over a 200-session labelled corpus picked
`0.905`: the nearest negative session scores `0.8982`, the nearest positive
`0.9130`, a margin of `0.0068`.

**Changing `model` invalidates `threshold`.** `0.905` is a property of
`Xenova/all-MiniLM-L6-v2` (int8) and its embedding space, not of loop detection
in general. Nothing stops you changing the model; do not expect the number to
survive. Recalibrate.

**Do not tune `threshold` finer than ±0.002.** The int8 model is dynamically
quantised, so one text embedded alongside different neighbours comes back
slightly differently — worst measured, cosine `0.9983` against itself. A
difference below that floor is not measurement.

**`consecutive_windows: 1`** reverses an earlier guess of `2`. A similarity-only
score spikes, because a couple of similar calls in a row happen constantly in
honest work; the minimum of similarity and staleness moves smoothly as the window
slides. Given that, the sweep preferred a higher threshold judged once over a
lower one judged twice — 87% recall at 0% false positives against 86% at 1%. The
knob is still there for operators who want extra confirmation, at the cost of one
more turn of detection latency.

### `loop_detection.on_trip`

| | |
| --- | --- |
| type | `halt` \| `require_approval` \| `warn` |
| default | `halt` |

What a tripped loop rule does. `halt` opens the breaker and refuses the call.
`require_approval` asks a human (only in `enforce`; see [Approvals](Approvals)).
`warn` records the trip and forwards the call, which is different from
`mode: warn` — it is a per-policy decision to treat loop trips as advisory while
still enforcing everything else.

### `loop_detection.cooldown`

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `calls` | positive integer | `3` | How many consecutive calls must go through without re-tripping to close a half-open breaker. |
| `duration` | duration | `2m` | How long an **open** breaker waits before moving to half-open. |

The breaker has three phases. `closed` is healthy. `open` denies everything, and
tells the agent to stop and report. After `cooldown.duration` it becomes
`half_open`, where every call is raised to `require_approval` — the human is the
probe — until `cooldown.calls` consecutive calls have been approved without a
re-trip, at which point it closes.

`agentfuse approve --session <id> --reset` skips the probing entirely and goes
straight to `closed`; a denial in `half_open` re-opens it, and so does any
further trip while probing — a re-trip while probing is the strongest possible
signal that the agent has not recovered, so `half_open` falls back to `open`
whatever the policy would otherwise have done.

Closing the circuit **drops the loop window**: the history that tripped it is no
longer relevant, and keeping it would re-trip the breaker on the very next call.
Budget counters are deliberately **not** cleared — a budget is a cumulative fact
about the session, not a transient fault to recover from.

Note that `on_trip: warn` never opens the circuit at all. It annotates the
decision, writes the report, emits the event, and forwards the call — even under
`mode: enforce`.

---

## `tools`

Per-tool rules. **First match wins. An unmatched tool is allowed.**

| | |
| --- | --- |
| type | array of rule objects |
| default | `[{ match: "*", action: "allow" }]` |

```yaml
tools:
  - match: "fs__read_*"
    action: allow
    idempotent: true
    note: "repeated identical reads are wasteful, not dangerous"
  - match: "shell__*"
    action: deny
    note: "no shell access for this agent"
  - match: "*"
    action: allow
```

An unmatched tool being allowed is what makes AgentFuse a drop-in: put it in
front of an existing server and nothing changes until somebody writes rules. The
loop and budget guards still run regardless — those are about the agent's
behaviour, not about permission.

### What `match` matches against

The subject is the string **`"<server>__<tool>"`**. The server half is the alias
from `--name`, or a guess derived from the command line when `--name` is absent
(and the guess is printed in the startup diagnostic). So `read_file` on two
different servers can be governed separately, and a rule reads the same way as
the tool names an aggregating client already shows.

The glob grammar is deliberately tiny:

- `*` matches any run of characters, **including `_`**
- `?` matches exactly one character
- patterns are **anchored at both ends**

So `shell__*` matches `shell__exec` and does **not** match `my_shell__exec`.
`*__delete_*` matches `db__delete_row`. `*` matches everything. There is no
globstar, no character class, no negation — a policy rule is read under pressure
during an incident, and nobody should have to reason about globstar semantics to
know whether `shell__*` covers `shell__exec`.

Patterns are compiled once at load time. The hot path never builds a regex.

### `tools[].match`

| | |
| --- | --- |
| type | non-empty string |
| required | **yes** |

### `tools[].action`

| | |
| --- | --- |
| type | `allow` \| `warn` \| `deny` \| `require_approval` |
| required | **yes** |

`allow` forwards. `deny` refuses with a readable explanation. `require_approval`
asks a human — only under `mode: enforce`. `warn` records the decision and
forwards; it is how you watch a class of tools before you start refusing them.

### `tools[].note`

| | |
| --- | --- |
| type | string |
| default | none |

Free-text rationale. It is surfaced in trip reports and in approval prompts —
the operator's own answer to "why is AgentFuse asking me about this?". Write it
for the person who will be woken up.

### `tools[].idempotent`

| | |
| --- | --- |
| type | boolean |
| default | `false` |

Declares that repeating an identical call is harmless. The effect is precise and
singular: it **doubles the exact-repeat threshold** for calls matching this rule.
With the default `exact_repeat.count: 3`, an idempotent rule trips at 6.

This is **operator-asserted**. It is not something the upstream server gets to
claim about itself — see `annotations.trust_hints` below for that, which is a
different switch with a different default.

### `tools[].loop_detection` — the per-rule override

**This nesting is easy to miss from an example, and it is the most powerful knob
in the file.** Every entry of `tools` may carry a partial `loop_detection` block
that is merged over the global one for calls matching that rule.

```yaml
tools:
  # A paginating search sweep looks like a loop and is not. Widen its window and
  # raise its threshold without touching anything else.
  - match: "search__*"
    action: allow
    loop_detection:
      window: 7
      semantic:
        threshold: 0.94

  # A retry-heavy tool where three failures in a row is normal.
  - match: "flaky__*"
    action: allow
    loop_detection:
      error_repeat: { count: 6 }
      on_trip: warn

  - match: "*"
    action: allow
```

Every key of the global `loop_detection` block is overridable, at every depth —
`window`, `min_calls`, `exact_repeat.count`, `error_repeat.count`,
`cycle.max_period`, all five `semantic.*` keys, `on_trip`, and both
`cooldown.*` keys. The merge is per-leaf: what you do not name keeps the global
value.

Two properties worth knowing:

- **The settings belong to the call that matched.** They are snapshotted when a
  call is enqueued for semantic scoring, so a verdict is judged against the rules
  that were in force for the call that produced it, not against whatever the
  session is touching by the time the vector comes back.
- **A per-rule `semantic.enabled: true` under a global `false` still loads the
  backend.** The "is the semantic tier wanted?" question is answered by looking
  at every rule's merged settings, not only the top-level switch — otherwise the
  rule you wrote most deliberately would be silently dropped.

Inside an override, a named sub-object must carry its value: `exact_repeat: {}`
is invalid because `count` becomes required there. Name the key or omit the
object.

---

## `annotations`

```yaml
annotations:
  trust_hints: false
```

### `annotations.trust_hints`

| | |
| --- | --- |
| type | boolean |
| default | **`false`** |

Whether to believe a server's own `readOnlyHint` / `idempotentHint` tool
annotations. Off by default, because the server is the thing being metered.

What turning it on actually does, precisely:

- AgentFuse fetches the upstream's `tools/list` once per connection and caches
  the annotations. **With `trust_hints: false` that request is never sent at
  all** — an unrequested `tools/list` against somebody's server is not a free
  action.
- The one thing the engine does with those hints is **double the exact-repeat
  threshold** for a tool the server marks `idempotentHint: true` — the same
  effect as `tools[].idempotent`, but asserted by the server rather than by you.
- Hints are validated, not believed: a `readOnlyHint: "yes"` is dropped rather
  than coerced, and a tool entry with no usable name is ignored.
- An empty or late-arriving cache makes AgentFuse **stricter**, never looser. A
  hint that has not arrived yet means the tighter threshold, so the race between
  the first tool call and the catalogue arriving cannot let through a call that
  should have been blocked.
- A server that cannot answer `tools/list` still gets its calls guarded. The
  failure is reported as a diagnostic and the run continues.

`readOnlyHint`, `destructiveHint` and `openWorldHint` are parsed and recorded,
but in v0.1.0 **only `idempotentHint` changes a decision**. If you want
read-only tools treated differently, say so with a `tools` rule rather than
relying on the hint.

---

## `approvals`

The human-in-the-loop channel, for rules whose `action` is `require_approval`
and for `on_trip`/`on_exceeded: require_approval`. See [Approvals](Approvals).

Only read under `mode: enforce`. Warn mode never asks anybody, and does not even
open the channel.

```yaml
approvals:
  timeout: 120s
  on_timeout: deny
  gateways: [cli]
  webhook:
    url: https://ops.example.internal/agentfuse/approvals
    secret_env: AGENTFUSE_WEBHOOK_SECRET
```

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `timeout` | duration | `120s` | How long a call waits for a person before `on_timeout` applies. |
| `on_timeout` | `deny` \| `allow` | `deny` | What an unanswered approval means. |
| `gateways` | array of `cli` \| `webhook` | `[cli]` | Where the question goes. |
| `webhook` | object | none | Required when `gateways` includes `webhook`. |

### `approvals.on_timeout: allow` fails OPEN

Keep `deny`. `allow` forwards the one call your policy singled out for a human,
unattended — the opposite of what asking was for. AgentFuse prints a warning
about it on every start, wherever a gateway is opened.

A **broken** channel does not go through `on_timeout` at all: it denies. So an
attacker who can break your network cannot convert the setting into blanket
consent. Likewise a gateway that throws denies, and an aborted request resolves
as `denied` rather than as a timeout — a dead session must not be able to reach
an `allow`.

### `approvals.gateways`

An empty list is valid and means "no channel": under `enforce` that warns, and
every `require_approval` then resolves to a denial, which is stricter than what
you asked for and never looser.

Listing **both** means "either of these reaches somebody who can answer for me".
The first definite answer wins. A channel timing out does not end the request; a
channel that throws denies. Requiring both to agree would make a silent channel
refuse everything, which is the opposite of redundancy.

A channel that cannot be opened **warns loudly and keeps running**. Refusing to
start would take your MCP server down with it and leave the agent with no fuse at
all.

### `approvals.webhook`

| Key | Type | Required | What it is |
| --- | --- | --- | --- |
| `url` | URI string | **yes** | Where the signed POST goes. |
| `secret_env` | non-empty string | **yes** | The **name of an environment variable** holding the shared secret. |

**`secret_env` names a variable, never the secret itself.** This file is meant to
be committed and diffed. If the named variable is unset or empty, the channel
warns with a message that names the variable and how to export it, and the run
continues with that channel off.

A non-`https` `url` that is not loopback earns its own warning: the secret never
leaves the machine — only the HMAC does — but the verdict comes back
unauthenticated, so anybody on the path can approve a call.

The request is signed `HMAC-SHA256` over the exact bytes of the body, with the
timestamp *inside* the signed body.
[`examples/approval-webhook.mjs`](https://github.com/Tunedness/AgentFuse/blob/main/examples/approval-webhook.mjs)
is a dependency-free receiver, and the three things a receiver must get right —
verify the raw body, compare in constant time, check the age of the *signed*
timestamp — are written at the top of it.

Note that `webhook` without `gateways: [webhook]` is inert, and
`gateways: [webhook]` without a `webhook` block is a warning with the block it
wants printed in the hint.

---

## `pricing`

USD per **million** tokens, used only for the `max_usd_estimated` arithmetic.

```yaml
pricing:
  input_per_mtok_usd: 3
  output_per_mtok_usd: 15
```

| Key | Type | Default |
| --- | --- | --- |
| `input_per_mtok_usd` | number ≥ 0 | `3` |
| `output_per_mtok_usd` | number ≥ 0 | `15` |

These are your numbers. A `tools/call` proxy cannot know which model is running,
so it cannot know what a token costs. The defaults are a placeholder, not a
recommendation — and the figure they produce is a floor over tool I/O, not an
invoice. See [Budgets](Budgets).

---

## `report`

Where trip reports go and what is in them. See [Trip Reports](Trip-Reports).

```yaml
report:
  dir: .agentfuse/reports
  recent_calls: 20
  redact_args: false
```

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `dir` | non-empty string | `.agentfuse/reports` | Directory reports are written to. |
| `recent_calls` | positive integer | `20` | How many recent calls a report's table carries. |
| `redact_args` | boolean | `false` | Replaces argument previews with fingerprints in written reports. |

**A relative `dir` resolves against the policy file, not against the process
working directory.** An MCP client launches `agentfuse wrap` in a directory you
did not choose — often `/` — so `.agentfuse/reports` has to mean "next to the
policy that asked for it" or the reports land somewhere nobody looks. An absolute
path is taken as written. `agentfuse validate` prints the resolved absolute
directory.

`redact_args: true` is what to turn on when tool arguments in your setup carry
anything you would not paste into a ticket. Repeats stay visible — the
fingerprints still match — but the values do not.

The substitution happens **in the engine**, which is the only component that ever
sees raw arguments, so it covers everything downstream in one move: the written
report's `recentCalls` table and the `argsPreview` that reaches an approval
channel — the CLI prompt and the webhook body alike. There is nowhere further
out that could redact, which is why this is one switch and not three.

`recent_calls` also raises the floor on how much per-session history is retained,
alongside the widest `window` any rule asks for.

---

## `telemetry`

OTLP/HTTP export. Three keys, and that is the whole surface. See
[Telemetry](Telemetry).

```yaml
telemetry:
  enabled: false
  otlp_endpoint: http://localhost:4318
  service_name: agentfuse
```

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `enabled` | boolean | **`false`** | Off unless you opt in. |
| `otlp_endpoint` | non-empty string | `http://localhost:4318` | Base endpoint. Spans go to `<endpoint>/v1/traces`, events to `<endpoint>/v1/logs`. |
| `service_name` | non-empty string | `agentfuse` | The `service.name` resource attribute. |

Off means nothing is constructed: no queue, no timer, no socket, not a line on
stderr. Turning it on installs nothing — the OTLP JSON encoding is hand-written
and the transport is Node's global `fetch`, with no OpenTelemetry package
anywhere in the dependency tree. Install size is identical either way.

A typo in `otlp_endpoint` warns and keeps running. A dead collector costs one
diagnostic line per outage and one on recovery; failed batches are dropped and
counted, never retried.

---

## A worked example

A policy for an agent that reads a repository, searches an issue tracker,
occasionally writes to a database, and must never reach a shell. It enforces, it
asks a human about deletes, it reports to a local collector, and it redacts
arguments. **This file validates** — it was checked with the built CLI.

```yaml
# yaml-language-server: $schema=https://schemas.tunedness.com/agentfuse/fusepolicy.v1.schema.json

version: 1
mode: enforce

session:
  key: auto
  idle_timeout: 10m

budgets:
  # The two anchors. Exact, and the ones to trust.
  max_duration: 45m
  max_calls: 300
  # Floor estimates of tool I/O only. Tripwires, not invoices.
  max_tokens_estimated: 600000
  max_usd_estimated: 8
  # A blown budget never un-blows, so asking a human would ask once per
  # remaining call. Halt and let somebody look.
  on_exceeded: halt

loop_detection:
  window: 5
  min_calls: 5
  exact_repeat:
    count: 3
  error_repeat:
    count: 3
  cycle:
    max_period: 4
  semantic:
    enabled: true
    provider: local
    model: Xenova/all-MiniLM-L6-v2
    # Calibrated for the model above. Changing the model invalidates this.
    threshold: 0.905
    consecutive_windows: 1
  on_trip: halt
  cooldown:
    calls: 3
    duration: 2m

# First match wins. An unmatched tool is allowed, so the catch-all at the
# bottom is what decides the default for this server.
tools:
  - match: "fs__read_*"
    action: allow
    # Repeated identical reads are wasteful, not dangerous: exact-repeat
    # threshold doubles to 6 for these.
    idempotent: true
    note: "repeated identical reads are wasteful, not dangerous"

  # A paginating sweep is honest work that looks like a loop. Widen the window
  # and raise the threshold here and nowhere else.
  - match: "search__*"
    action: allow
    loop_detection:
      window: 7
      semantic:
        threshold: 0.94

  - match: "db__delete_*"
    action: require_approval
    note: "a person signs off on every delete"

  - match: "shell__*"
    action: deny
    note: "this agent has no shell"

  # Watch everything else before refusing it.
  - match: "*"
    action: warn

annotations:
  # The server is the thing being metered. Do not believe its own hints.
  trust_hints: false

approvals:
  timeout: 120s
  # `allow` would fail OPEN. Keep deny.
  on_timeout: deny
  # Either channel reaching somebody is enough; the first definite answer wins.
  gateways: [cli, webhook]
  webhook:
    url: https://ops.example.internal/agentfuse/approvals
    # The NAME of the variable. Never the secret: this file is committed.
    secret_env: AGENTFUSE_WEBHOOK_SECRET

pricing:
  input_per_mtok_usd: 3
  output_per_mtok_usd: 15

report:
  # Relative to THIS FILE, not to the working directory.
  dir: .agentfuse/reports
  recent_calls: 30
  redact_args: true

telemetry:
  enabled: true
  otlp_endpoint: http://localhost:4318
  service_name: agentfuse
```

Check any policy the same way:

```sh
node packages/cli/dist/main.js validate ./fusepolicy.yaml
```

which prints the resolved settings, the policy `sha256` that every trip report
carries, the absolute report directory, and the rule list in match order:

```
/srv/app/fusepolicy.yaml is a valid FusePolicy.

  mode             enforce
  policy sha256    c039a29775bbeceb91cd349cfa57e688c936a1472e69819c3a3841f7101fe3ef
  found via        the --policy flag

  budgets (per session)
    max_duration            45m   exact
    max_calls               300   exact
    max_tokens_estimated    600000   floor estimate of tool I/O only
    max_usd_estimated       $8.00   floor estimate, at $3/$15 per Mtok
    on_exceeded             halt

  loop detection
    window                  5 calls, min_calls 5
    exact_repeat            3
    error_repeat            3
    cycle.max_period        4
    semantic                local, threshold 0.905, one window
    on_trip                 halt
    cooldown                3 approvals or 2m

  tool rules       5 (first match wins)
    tools[0]   fs__read_*               allow  idempotent
    tools[1]   search__*                allow
    tools[2]   db__delete_*             require_approval
    tools[3]   shell__*                 deny
    tools[4]   *                        warn

  reports          /srv/app/.agentfuse/reports  (arguments redacted)
```

`--json` gives the same thing as a machine-readable document, including the fully
defaulted policy with every duration in milliseconds.

---

## See also

- [CLI](CLI) — the commands, their flags, and the policy-file search order
- [Recipes](Recipes) — policies written for specific situations
- [Loop Detection](Loop-Detection) · [Budgets](Budgets) · [Approvals](Approvals) · [Telemetry](Telemetry)
- [Design Decisions](Design-Decisions) — why the defaults are what they are
- [Limitations](Limitations) — what this release does not do
