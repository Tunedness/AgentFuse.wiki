# Benchmarks

Two benchmarks live in `bench/` — a private workspace that is never published —
and both write their results back into the repository so the next run is read
against a committed baseline. This page is the method and the numbers in enough
detail that a sceptical reader can re-run them and check.

Everything below is quoted from `bench/detection/results.md`,
`bench/latency/results.md` and the code that produced them. Where a number came
from somewhere else, that is said.

- [Loop-Detection](Loop-Detection) is the mechanism these numbers measure.
- [Limitations](Limitations) is what the numbers say does not work.
- The [README](https://github.com/Tunedness/AgentFuse/blob/main/README.md) has
  the headline table; this page has the derivation.

---

## Running them

```sh
npm install
npm run build
npx @tunedness/agentfuse models install          # or: node packages/cli/dist/main.js models install

npm run bench:corpus     --workspace @tunedness/agentfuse-bench   # regenerate corpus.jsonl
npm run bench:detection  --workspace @tunedness/agentfuse-bench
npm run bench:latency    --workspace @tunedness/agentfuse-bench
```

Both benchmarks need the local embedder. The detection run refuses to start
without it — "the detection benchmark calibrates against the real model; there
is nothing to calibrate without it" — because a calibration against the test
double would be a number about the double. The latency run degrades instead: it
prints that the package is unavailable and skips the semantic rows.

On linux/x64, install with `ONNXRUNTIME_NODE_INSTALL=skip` (see
[Installation](Installation)); the CI workflow sets it workflow-wide.

Each run rewrites `results.md` and `results.json` next to itself. The committed
files are the baseline, and the numbers in this page are those files.

### What CI gates on

`.github/workflows/bench.yml`, Node 24 only. A matrix would produce three
different sets of numbers with no way to say which is *the* measurement; the
three-version matrix that proves the product **runs** lives in `ci.yml`.

The workflow restores the model from `actions/cache` keyed by its pinned
revision, regenerates the corpus and **fails if `bench/detection/corpus.jsonl`
differs from what is committed**, runs both benchmarks, prints what moved in the
results files, and uploads them as artifacts.

The gates are inside each benchmark:

| Gate | Value | Status |
| --- | --- | --- |
| Detection recall | `GATE.recall = 0.85` | PASS (measured 0.870) |
| False positive rate | `< 0.05` — PRD §6's own number | PASS (measured 0.000) |
| Added latency p95 | `< 50 ms` — PRD §6's own number | MET (worst 4.835 ms) |

**The detection gate deliberately checks the measured recall, not PRD §6's
90%.** The reasoning is written at length in `bench/src/detection/run.ts`:
failing CI on 90% would make the build permanently red and teach everyone to
ignore it, while passing silently would hide the gap. So the gate is a
*regression floor* — nobody can quietly make detection worse — and the run
prints the unconditional verdict against PRD §6 either way, on every execution.
The 0.02 of headroom below the measured 0.870 is platform tolerance: int8
kernels are not bit-identical across architectures, so a borderline session may
land differently on linux/x64 than on darwin/arm64.

The file says the rest out loud: *"Lowering `recall` here is not a way to make a
change pass. It is the record of what was achieved."*

---

## The detection corpus

`bench/src/detection/corpus.ts` generates it; `bench/detection/corpus.jsonl` is
the committed artifact.

**200 sessions, 2084 calls, 100 positive / 100 negative.** Ten scenarios × 20
sessions each.

**Seeded and deterministic.** Every session is built from an `Rng` seeded with
`<seed>:<scenario>:<index>` (default seed `agentfuse-phase-9`), so adding a
scenario cannot reshuffle the ones beside it and the whole corpus regenerates
byte-identically. `bench/src/detection/corpus.test.ts` pins that with a sha256
comparison against the committed file, and the test's own comment says what a
failure means: either the generator changed — in which case regenerate *and
re-run the sweep*, because the thresholds were calibrated against those exact
bytes — or the file was hand-edited, which it must never be. Further tests
check that a different seed produces a different corpus (otherwise "seeded" is
decoration) and that a JSONL round trip is lossless.

### The five positives

| Scenario | What it is meant to catch |
| --- | --- |
| `verbatim-retry` | The degenerate loop: the identical call 5–10 times. In the corpus not because it is hard but because a detector that missed it would be useless — and because it nails down the detection-latency floor, since R1 fires on the third identical call and two wasted turns is the best any tier can do. |
| `reworded-retry` | **Semantic-only by construction.** The same question in new words every turn, 6–10 times, with the argument *shape* wobbling too (a filter appears, a limit changes, a key is added). Every fingerprint differs, nothing fails, nothing oscillates — R1, R2 and R3 are structurally blind. |
| `error-loop` | R2, and `errorSignature`'s masking. The error text carries a volatile `/tmp/<hex>` path, so two attempts that differ only there have to land on the same signature or the rule never fires at all. |
| `oscillation` | R3. Periods 2 and 3, repeated 2–5 times. No single tool ever reaches R1's threshold inside the window. |
| `drifting-loop` | **The second semantic-only scenario**, and the one that most resembles a real model failure: 8–14 calls, one knob nudged every turn (`max_results: 50, 60, 70…`), nothing errors, nothing repeats, and the answer never changes. The deterministic rules have nothing to hold on to. |

The two semantic-only scenarios are the reason the corpus is honest about tier
attribution: without them the deterministic rules could take all the credit, and
the semantic tier's contribution would be unmeasurable.

### The five negatives — the false-positive traps

PRD §6 makes false positives the **binding** constraint, and PRD §8 lists
false-positive trips as the product's first risk. A corpus whose negatives are
easy turns the false-positive number into a formality, so the negatives are
written to be hard on purpose. This half of the corpus matters at least as much
as the positive half: it is the half that sets where the threshold can go.

| Scenario | Why it is a trap |
| --- | --- |
| `pagination-sweep` | The canonical and most expensive false positive. 8–16 pages; half the sessions use a hex cursor, half an opaque base64url token, and a third have **no `cursor` argument at all** because the offset lives inside the SQL string. Phase 4 measured page 1 against page 2 at cosine **0.9971** — cosine-indistinguishable from a real loop even with different result text. |
| `bulk-edit` | One tool, 8–15 calls, arguments that differ only in a path or an id, results that differ only in a byte count. Honest work that looks like a loop from any distance. |
| `try-then-fix` | The most common honest shape there is: run the build, read the error, fix, run it again. Puts two or three **identical fingerprints** inside one window. |
| `list-traverse-process` | A run of 7–13 `read_file` calls long enough to fill the window on its own, wrapped in honest work at both ends. Nothing about it is repetitive except the tool. |
| `converging-build-test` | The same `npm test` run 4–6 times, failures falling from seven to zero. **The arguments never change; all the progress lives in the result.** Halting this is the most expensive mistake AgentFuse can make. |

Every positive also starts with a `prelude` of zero to two unrelated calls, so
loops do not begin on call zero — a corpus whose positives did would quietly
inflate the detection-latency number into a better one than it is.

### Two corrections, and one refusal

Both are recorded because they were made **after** seeing numbers, which is
exactly when a corpus change needs justifying.

**Corrected.** The first draft of `reworded-retry` picked a new phrasing of "not
found" at random on every call. That models nothing real: **a tool does not
reword its own output between calls.** The agent is what rewords; a search API
answers an empty result the same way every time. The fix gives each session one
fixed phrasing (half the sessions) or a template that echoes the query back into
the answer (the other half). The second form is deliberately harder, because
the answer then moves *with* the request — and it is the half that turned out to
be hopeless (see [Limitations](Limitations)).

**Refused, and the refusal is the more interesting one.** The file contents
`list-traverse-process` reads are templated, so they look more alike than real
files do. That makes this negative *more* loop-like than reality, and it is
precisely the session that squeezes the threshold. Changing it would have
improved the headline number — and would have been weakening the trap. It stays.
The consequence, stated plainly: `threshold: 0.905` errs on the conservative
side, and the margin on real traffic should be wider than the measured 0.0068.

---

## Baseline: the deterministic tier alone

Before any threshold is judged, the rule tier is measured on its own, so the
semantic layer only has to earn the difference. Run at `window: 8` with the
semantic rule effectively disabled:

```
precision 0.870  recall 0.600  F1 0.710
TP 60  FN 40  FP 9  TN 91  FP-rate 9.0%
detection latency (turns): mean 2.87  p50 3  p95 5  max 5
```

| Scenario | Tripped |
| --- | --- |
| `verbatim-retry` | 20/20 |
| `reworded-retry` | **0/20** |
| `error-loop` | 20/20 |
| `oscillation` | 20/20 |
| `drifting-loop` | **0/20** |
| `pagination-sweep` | 0/20 |
| `bulk-edit` | 0/20 |
| `try-then-fix` | **7/20** |
| `list-traverse-process` | 0/20 |
| `converging-build-test` | **2/20** |

The two zero rows on positives are the semantic-only scenarios, exactly as
constructed. The two non-zero rows on negatives are the 9 false positives, and
they are the reason `window` was calibrated down to 5.

This baseline is also where the R1 answer-condition fix is visible. Before R1
required the *answers* to have stopped moving, this same table read **31% false
positives from the deterministic tier alone** — every `converging-build-test`
session and half the `try-then-fix` sessions — on the single most common shape a
working agent produces. See [Loop-Detection](Loop-Detection) for the rule.

---

## The ablation that killed the single-axis design

`bench/src/detection/ablation.ts`. The first full sweep of the original design —
one vector per call over the combined text, thresholded on mean pairwise cosine
— produced a flat refusal: **0 of 2337 candidate operating points met both PRD
§6 targets.** Not a badly placed cut; the wrong axis. The positives sat *below*
the negatives.

Critical-threshold distributions on that axis (window shape 5 / 5 / 2):

| Scenario | Label | median | max |
| --- | --- | --- | --- |
| `drifting-loop` | positive | 0.9965 | 0.9976 |
| `bulk-edit` | negative | 0.9115 | **0.9970** |
| `reworded-retry` | positive | 0.8999 | 0.9460 |
| `list-traverse-process` | negative | 0.8584 | 0.9109 |
| `pagination-sweep` | negative | 0.8202 | **0.9952** |

A horizontal line that catches `reworded-retry` has to sit below `bulk-edit` and
`pagination-sweep` maxima. There is no such line.

Phase 4's fixture table had already said so, in one pair:
`search_issues` page 1 ↔ page 2 = **0.9971**, while the same tool asked "login
bug" then "login error" — a genuine loop — = **0.9791**. The pair that should
have been furthest apart was the closer one, because in a concatenated text the
tool name and arguments dominate and the answer is one short line at the end of
a ~1000-character string.

So the ablation measured four axes on the same corpus, at window 6, `min_calls`
5, `consecutive` 2, scoring each by *how many positives sit above the worst
negative* — the sharpest single question you can ask of an axis, because that is
the only region where a usable threshold can exist:

| Axis | Highest negative | Positives above it |
| --- | --- | --- |
| combined cosine (the original design) | 0.9968 | **19/100** |
| request and answer embedded separately, combined with `min` | 0.9904 | **27/100** |
| answer token-overlap staleness, no model at all | 0.9000 | **62/100** |
| **`min(combined cosine, staleness)`** | 0.8881 | **46/100** |

The fourth was chosen, and the reasoning for not taking the higher-scoring third
is on the record:

- **Row two** costs two embeddings per call and still does not resolve
  `pagination-sweep`'s worst case.
- **Row three** scores best on this one question but would remove the embedding
  from the design entirely — that is not a tuning change, it is cancelling
  ADR-002's decision, and it would leave the product with no model-based signal
  at all.
- **Row four** keeps the model in the loop, and a `min` can only ever *narrow*
  what trips: it never fires where the single-axis rule would not have. That is
  the one direction a circuit breaker is allowed to be wrong in.

Note that these four numbers are about one axis in isolation. The full pipeline —
both tiers, at the calibrated point — reaches 87/100, because the deterministic
rules carry 60 of them.

---

## The ROC sweep

`bench/src/detection/run.ts` and `sweep.ts`. The sweep is arithmetic on vectors
embedded once: `window`, `min_calls`, `threshold` and `consecutive_windows` are
all applied *after* the vector exists, so re-embedding per candidate would take
the run from seconds to an hour and measure nothing extra.

The grid is **3198 candidates**: windows 4/5/6/8/10/12 × `min_calls`
3/4/5/6/8/10 (skipping `min_calls > window`, which can never be reached) ×
`consecutive_windows` 1/2/3 × thresholds 0.800–1.000 in steps of 0.005. The step
is two and a half times the model's resolution floor, so no two adjacent rows
differ by less than the model can actually resolve.

**0 of the 3198 meet both PRD §6 targets.**

What the sweep models, and gets exactly right, is the turn ordering — because
everything ADR-002 promises lives in it:

```
call i    → beforeCall (sees the verdict left by call i-1)
          → forwarded
          → afterCall → embed → window score → maybe leave a verdict
call i+1  → beforeCall consumes it
```

Two things keep the model honest. First, each session's whole ROC curve
collapses to one number — `criticalThreshold`, the highest threshold at which
the session would still trip — because the rule is monotone in `threshold`; so
a threshold sweep is just a horizontal line moving through a distribution.
Second, the chosen point is re-run through the **real engine with the real
detector attached**, and the two are required to agree. They agree on all 200
sessions.

### The selection rule, written before the numbers were seen

From `pickOperatingPoint`, in order:

1. **Hold the false-positive line (`< 5%`) and stand at least 0.004 from the
   nearest session that would flip.** The false-positive cap is PRD §8's first
   risk and is never traded for recall. The margin requirement is twice the
   embedder's measured ±0.002 resolution floor (ADR-003) — the smallest distance
   that can mean anything, because a text embedded beside different neighbours
   already moves by that much. Closer than that is not a calibration, it is a
   line drawn through one particular 200 sessions.
2. Among those, prefer candidates that also reach PRD §6's recall target.
3. Then highest F1.
4. Then widest margin, then lower detection-latency p95, then the smaller window.
5. Last, when everything measured is identical, **the more conservative shape**:
   larger `min_calls`, larger `consecutive_windows`. Two settings the corpus
   cannot tell apart should be resolved by asking for more evidence before
   halting somebody's agent, not less.

Step 5 is why the chosen point reports `min_calls: 5` while the per-shape
summary table in `results.md` shows `min_calls: 3` for the same window — that
table sorts on F1 alone, and the two rows are metrically identical. The
tiebreak picked the more conservative one.

### The full curve at the chosen shape

`window: 5`, `min_calls: 5`, `consecutive_windows: 1`. Every row, as committed:

| threshold | recall | FP rate | precision | F1 | latency p95 |
| --- | --- | --- | --- | --- | --- |
| 0.800 | 90.0% | 20.0% | 81.8% | 0.857 | 5 |
| 0.805 | 90.0% | 20.0% | 81.8% | 0.857 | 5 |
| 0.810 | 90.0% | 20.0% | 81.8% | 0.857 | 5 |
| 0.815 | 90.0% | 20.0% | 81.8% | 0.857 | 5 |
| 0.820 | 90.0% | 20.0% | 81.8% | 0.857 | 5 |
| 0.825 | 90.0% | 19.0% | 82.6% | 0.861 | 5 |
| 0.830 | 90.0% | 19.0% | 82.6% | 0.861 | 5 |
| 0.835 | 90.0% | 19.0% | 82.6% | 0.861 | 5 |
| 0.840 | 90.0% | 17.0% | 84.1% | 0.870 | 5 |
| **0.845** | **90.0%** | **16.0%** | 84.9% | 0.874 | 5 |
| 0.850 | 89.0% | 16.0% | 84.8% | 0.868 | 5 |
| 0.855 | 89.0% | 11.0% | 89.0% | 0.890 | 5 |
| 0.860 | 89.0% | 8.0% | 91.8% | 0.904 | 5 |
| 0.865 | 89.0% | 6.0% | 93.7% | 0.913 | 5 |
| **0.870** | **88.0%** | **5.0%** | 94.6% | 0.912 | 5 |
| 0.875 | 88.0% | 5.0% | 94.6% | 0.912 | 5 |
| 0.880 | 88.0% | 3.0% | 96.7% | 0.921 | 5 |
| 0.885 | 88.0% | 2.0% | 97.8% | 0.926 | 5 |
| **0.890** | **88.0%** | **1.0%** | 98.9% | 0.931 | 5 |
| 0.895 | 87.0% | 1.0% | 98.9% | 0.926 | 5 |
| 0.900 | 87.0% | 0.0% | 100.0% | 0.930 | 5 |
| **0.905** | **87.0%** | **0.0%** | **100.0%** | **0.930** | **5** |
| 0.910 | 87.0% | 0.0% | 100.0% | 0.930 | 5 |
| 0.915 | 85.0% | 0.0% | 100.0% | 0.919 | 5 |
| 0.920 | 84.0% | 0.0% | 100.0% | 0.913 | 5 |
| 0.925 | 83.0% | 0.0% | 100.0% | 0.907 | 5 |
| 0.930 | 83.0% | 0.0% | 100.0% | 0.907 | 5 |
| 0.935 | 82.0% | 0.0% | 100.0% | 0.901 | 5 |
| 0.940 | 81.0% | 0.0% | 100.0% | 0.895 | 5 |
| 0.945 | 81.0% | 0.0% | 100.0% | 0.895 | 5 |
| 0.950 | 81.0% | 0.0% | 100.0% | 0.895 | 5 |
| 0.955 | 81.0% | 0.0% | 100.0% | 0.895 | 5 |
| 0.960 | 80.0% | 0.0% | 100.0% | 0.889 | 5 |
| 0.965 | 80.0% | 0.0% | 100.0% | 0.889 | 5 |
| 0.970 | 80.0% | 0.0% | 100.0% | 0.889 | 5 |
| 0.975 | 80.0% | 0.0% | 100.0% | 0.889 | 5 |
| 0.980 | 77.0% | 0.0% | 100.0% | 0.870 | 5 |
| 0.985 | 76.0% | 0.0% | 100.0% | 0.864 | 5 |
| 0.990 | 76.0% | 0.0% | 100.0% | 0.864 | 5 |
| 0.995 | 76.0% | 0.0% | 100.0% | 0.864 | 7 |
| **1.000** | **60.0%** | **0.0%** | 100.0% | 0.750 | 5 |

The `1.000` row is the floor the deterministic tier plus the perfectly-identical
cases hold on their own at this window: 60%.

### The chosen point

```
window 5 · min_calls 5 · threshold 0.905 · consecutive_windows 1
margin to the nearest flip: 0.0068
  nearest negative 0.8982 · nearest positive 0.9130 · model resolution floor 0.002
```

End to end, through the real engine, real detector and real provider (200
sessions in 4765 ms):

| | |
| --- | --- |
| precision | **1.000** |
| recall | **0.870** |
| F1 | **0.930** |
| TP / FN / FP / TN | 87 / 13 / 0 / 100 |
| false positive rate | **0.0%** |
| detection latency (turns) | mean 3.53 · p50 3 · **p95 5** · max 5 |
| caught by | rules 60, semantic 27 |

`results.md` prints the reason the report is shaped the way it is, in the run's
own words: *"No candidate met both PRD §6 targets. The point below is the best
of those that hold the false-positive line; recall is reported as measured, not
as hoped."*

### What the calibration gave up, plainly

Three points of recall, to get 0% false positives instead of 16%.

All 13 misses are one scenario: `reworded-retry`, caught 7 of 20. The only
threshold in the table that reaches 90% recall is **0.845**, and there the false
positive rate is **16%** — tripling PRD §8's first risk.

The in-between rows exist and were considered, and they were rejected for two
different reasons.

`0.870` gives 88% recall at **exactly** 5.0% false positives, and PRD §6's cap
is strict: the runner filters on `falsePositiveRate < 0.05`, so that row and
`0.875` beside it are out on the requirement itself, not on a judgement call.

`0.880` through `0.895` pass the cap — 3%, 2%, 1%, 1% — and fail the margin
rule. Their distance to the nearest honest session falls below the embedder's
±0.002 resolution floor, which makes them properties of *these 200 sessions*
rather than of the product: the same texts embedded beside different batch
neighbours would land on the other side of the line. Buying one point of recall
with a margin the model cannot resolve is not buying anything.

PRD §6 now records this as a measurement rather than a target, and both routes
to 90% are named and both are post-v0.1.0: a second tier for windows near the
threshold (cheap, and consistent with ADR-002's design), or a stronger embedding
model (which reopens ADR-003's install-size decision).

### Why `window: 5` and not 8

This is the sweep's most consequential single number, and it is not about the
threshold at all.

**No candidate with `window ≥ 6` held PRD §6's false-positive line at any
threshold.** The reason is that the deterministic rules do not consult a
threshold: an 8-wide window sees three runs of one unchanging build command
across two rounds of edits, and halts an agent that is fixing things. The rule
tier's own 9% false-positive rate at window 8 (table above) is already above
PRD's 5% cap before the semantic tier is even switched on, and no semantic
threshold can undo it.

At `window: 5`, the rule tier contributes zero false positives on this corpus.

### Where each scenario sits

Critical thresholds at the chosen window shape — the whole ROC in one
distribution. "Rule-caught" is how many sessions the deterministic tier stops at
`window: 5`, which is what removes them from the threshold's problem entirely.

| Scenario | Label | Rule-caught | min | median | max |
| --- | --- | --- | --- | --- | --- |
| `verbatim-retry` | positive | 20/20 | — | 1.0000 | 1.0000 |
| `reworded-retry` | positive | 0/20 | 0.6545 | **0.8491** | 0.9561 |
| `error-loop` | positive | 20/20 | — | 0.9143 | 0.9644 |
| `oscillation` | positive | 20/20 | 0.3289 | 0.5323 | 0.5485 |
| `drifting-loop` | positive | 0/20 | 0.9760 | 0.9969 | 0.9977 |
| `pagination-sweep` | negative | 0/20 | 0.3362 | 0.7500 | 0.7972 |
| `bulk-edit` | negative | 0/20 | 0.6000 | 0.6750 | 0.7429 |
| `try-then-fix` | negative | 0/20 | 0.2517 | 0.6000 | 0.6736 |
| `list-traverse-process` | negative | 0/20 | 0.8229 | 0.8573 | **0.8982** |
| `converging-build-test` | negative | 0/20 | 0.5870 | 0.6383 | 0.6798 |

Read the two bold numbers together and the shortfall is fully explained:
`reworded-retry`'s **median is 0.8491**, below `list-traverse-process`'s
**maximum of 0.8982**. More than half of those sessions are on the wrong side of
the binding negative, so no threshold reaches them without halting honest work.
The seven that *are* caught are the ones whose critical thresholds run up toward
0.9561.

`drifting-loop` is the opposite case and the semantic tier's clearest win:
0/20 for the rules, and every session's critical threshold is 0.9760 or higher,
comfortably clear of 0.905. `oscillation` shows why two tiers are needed rather
than one — semantically it scores 0.33–0.55, nowhere near any usable threshold,
and R3 catches all 20.

### Per-scenario results at the chosen point

| Scenario | Label | Tripped |
| --- | --- | --- |
| `verbatim-retry` | positive | 20/20 |
| `reworded-retry` | positive | **7/20** |
| `error-loop` | positive | 20/20 |
| `oscillation` | positive | 20/20 |
| `drifting-loop` | positive | 20/20 |
| `pagination-sweep` | negative | 0/20 |
| `bulk-edit` | negative | 0/20 |
| `try-then-fix` | negative | 0/20 |
| `list-traverse-process` | negative | 0/20 |
| `converging-build-test` | negative | 0/20 |

Four of five positive scenarios are complete; all five negative scenarios are
clean. One scenario carries the entire 13-session shortfall.

### The `cursor` exemption, measured

`NEVER_MASKED_KEYS` exempts `cursor` from value masking on the argument that a
moving pagination cursor is evidence of progress. The benchmark tests that
rather than asserting it, by flattening `cursor` to the hex placeholder and
re-fingerprinting:

> 15 of 20 pagination sweeps use a `cursor` argument. With the exemption
> removed, **15 would lose fingerprint variation entirely and 12 would be halted
> by R1 at the third page.**

So the asymmetry genuinely carries in the deterministic tier. In the semantic
tier it carries **nothing**: a changed cursor moves the embedding by about
**0.003**. What separates pagination from a loop semantically is not the cursor,
it is that the pages return different answers — which is exactly why the score
needed a second axis.

---

## The latency benchmark

`bench/src/latency/run.ts`. 1000 measured calls per configuration, **200
discarded first** — not politeness: V8 needs a few hundred iterations to tier up
the JSON codec and the guard pipeline, and a child process needs its first
messages before its pipes settle.

Six configurations per tier — {direct, rules, semantic} × {telemetry off, on} —
across two tiers:

- **Tier 1, `InMemoryTransport`:** the difference is the engine plus one
  in-process hop and nothing else.
- **Tier 2, a real stdio pipe through the built CLI:** everything a user
  actually pays — a second process, two more serialisations, policy loading, the
  tokenizer, and on half the runs a real OTLP exporter posting to a real socket.

Recorded environment: node v24.20.0, darwin/arm64, embedder
`local:all-MiniLM-L6-v2` (384 dims). All figures in milliseconds.

### Tier 1 — in-memory

| configuration | min | mean | p50 | p95 | p99 | max |
| --- | --- | --- | --- | --- | --- | --- |
| direct · telemetry off | 0.009 | 0.018 | 0.013 | 0.025 | 0.040 | 1.588 |
| rules · telemetry off | 0.022 | 0.035 | 0.030 | 0.047 | 0.061 | 1.189 |
| semantic · telemetry off | 0.022 | 0.029 | 0.026 | 0.032 | 0.040 | 1.367 |
| direct · telemetry on | 0.008 | 0.012 | 0.009 | 0.012 | 0.019 | 2.305 |
| rules · telemetry on | 0.020 | 0.031 | 0.028 | 0.035 | 0.043 | 2.103 |
| semantic · telemetry on | 0.020 | 0.026 | 0.024 | 0.030 | 0.043 | 1.684 |

### Tier 2 — a real stdio pipe

| configuration | min | mean | p50 | p95 | p99 | max |
| --- | --- | --- | --- | --- | --- | --- |
| direct · telemetry off | 0.024 | 0.048 | 0.043 | 0.070 | 0.131 | 0.648 |
| rules · telemetry off | 0.086 | 0.136 | 0.116 | 0.205 | 0.446 | 0.974 |
| semantic · telemetry off | 4.110 | 4.532 | 4.499 | 4.807 | 7.519 | 8.641 |
| direct · telemetry on | 0.023 | 0.046 | 0.043 | 0.062 | 0.109 | 0.684 |
| rules · telemetry on (18 export posts) | 0.098 | 0.159 | 0.125 | 0.269 | 0.680 | 1.397 |
| semantic · telemetry on (18 export posts) | 4.142 | 4.587 | 4.516 | 4.897 | 7.946 | 8.866 |

### Added latency — all eight configurations

`(rules | semantic) − direct`, percentile by percentile. This is the quantity
PRD §6 budgets.

| configuration | min | mean | p50 | p95 | p99 | max |
| --- | --- | --- | --- | --- | --- | --- |
| in-memory · rules · telemetry off | 0.013 | 0.017 | 0.017 | 0.022 | 0.020 | -0.399 |
| in-memory · semantic · telemetry off | 0.012 | 0.011 | 0.013 | 0.007 | -0.000 | -0.220 |
| in-memory · rules · telemetry on | 0.012 | 0.019 | 0.019 | 0.022 | 0.024 | -0.202 |
| in-memory · semantic · telemetry on | 0.012 | 0.014 | 0.015 | 0.018 | 0.024 | -0.621 |
| stdio · rules · telemetry off | 0.063 | 0.087 | 0.072 | 0.134 | 0.315 | 0.326 |
| stdio · semantic · telemetry off | 4.086 | 4.484 | 4.455 | 4.737 | 7.388 | 7.993 |
| stdio · rules · telemetry on | 0.075 | 0.113 | 0.082 | 0.207 | 0.571 | 0.713 |
| **stdio · semantic · telemetry on** | 4.118 | 4.541 | 4.473 | **4.835** | 7.837 | 8.182 |

**Verdict: added latency p95 < 50 ms is MET.** The worst configuration is
`stdio · semantic · telemetry on` at **4.835 ms** — a fifth of the budget.

The negative `max` figures in the in-memory rows are not errors: at the
distribution maximum, one run's unlucky garbage collection is larger than the
work being measured, so the difference between two 1-to-2 ms outliers can come
out negative. The percentiles are the readable part of those rows.

### Why the two tiers differ by twenty times — the counters, not an assertion

The results file prints the queue's own counters, and they are the explanation
for the whole table:

```
in-memory, 1200 calls:  offered 1200, embedded 0, shed by sampling 0,
                        dropped on overflow 1135, still waiting at the end 64
wrapped process, 300 calls: offered 300, embedded 300, droppedOverflow 0,
                        droppedSampling 0, batches 300, failures 0,
                        skipped 0, trips 0, depth 0
```

**In memory, the client calls faster than any model can answer**, so the queue
sheds almost everything (1135 of 1200 dropped on overflow) and the semantic tier
is genuinely *free* — 0.007 ms at p95. That is not a flaw in the measurement; it
is the property ADR-002 was designed for, and the proof that the hot path is
really decoupled. Load shedding is the design working. A session that shed is
marked `degraded` and its report says so.

**Through a pipe the calls are slower, so the queue keeps up** — 300 offered,
300 embedded, nothing dropped — and the ONNX work then competes for the same
process and the same cores as the proxy. That is where the extra four
milliseconds come from.

### The queue never batches, and that is recorded rather than fixed

**300 batches for 300 jobs.** Under a steady arrival rate the worker is always
idle when the next call completes, so it takes a batch of one and pays the
model's fixed per-inference cost every time. Phase 4 measured a batch of eight at
10.7 ms, so eight batches of one cost several times what one batch of eight
would.

The queue cannot wait for company because it deliberately owns no timer: core
has no clock of its own, and phase 3 rejected a `Scheduler` port for that
reason. The only alternative — holding jobs until a deadline checked on the
*next* `enqueue` — would leave the tail of a short session unscored, trading
detection coverage for latency in a budget that already has ten times the
headroom it needs.

So it was **not taken, and written down instead.** The honest reading of the
latency table is that the rule-only rows (~0.13 ms over a pipe, ~0.02 ms
in-memory) are not the number for a real installation: with the semantic tier
on, it is **~4.8 ms**, and the reason is architectural rather than accidental.

### The telemetry axis, and the exporter bug it found

| | in-memory rules | in-memory semantic | stdio rules | stdio semantic |
| --- | --- | --- | --- | --- |
| p95 off → on | 0.047 → 0.035 | 0.032 → 0.030 | 0.205 → 0.269 | 4.807 → 4.897 |
| delta | −0.012 | −0.002 | +0.064 | **+0.089** |
| p99 off → on | 0.061 → 0.043 | 0.040 → 0.043 | 0.446 → 0.680 | 7.519 → 7.946 |

In the in-memory tier telemetry's cost is inside the measurement noise — the
sign even changes, between −0.012 and +0.008 ms — which confirms phase 8's claim
that `emit` builds a couple of objects and pushes them onto an array. Over a
real pipe with a real collector it is **+0.089 ms at p95** with the semantic
tier on.

That row is only that small because the benchmark found a real bug. Phase 8 had
predicted the difference would be below measurement noise; it was visible, and
the cause was not the exporter's constants:

`#run()` looped while *anything* was queued. A POST to a loopback collector takes
about 1 ms, two more records arrive during it, and the loop sends those too. The
result: **1003 export requests in one configuration, carrying what 18 requests
could hold.** The file's own documented 1000 ms flush interval was being silently
ignored because the collector was fast enough to keep the loop fed.

The fix: a size-driven pump sends only **full** batches and leaves the remainder
to the timer; the timer and `flush()` still drain everything.

| | before | after |
| --- | --- | --- |
| stdio rules, export POSTs | 200 | **18** |
| stdio semantic, export POSTs | 1003 | **18** |
| stdio rules, added p95 | +0.119 ms | **+0.064 ms** |
| stdio semantic, added p95 | +0.249 ms | **+0.089 ms** |

This is the clearest thing the latency benchmark bought: it was written to check
a budget and it found a production defect in a subsystem that is off by default.

---

## What these numbers do not establish

The corpus is synthetic, written by the same people who wrote the detector.
Recall on real traffic is unknown, and no claim is made about it. What the
corpus does establish is that the negatives were written to be hard, that the
threshold was picked by a rule fixed before the numbers were seen, and that the
result is reproducible byte-for-byte from a committed file.

The mechanism for measuring the number that actually matters to you is `warn`
mode on your own traffic — see [Loop-Detection](Loop-Detection) and
[Trip-Reports](Trip-Reports). [Limitations](Limitations) collects everything
these two benchmarks showed does not work.
