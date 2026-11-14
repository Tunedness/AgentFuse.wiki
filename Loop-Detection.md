# Loop Detection

This page is the full mechanism: what AgentFuse looks at, in what order, how a
verdict reaches the breaker, and which knob to move when it gets something
wrong. The [README's detection
section](https://github.com/Tunedness/AgentFuse/blob/main/README.md) is the
compressed version — three bullet points and a results table. This is the
version you need to trust it, tune it, or argue with it.

Every number here is measured and comes from `bench/detection/results.md` or
`bench/latency/results.md` in the repository. [Benchmarks](Benchmarks) is the
method; [Limitations](Limitations) is what it does not catch.

---

## Two tiers, and why the split exists

ADR-002 is the decision. A counter like `max_iterations` cannot see a semantic
loop — an agent that is superficially different every turn and substantively
stuck. An LLM judge can see it, but it is slow, costs money, and puts a network
call on the path of every tool call, which is the opposite of what a cost
control tool should do.

So detection is split by **what it needs** rather than by what it catches:

| | Deterministic tier (R1/R2/R3) | Semantic tier (R4) |
| --- | --- | --- |
| Needs a model | no | yes — `@tunedness/agentfuse-embeddings-local` |
| Needs the network | no | only once, to fetch the ~23 MB model |
| Where it runs | **on the hot path**, inside `beforeCall` | **off the hot path**, on an async queue |
| When the verdict lands | on the call being decided | on the **next** call of that session |
| Measured added latency p95, real stdio pipe | 0.134 ms | 4.737 ms (4.835 ms with telemetry also on — the worst configuration measured) |
| Catches, on the benchmark corpus | 60 of the 87 detected loops | 27 of the 87 |

The deterministic tier is fully functional alone (ADR-003) — that is the
platform's "no crippleware" rule cashed out as a measurement: 60 of 87 without
the second install step. The semantic tier is what finds the two corpus
scenarios that repeat *nothing* (`reworded-retry`, `drifting-loop`), and it is
the only tier that can.

### The hot path never waits for a model

The rule that makes the whole design safe: **the embedding computation cannot
delay, block or fail a `tools/call`.** Nothing in `guards/semantic-loop.ts` or
`loop/queue.ts` is awaited by the proxy. A completed call's text is dropped into
a bounded queue and the response is returned; when the vector eventually comes
back, the window is scored on a worker, and if it has converged the detector
leaves a note on the session — `pendingTrip` — that `breakerGuard` consumes the
**next** time that session calls a tool.

```mermaid
flowchart TD
    A["tools/call arrives"] --> B["beforeCall: guard chain"]
    B --> C{"breakerGuard: pendingTrip<br/>left by an earlier call?"}
    C -->|yes| D["applyTrip: breaker moves,<br/>call is denied or sent for approval"]
    C -->|no| E["budgets, policy rules,<br/>R1 / R2 / R3"]
    E -->|rule fires| D
    E -->|clean| F["forward to the wrapped server"]
    F --> G["afterCall: record the outcome"]
    G --> H["detector.observe: build the text,<br/>enqueue, return immediately"]
    H --> I["response returned to the agent"]
    H -.->|off the hot path| J["queue worker: provider.embed"]
    J --> K["push into the session's two windows"]
    K --> L["score = min(similarity, staleness)"]
    L -->|above threshold| M["markPendingTrip"]
    M -.->|consumed by the next call| C
```

**The one-turn cost, and why it was accepted.** A window that converges after
call `i` stops call `i + 1`, never call `i`. ADR-002 accepts this explicitly:
one extra turn of a loop is far cheaper than never detecting the loop. The
measured price is visible in the corpus — detection latency is mean 3.53 turns,
p50 3, **p95 5**, max 5 — and the floor is set by the deterministic tier anyway,
because R1 fires on the third identical call, so two wasted turns is the best
any tier can do for the simplest loop shape.

One consequence worth knowing: a window that converges on the **last** call of a
session stops nothing, because there is no next call to stop. That is correct —
the agent stopped on its own — and the benchmark's scoring model treats it that
way on purpose.

---

## Step 1 — argument normalization

`packages/core/src/loop/normalize.ts`. Before anything can ask "is this the same
call again?", "the same call" has to become "the same string".

`normalizeArgs(args, now)` produces canonical, key-ordered JSON with volatile
values masked. It is deterministic in `(args, now)` alone, and `now` only ever
affects whether a 10- or 13-digit integer reads as a clock — which is what makes
the whole pipeline reproducible under a fake clock in tests and in the
benchmark.

**Value-based masks**, applied in this order because an earlier mask would eat a
later one's input:

| Mask | Placeholder | Matches |
| --- | --- | --- |
| JWT | `«jwt»` | three dot-separated base64url segments (runs first, or the hex mask would eat its parts) |
| UUID | `«uuid»` | RFC-shaped UUIDs, versions 1–8 (before hex, same reason) |
| ISO-8601 | `«ts»` | `2026-09-16T10:30:00.123Z` and its variants |
| epoch | `«epoch»` | a 10- or 13-digit integer **within ±2 years of `now`** — a bare `1234567890` that is not plausibly a clock is left alone |
| long hex | `«hex»` | unbroken hex runs of 16 characters or more |

**Key-based masks** replace the whole value, matched case-insensitively after
stripping `_`, `-` and spaces — so `Idempotency-Key` and `idempotency_key` are
one key: `request_id`, `trace_id`, `span_id`, `nonce`, `idempotency_key`,
`csrf`, `etag`. These are protocol plumbing: they change on every call by design
and never distinguish one piece of work from another.

**Long strings collapse in the middle.** Over 256 characters, a value becomes
`<first 128>…«len=N»…<last 64>`. The length marker is load-bearing: a body that
*grew* is a different request, but a body that differs somewhere in the middle
of a megabyte is almost always the same request retried.

### The deliberate asymmetry: `cursor` is never masked

`NEVER_MASKED_KEYS` contains exactly one key, and the file says it exists for
that key alone.

A pagination cursor is frequently an opaque hex or base64 blob. The hex mask
would flatten it to a constant, and then `list(cursor: "a")`,
`list(cursor: "b")`, `list(cursor: "c")` would share one fingerprint and R1
would halt an agent that is paging through results correctly. **A changing
cursor is evidence of progress**, so it has to survive normalization intact. The
exemption follows the key down into arrays, so `cursor: [...]` stays exempt
while `trace_id: [...]` stays masked.

The claim is testable, so the benchmark tests it rather than asserting it
(`bench/src/detection/run.ts`, function `cursorExemptionWeight`). The
counterfactual: flatten `cursor` to `«hex»` and re-fingerprint the corpus's 20
`pagination-sweep` sessions.

| | Measured |
| --- | --- |
| Pagination sweeps using a `cursor` argument | 15 of 20 |
| Would lose fingerprint variation entirely if masked | **15** |
| Would be halted by R1 at the third page | **12** |
| Effect of a changed cursor on the embedding | **~0.003 cosine** |

So the exemption carries real weight in the deterministic tier — twelve halted
honest sessions is a product-ending false-positive rate on its own — and **none
at all** in the semantic tier. What separates pagination from a loop
semantically is not the cursor; it is that the pages come back with *different
answers*. That distinction is why the score has two axes (below), and it is the
correction ADR-002 records for itself: it was not enough for the result text to
be *present* in the embedded string, it had to be measured on its own axis.

---

## Step 2 — the fingerprint

`packages/core/src/loop/fingerprint.ts`:

```
fingerprint = sha256(serverName + "\0" + toolName + "\0" + argsNormalized)
```

**The separator is NUL, not a space**, because a server alias or a tool name may
legitimately contain spaces and `("a b", "c")` must not collide with
`("a", "b c")`. NUL cannot appear in either. The same three-part identity is the
reason the semantic tier embeds `<server>__<tool>` rather than a bare tool name:
`read_file` on two different servers is not the same piece of work.

Reports show `shortFingerprint` — the first 12 hex characters — which is enough
to identify a fingerprint in a trip report without filling a line.

### The error signature

R2 and the semantic tier both need "two instances of one failure" to land
together, so failures get their own identity, `errorSignature`:

1. A structured error code wins outright when the upstream supplied one:
   `code:42P01`.
2. Otherwise, **only the first line** of the message is used — stack traces
   differ between attempts and would defeat the exercise entirely.
3. That line is masked hard, in this order: absolute paths → `«path»`, hex runs
   of 8+ → `«hex»`, then every remaining digit run → `«n»`. Truncated at 200
   characters.

Paths are masked before numbers because paths contain digits, and masking digits
first would destroy the path shape the path mask is looking for. The point:
`file not found: /tmp/a1b2` and `file not found: /tmp/c3d4` have to produce one
signature, or R2 never sees an agent retrying the same broken thing with a
slightly different temp path.

---

## Step 3 — the three deterministic rules

`packages/core/src/guards/rule-loop.ts`. They run in order on the hot path, over
the last `loop_detection.window` records of the session, and **the first hit
trips**: two reasons for one halt is noise, and the first rule to fire is the
most specific description of what went wrong.

`min_calls` deliberately does **not** gate these. It is the semantic rule's
"enough signal to compare" threshold. Gating R1 behind the default `min_calls: 5`
would make "the same call three times, stopped on the third" impossible — which
is the single most common thing AgentFuse exists to catch.

### R1 — exact repeat (`LOOP_EXACT_REPEAT`)

The same fingerprint, `exact_repeat.count` times (default 3) **and the answers
have stopped moving too.**

That second condition is the thing that makes the rule correct, and it was added
under measurement. The rule's message always said "the result will not change" —
and nothing checked it. Phase 9 measured what that costs. A converging
build-test loop (`npm test`, read, fix, `npm test` again) repeats one command
verbatim while the answer moves from seven failures to four to none. With the
window at its then-default 8:

| | Deterministic tier alone, false positives |
| --- | --- |
| Before the answer check | **31%** — every `converging-build-test` session in the corpus and half the `try-then-fix` sessions |
| After the answer check | **9%** |

Both figures are measured at `window: 8`, the pre-calibration default. At the
shipped `window: 5` the deterministic tier produces **no** false positives on
this corpus at all — so read 9% as what the fix was worth on the old window,
not as the rate you are running today.

31% on the single most common shape an agent that is *working* produces. An
agent whose repeats keep returning something new is being told something new,
and halting it is the most expensive mistake this product can make.

So the count is not over "previous calls with the same fingerprint". It is over
the **largest group of those that also agreed on their answer**. Answer identity
is `errorSignature` for failures, and for successes it is the result summary put
through the same `maskString` the argument normalizer uses — so a tool that
stamps a timestamp or a request id into its own output does not blind R1.

The call being decided has no outcome yet, so it joins whichever group is
already the strongest evidence, and the count is `matches + 1`.

**The threshold doubles** when the operator declared the matched rule
`idempotent: true`, or when the server claims `idempotentHint` *and* the policy
opted into `annotations.trust_hints`. Repeating a genuinely idempotent read is
wasteful, not dangerous, so it earns more rope.

### R2 — repeated error signature (`LOOP_ERROR_REPEAT`)

The **trailing run** of identical `(toolName, errorSignature)` pairs, at
`error_repeat.count` or more (default 3).

Trailing, and tool-scoped, on purpose: the run only counts while the agent keeps
hammering the same tool. Switching tools after three failures is a recovery
attempt, and denying it would punish exactly the behaviour we want. A different
signature or a different tool breaks the run immediately.

### R3 — short cycle (`LOOP_CYCLE`)

A repeating period of 2 to `cycle.max_period` (default 4) over the last `2p`
fingerprints — A→B→A→B, and longer rotations.

R3 exists for the gap R1 cannot reach: in an A-B-A-B oscillation neither tool
individually reaches three identical calls inside the window, so R1 stays
silent while the agent burns turns. R3 fires after two full cycles, which is
earlier than R1 would ever have fired.

A period made of a single fingerprint is ignored: that is a plain repeat, it
belongs to R1, and reporting it as a cycle would be a worse explanation of the
same fact.

---

## Step 4 — the semantic tier

`packages/core/src/guards/semantic-loop.ts`, plus `loop/embed-text.ts`,
`loop/window.ts` and `loop/novelty.ts`. This is the tier for the loop that
changes shape every turn and makes no progress.

### What gets embedded is a contract

`loop/embed-text.ts` is the only place this text is spelled, because changing it
invalidates every calibrated threshold and would make two AgentFuse versions
disagree about the same session:

```
<server>__<tool>
<argsNormalized, at most 800 chars>
result: <summary, at most 256 chars>
```

Three decisions in there:

- **The arguments come from `record.argsNormalized`** — the string the hot path
  already built for the fingerprint. Masking is not repeated, and must not be:
  R1 and R4 have to agree on what "the same call" looks like, and two
  normalizers would drift apart.
- **The result is included.** `list_files` walking a tree produces near-identical
  requests and completely different results; an agent retrying a failing write
  produces near-identical both. Without the result the first looks exactly like
  the second, and pagination is the false positive this product cannot afford.
- **An error puts its signature first**: `ERROR(<signature>): ` in front of the
  summary, so two failures of the same kind sit close together in embedding
  space even when the prose around them differs. That is the semantic
  counterpart of what R2 does exactly.

Arguments get the larger budget because that is where intent lives; the result
only has to say what kind of answer came back. The 800-character cap only bites
on a *wide* payload — `normalizeArgs` has already collapsed any single string
past 256 characters, so it takes dozens of fields to reach 800.

### The score is the minimum of two axes

```
score = min( mean pairwise cosine similarity , answer staleness )
```

**Axis 1 — similarity** (`EmbeddingWindow`). The mean pairwise cosine of the
window's embeddings. *The agent keeps asking the same kind of thing.*

**Axis 2 — staleness** (`ResultNoveltyWindow`). For each call in the window, the
fraction of its answer's distinct tokens that also appear in **some other
answer in the same window**; the window's staleness is the mean of those
fractions. *The agent keeps being told the same thing.*

Staleness is deliberately **not** a second embedding. It is a token-overlap
statistic: no model call, exactly reproducible, and legible in a trip report —
"the last six answers contained nothing you had not already been shown" is a
sentence a human can check against their own scrollback. Tokenization is
lowercased alphanumeric runs, deduplicated, capped at 256 distinct tokens per
answer. Crude on purpose: it is not trying to understand the answer, only to
tell "made of the same material" from "made of different material", and anything
cleverer would need a language that tool output is not reliably in.

The statistic is symmetric — "shared with any other call in the window" rather
than "seen before" — because a window is a set of calls, not an ordering, and
because document frequency can then be maintained incrementally as slots are
evicted.

**An empty answer counts as fully stale.** A tool that returns nothing, over and
over, is telling the agent nothing over and over; scoring the empty string as
novel would make the silent-tool loop the one case the tier could not see.

### Why one axis was not enough

This is not a design preference. The measurement refused the single-axis design
outright.

With one vector per call over the combined text and a mean-pairwise-cosine
threshold — which is what ADR-002 originally described — **0 of 2337 candidate
operating points met both PRD §6 targets.** Not because the threshold was
badly placed, but because no threshold exists: the positives sat *below* the
negatives on that axis. Phase 4's own fixture table had already said so and
nobody had read it as a refutation:

| Pair | Cosine |
| --- | --- |
| `search_issues` page 1 ↔ page 2 (honest pagination) | **0.9971** |
| `search_issues` "login bug" ↔ "login error" (a real loop) | **0.9791** |

The pair that should have been furthest apart was the closer one. The reason is
structural: in a concatenated text the tool name and the arguments dominate — a
sentence transformer is mostly reading those — and the part that actually
distinguishes the two cases, the answer, is one short line at the end of a
~1000-character string. Being *present* in the text is not the same as being
measured.

`bench/src/detection/ablation.ts` measured the alternatives on the same corpus.
[Benchmarks](Benchmarks) has the whole table; the short version is that taking
the minimum of an embedding axis and a token-overlap axis is the option that
kept the model in the loop (ADR-002's actual decision) while separating
pagination from retries. And taking a **minimum** can only ever *narrow* what
trips — it never fires where the old rule would not have — which is the one
direction a circuit breaker is allowed to be wrong in.

### The closed form, and why it is O(d) per call

Computed naively, the mean pairwise cosine of the last `W` calls is `W(W−1)/2`
dot products of width `d` on every single call — `O(W²·d)`. For **L2-normalised**
vectors it collapses to one running sum. With `S = Σᵢ eᵢ`:

```
‖S‖² = Σᵢ Σⱼ eᵢ·eⱼ = Σᵢ ‖eᵢ‖² + 2 Σᵢ<ⱼ eᵢ·eⱼ = W + 2 Σᵢ<ⱼ eᵢ·eⱼ
```

so the sum of pairwise dot products is `(‖S‖² − W) / 2`, and the mean over the
`W(W−1)/2` distinct pairs is

```
score = (‖S‖² − W) / (W · (W − 1))
```

`S` is maintained incrementally on a ring buffer — added on push, subtracted on
evict — which makes scoring **O(d) per call**. That is what lets one worker keep
up with a busy agent, and it is why the window stores the vectors at all rather
than only their sum: an eviction needs the vector that is leaving. Storage is
one flat `Float32Array` of `capacity × dims`, allocated once per session, so
scoring produces no garbage per call.

Two guards around the arithmetic:

- **The vectors must be L2-normalised.** `EmbeddingProvider` says so in its
  contract. Feed it anything else and the identity above stops holding: the
  score becomes meaningless rather than merely inaccurate.
- **Incremental subtraction drifts**, so `S` is periodically recomputed from the
  stored vectors — every 1024 evictions by default. The accumulator is
  `Float64Array` fed with `Float32` addends, so drift could not realistically
  move a score by anything near a configurable threshold; 1024 is chosen for
  cheapness (a rebuild is `O(W·d)`, amortised to under one extra addition per
  push at `W ≤ 64`) and because it bounds the damage if a provider ever hands
  over a denormal or a not-quite-unit vector. Two tests pin this: one compares
  the incremental `S` against a fresh sum after 20,000 push/evict cycles,
  another pins the same property with recomputation **disabled** over 50,000
  cycles, so the interval cannot silently become load-bearing.

A window holding fewer than 2 vectors, or fewer than `min_calls`, returns `null`
from both axes rather than a number: one vector has no pair to be similar to and
one answer has nothing to be stale against. The closed form would divide by zero
for `W = 1`.

### Tripping

A trip needs `score > semantic.threshold` (strictly greater) in
`semantic.consecutive_windows` **consecutive** windows. Any window at or below
the threshold resets the streak to zero.

The calibrated default is `consecutive_windows: 1`, and that **reverses** the
original guess of 2. The guess was reasonable for a similarity-only score, which
spikes — two similar calls in a row happen constantly in honest work. With the
staleness term in the score, both halves move smoothly as the window slides and
the spikes are gone, so the sweep preferred a higher threshold judged once over
a lower one judged twice: 87% recall at 0% false positives against 86% at 1%.
Operators who want the extra confirmation still have the knob.

On trip, the detector calls `markPendingTrip(sessionId, reason)` — the only way
an out-of-band detector is allowed to touch the breaker — and then **clears both
windows**. Without that, the history that tripped it would trip it again on the
very next call, which is the same reason `resetBreaker` drops the session's
call window.

The trip reason carries, as machine-readable evidence: `score`, `similarity` and
`staleness` separately, the `threshold`, `consecutiveWindows`, `windowSize`,
`minCalls`, the provider `model` id, and the short fingerprints and call ids in
the window. The message says both numbers in plain language, because a trip
report is an audit artifact and "87% similar, 96% of what came back you had
already seen" is checkable by a person.

---

## The queue

`packages/core/src/loop/queue.ts`. Everything here exists to honour one sentence
of ADR-002: the embedding work is not on the critical path.

- **Bounded, oldest-dropped-first.** Capacity 64 jobs. An agent can produce tool
  calls faster than a model can embed them, and growing without limit would turn
  a latency problem into a memory problem. It drops the **oldest** waiting job,
  because the semantic rule scores the *current* window: a call from thirty
  calls ago has already fallen out of the window it would have been scored in,
  so embedding it buys nothing.
- **Batched.** Up to 8 texts per `embed()` call. Note that under a steady
  arrival rate it does not actually get to batch — measured 300 batches for 300
  jobs — see [Benchmarks](Benchmarks) and [Limitations](Limitations).
- **Adaptively sampled.** Above a *projected* backlog of 2000 ms the queue
  admits every second offer, halving the arrival rate at the cost of a sparser
  window. The trigger is projected backlog — an EWMA of measured batch latency
  (α = 0.3) times the number of batches waiting — not raw depth, because a depth
  of 40 means nothing until you know whether a batch takes one millisecond or
  one second.
- **A provider that fails never breaks a call.** Every failure path — a provider
  that rejects, a queue that overflows, a consumer that throws — degrades
  AgentFuse to rule-only detection and records that it did. The failed batch is
  dropped rather than requeued, because requeuing keeps a broken provider busy
  failing the same texts while the window they belonged to moves on. A retry
  delay is armed (50 ms, doubling, capped at 2000 ms).
- **Nothing here starts a timer.** Core has no clock of its own beyond the
  injected `Clock` — phase 3 rejected a `Scheduler` port for exactly this
  reason, and `purity.test.ts` scans for `setTimeout`, `setInterval`,
  `setImmediate`, `queueMicrotask`, `process.hrtime` and `performance.now`. The
  retry delay is a deadline compared against `clock.now()`, and the thing that
  wakes the worker is the next `enqueue`. That is the right trigger anyway: the
  queue only matters while calls are flowing.

**Degradation is recorded with two distinct causes**, because a report that says
"sampled" while the embedding backend is dead would be lying:

| Cause | Meaning |
| --- | --- |
| `sampled` | Load was shed (overflow or sampling). The window is sparser than the policy asked for. |
| `unavailable` | The provider failed. **Nothing** was scored; only the deterministic rules ran. |

`unavailable` overrides `sampled` and a later shedding notice cannot downgrade
it. The session summary surfaces this, so a trip report can admit reduced
fidelity instead of quietly implying it scored everything — the same principle
ADR-007 applies to estimated token counts, applied to detection fidelity.

The detector also bounds its own session map (default 1024, least-recently-scored
evicted) because it cannot see a session being deleted from the store. A host
that knows better calls `forget(sessionId)` at session end, and the proxy
runtime does.

---

## The breaker

`packages/core/src/guards/breaker.ts` — one pure function over
`(state, event)`, so the transition table is tested exhaustively rather than
inferred from the behaviour of the guards that drive it.

```mermaid
stateDiagram-v2
    [*] --> closed
    closed --> open: trip, on_trip halt
    closed --> half_open: trip, on_trip require_approval
    open --> half_open: cooldown.duration elapsed
    half_open --> closed: cooldown.calls consecutive approvals
    half_open --> open: any re-trip, or a human denial
    open --> open: any further trip
    open --> closed: approve --session id --reset
    half_open --> closed: approve --session id --reset
```

**`closed`** is normal service. Guards evaluate, clean calls are forwarded.

**`open`** denies every `tools/call` with `BREAKER_OPEN` and a message telling
the agent to stop and report what it was trying to achieve. The refusal carries
the original trip's code and message, the cooldown, and the remaining
milliseconds. It is entered by a trip whose disposition is `halt` (the default),
and left when `cooldown.duration` has elapsed — checked lazily on the next call,
because core owns no timer — at which point it becomes `half_open`.

**`half_open`** is the interesting state: **the human is the probe.** Every call
is raised to `require_approval`, and `cooldown.calls` consecutive approvals
(default 3) close the circuit. It is entered by a trip whose disposition is
`require_approval`, or by a cooldown expiring. A re-trip while probing, or a
human denial, sends it straight back to `open` — a re-trip while probing is the
strongest possible signal that the agent has not recovered, so `half_open`
always falls back to `open` whatever the policy would otherwise have done. A
policy that would only have asked for approval cannot downgrade an already-open
circuit.

In `warn` mode nobody is asked, but the breaker still has to be able to
recover, so a call that was forwarded without re-tripping counts as the
warn-mode equivalent of an approved probe.

**`on_trip: warn`** never opens the circuit at all; it only annotates the
decision.

### `agentfuse approve --session <id> --reset` closes the breaker

Not to `half_open` — all the way to **`closed`**. This is ADR-009, and the
reasoning is worth reading because the implementation plan originally said
`open → half_open` and the core disagreed.

The two other routes into `half_open` share one property: **nobody looked.** One
is an instruction the policy gave in advance; the other is a counter filling up.
A `--reset` typed by hand is a different signal entirely — a person read the trip
report and overruled it. Waking that person again for the next three calls adds
friction, not information; they are the side that already knows.

The safety side is not empty:

- **Budget counters are not reset.** A budget is a cumulative fact about the
  session, not a transient fault to recover from. Only the loop window is
  cleared (`clearWindow` is set exactly when the circuit closes), plus any
  `pendingTrip` and any in-flight approvals.
- **If the loop is genuinely still running, the rule tier trips again within
  three calls.** So a mistaken `--reset` costs three calls, not unlimited
  licence.

The command prints what it did — "The breaker is now closed." — because the two
readings promise an operator different things and leaving it ambiguous would be
the worst option.

See [Approvals](Approvals) for the socket, the webhook, and the `--reason`
plumbing.

---

## `warn` mode is a first-class path

PRD §8's first listed risk is that false-positive trips destroy trust, and the
mitigation is the default. `mode: warn` is not a disabled code path; it is the
full path with one transformation at the end.

Everything runs: the guard chain, the breaker state machine, the semantic queue,
the trip reports. Then, in the engine, exactly once:

```
wouldTrip = mode === 'warn' && (enforceAction === 'deny' || enforceAction === 'require_approval')
action    = wouldTrip ? 'warn' : enforceAction
```

Downgrading happens in one place rather than as a second set of branches
scattered through every guard, so warn mode is a single well-understood
transformation of a real decision. The decision carries `wouldTrip: true`, a
`would_trip` line goes to stderr, the `policy_decision` telemetry event carries
the flag, and **the call is forwarded.**

That counter, on your own traffic, is the mechanism for measuring your own
false-positive rate before you enforce anything. Nothing in this project asks
you to trust its 0.0% on your workload: that number is from a corpus we wrote
(see [Benchmarks](Benchmarks)), and the `warn`-mode counter is from yours.

---

## Tuning

The defaults are calibrated, not chosen (see [Benchmarks](Benchmarks) for the
sweep). Start in `warn` mode, collect `would_trip` counts on your own traffic,
and then move one thing at a time.

| Symptom | What to move | Why |
| --- | --- | --- |
| A converging build-test or try-then-fix run gets halted | lower `window` toward 5, or `exact_repeat.count` up | A wide window sees three runs of one unchanging command across two rounds of edits. At `window: 8` the **deterministic tier alone** false-positives on 9% of the corpus's honest sessions, and no semantic threshold can undo that because the rules never consult one. |
| A specific read-only tool keeps tripping R1 | `idempotent: true` on that tool's rule | Doubles the exact-repeat threshold there. Repeating a genuinely idempotent read is wasteful, not dangerous. |
| Recovery attempts after failures get halted | `error_repeat.count` up | R2 already only counts a *trailing* run on one tool, so this is the remaining knob. |
| A legitimate two-tool alternation gets halted | `cycle.max_period` down to 2, or give that tool pair a per-rule `loop_detection` override | R3 looks for periods 2..`max_period`; narrowing it gives up the longer rotations. |
| Semantic false positives on honest, repetitive work | `semantic.threshold` up, or `consecutive_windows` to 2 | Raising the threshold gives up recall monotonically — the ROC table in [Benchmarks](Benchmarks) is the exact exchange rate. |
| Loops are missed | `semantic.threshold` down — **read the ROC table first** | 0.905 → 0.870 buys 1 point of recall for 5% false positives; 0.905 → 0.845 buys 3 points for **16%**. This is the trade PRD §6 declined. |
| Trips arrive too late | lower `window`, or `min_calls` | `min_calls` gates only the semantic rule; at the default `window: 5` / `min_calls: 5` the semantic tier does not score until the window is completely full. |
| The semantic tier scores nothing | check for `degraded` in the session summary | `unavailable` means the provider failed; `sampled` means load was shed. Neither ever fails a call. |
| You want the tier off, deliberately | `semantic.provider: none` | Turns the tier off without rewriting the rest of your loop configuration, and silences the "package configured but missing" warning. Calls are counted as `skipped`. |

Every loop key can also be overridden **per tool rule** via
`loop_detection` inside a `tools:` entry, which is how one noisy server gets a
wider window without loosening the whole policy. The settings are snapshotted at
enqueue time, so a rule's override belongs to the call it matched even if the
session has moved to a different tool by the time the vector comes back.
[Configuration](Configuration) has the full key reference.

### Two hard constraints on `threshold`

**1. It cannot be tuned finer than ±0.002.** `model_quantized.onnx` is
*dynamically* quantised, so the activation scale is derived from the whole input
tensor and a text embedded beside different neighbours comes back slightly
different. Worst measured batch-versus-single difference: **cosine 0.9983**
against itself (ADR-003). That makes ±0.002 the finest resolution at which a
score means anything. The benchmark's threshold grid steps by 0.005 for that
reason, and the operating point was required to stand at least 0.004 — twice the
floor — from the nearest session that would flip. Anything finer is not
measurement.

**2. It belongs to one model.** `threshold: 0.905` is a property of
`Xenova/all-MiniLM-L6-v2` int8's embedding space, not of loop detection in
general. **Changing `loop_detection.semantic.model` invalidates `threshold`** and
means recalibrating from scratch. Nothing stops you changing it; do not expect
the number to survive. The same applies to the embedding text itself — it is a
contract for exactly this reason.

---

## Trip codes

| Code | Tier | Fires when |
| --- | --- | --- |
| `LOOP_EXACT_REPEAT` | R1, hot path | Same fingerprint `exact_repeat.count` times with the same answer |
| `LOOP_ERROR_REPEAT` | R2, hot path | Trailing run of the same `(tool, errorSignature)`, `error_repeat.count` times |
| `LOOP_CYCLE` | R3, hot path | A period of 2..`cycle.max_period` repeated twice |
| `LOOP_SEMANTIC` | R4, off the hot path | `min(similarity, staleness) > threshold` for `consecutive_windows` windows |
| `BREAKER_OPEN` | breaker | The circuit is open or half-open when a call arrives |

All four loop codes emit a `tunedness.loop_detection` telemetry event, including
in `warn` mode where `enforced` is false — see [Telemetry](Telemetry). The
report written when one of them trips is described in
[Trip-Reports](Trip-Reports).

---

## Where to go next

- [Benchmarks](Benchmarks) — the corpus, the ablation that killed the
  single-axis design, the ROC sweep, the selection rule, and the latency table.
- [Limitations](Limitations) — every measured failure mode in one place,
  including the shapes this tier structurally cannot separate.
- [Configuration](Configuration) — the full `loop_detection` key reference.
- [Design-Decisions](Design-Decisions) — ADR-002 and ADR-003 in prose, including
  the amendments measurement forced.
