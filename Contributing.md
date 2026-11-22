# Contributing

This page is the working agreement. It is short on process and specific about
the few rules that have held for every phase of the build, because those rules
are the reason the codebase is in the state it is in.

Read the root
[README](https://github.com/Tunedness/AgentFuse/blob/main/README.md) first for
what the tool does, and [Architecture](Architecture) for how the packages are
held apart — several of the rules below are enforced by tests named there.

---

## Getting set up

Node.js **≥ 20.19** is required (`engines` in every manifest). npm workspaces —
not pnpm.

```sh
git clone https://github.com/Tunedness/AgentFuse.git
cd AgentFuse
npm install
npm run build
```

**On linux/x64, install this way instead:**

```sh
ONNXRUNTIME_NODE_INSTALL=skip npm install
npm run build
```

`@tunedness/agentfuse-embeddings-local` depends on `onnxruntime-node`, whose postinstall
reads a per-platform manifest. The `linux/x64` entry asks for `cuda12`, and those
binaries are deliberately absent from the npm tarball — so every plain
`npm install` there fetches `Microsoft.ML.OnnxRuntime.Gpu.Linux` from nuget.org:
**236,037,232 bytes**, outside any npm cache, for a GPU runtime this code never
loads. Skipping it costs nothing at all, because `session.ts` pins
`executionProviders: ['cpu']`. Both CI workflows and the release workflow set
`ONNXRUNTIME_NODE_INSTALL: skip` workflow-wide for this reason.

`npm test` needs **neither the network nor the model**. A fake `fetch`, a fake
tokenizer and a fake session cover every line of the download gate and the
pooling recipe. If you want the real-model tests as well:

```sh
node packages/cli/dist/main.js models install
```

They then run by themselves — `describe.runIf` on the model being in the cache —
so a developer who has the model gets them for free and CI does not.

---

## The gate

Verbatim. Every phase of this project has passed exactly these five commands
before anything was committed, and a change is not finished until they are
green:

```sh
npm run lint
npm run typecheck
npm run build
npm test
npm run schema:check
```

`npm run typecheck` is `tsc -b && tsc -p tsconfig.test.json` — the second half
exists because each package's tsconfig `exclude`s `**/*.test.ts` so `dist/` stays
publishable, which would otherwise leave the tests entirely unchecked.

### The rule that goes with the gate

**Reaching green never means relaxing tsconfig strictness, disabling a lint
rule, or lowering the coverage threshold. The code gets fixed instead.**

This is not negotiable and it is the single most load-bearing habit in the
repository. The strictness set — `strict` plus `noUncheckedIndexedAccess`,
`exactOptionalPropertyTypes`, `verbatimModuleSyntax`, `noImplicitOverride`,
`noImplicitReturns`, `noFallthroughCasesInSwitch`, `noUnusedLocals`,
`noUnusedParameters` — is load-bearing rather than decorative. It has already
found real bugs: `noUncheckedIndexedAccess` is what exposed five unreachable
`?? 0` branches in a distance function, and removing them was what surfaced that
the function could not suggest a fix for the most common typo shape in the first
place.

The one permitted escape: **a lint rule that genuinely conflicts with a
justified pattern is disabled narrowly, on that line, with a comment saying
why.** Never file-wide, never in the config. Two directories are exempt from
Biome entirely — `packages/core/schemas/` and `bench/*/results.json` — for the
same reason in both cases: the file is a generator's output, so its formatting is
the generator's business, and `schema:check` would otherwise report drift after
every `biome format`.

The coverage gate is 90% on `packages/core/src/**` only, and it genuinely
bites — it was raised to 100% once and deliberately broken to prove it does.

---

## `.ssot` precedes code

Umbrella ADR-002: **scope-changing work updates the product requirements or adds
a decision record *first*.** The documents come before the code; the code
conforms to them, not the other way round.

Where they live, relative to the repository root:

| File | What it holds |
| --- | --- |
| `../.ssot/PRD.md` | AgentFuse's product requirements — the single source of truth for scope, success metrics and the open/commercial boundary |
| `../.ssot/ADR.md` | AgentFuse's own decision records, ADR-001 … ADR-010 |
| `../../../Tunedness/.ssot/PRD.md` | The umbrella platform requirements |
| `../../../Tunedness/.ssot/ADR.md` | The umbrella decision records, ADR-001 … ADR-005 |

**The umbrella records outrank AgentFuse's own** and a tool-level record cannot
override them. The four that bind most often: open core with no crippleware,
`.ssot` before code, the shared telemetry contract, and no invented protocols.
[Design-Decisions](Design-Decisions) retells all of them in English.

The decision records are written in Turkish, and one record has one shape:

```markdown
## ADR-0NN: <the decision, as a statement>

**Durum:** Kabul edildi · **Tarih:** YYYY-MM-DD

**Bağlam:** What was true that made this a question. The constraint, the
measurement, or the thing that turned out not to hold.

**Karar:** What is decided, in the present tense, specific enough to be
checkable against the code.

**Sonuçlar:** What this costs, what it forecloses, and what has to be true
downstream. Including the bad news.
```

When a decision is later overturned or narrowed by evidence, **the record is
amended in place rather than replaced**, with a dated block naming what
measured it:

```markdown
**Değişiklik (YYYY-MM-DD, <where the measurement came from>):** …
**Açıklama (YYYY-MM-DD'de eklendi):** …
```

Four of the ten records carry such a block. That history is the most valuable
part of the file — see [Design-Decisions](Design-Decisions) for what each
reversal cost.

There is one more document, and it is not optional reading before you start:
**`docs/implementation-status.md`**, about 2900 lines, Turkish. It is the
accumulated build record — every phase, every draft file that was kept or
rewritten and why, every contradiction between a briefing and reality, and every
trade-off that was measured and declined. If a design choice in the code looks
arbitrary, the answer is almost certainly in there.

---

## The policy schema is Zod-first

`fusepolicy.yaml`'s schema is defined once, as a Zod object, in
`packages/core/src/policy/schema.ts`. The published JSON Schema at
`packages/core/schemas/fusepolicy.v1.schema.json` is **generated from it** and
committed.

The workflow when you change the schema:

1. Edit the Zod object.
2. Regenerate: `npm run schema:generate`.
3. **Commit the regenerated artifact** along with your change.

CI checks for drift in a dedicated `schema-drift` job (`npm run schema:check`,
pinned to Node 24 because the generator is a `.mts` file run through Node's
native type stripping). The reason is concrete rather than tidy-minded: people's
editors validate against the committed JSON Schema while the runtime validates
against the Zod object. If those two disagree, **an editor accepts a policy the
runtime will reject** — or underlines a valid one in red. That is exactly the
class of bug worth making unshippable.

Two related habits in the same area:

- **Defaults come from one place: core's Zod schema.** `config.ts` supplies no
  fallback values of its own anywhere, because a second copy of a default drifts
  from the first and then the published JSON Schema tells people's editors
  something the runtime does not believe. The single deliberate exception is
  `DEFAULT_MODEL` in `commands/models.ts`, because `models install` has to run
  **without** a policy — `init`'s own output recommends installing the model before
  writing one.
- **`agentfuse init`'s output is validated against the *published* schema**, not
  against the Zod object, because the JSON Schema is a projection of it and the
  two can diverge. A starter file the runtime accepts but the editor underlines is
  precisely the bug worth catching. The validator is forty lines in
  `src/testing/json-schema.ts` — the phase briefing forbade a new dependency and
  was right to: `ajv` for one test is a bad trade. **The validator itself is
  tested** against nine known violations, because a validator that silently passes
  everything is worse than no test at all.

---

## Test conventions worth knowing

- **The coverage gate applies to `packages/core/src/**` only** — lines, functions,
  branches, statements, all at 90%. Core is the whole product's safety net; if its
  decisions are wrong, a working agent gets halted or a runaway one does not. The
  proxy, CLI and embeddings packages are measured and reported but not gated,
  because they are thin and padding their numbers would tell nobody anything.
- **`src/testing/` is excluded from coverage and from the package builds.** It
  holds harnesses, scenario doubles, the in-process OTLP receiver, a raw JSON-RPC
  wire client and the JSON Schema validator — test scaffolding that happens not to
  end in `.test.ts`. Publishing it would turn every scenario into public contract.
- **Real-process tests get a longer timeout because they wait on the machine, not
  on the code.** `wrap-process.test.ts`, `cli.test.ts` and
  `approve-process.test.ts` spawn the built `dist/main.js` as an actual process and
  carry `vi.setConfig({ testTimeout: 20_000 })`. The comment says why: Vitest's
  5 s default is enough in isolation and too tight under a loaded full-suite run,
  which shows up as a random red build rather than as a bug. **The assertions are
  about behaviour, never speed** — if you find yourself asserting a duration, that
  is the bug.
- **There is an ONNX-free embedding double**, and it is why CI can exercise the
  semantic path with nothing installed. `HashingProvider`, exported from
  `@tunedness/agentfuse-core/testing`, hashes character trigrams into fixed buckets and
  normalizes. It is explicitly **not** an embedding model and must never be
  configured as a production provider — it lives on the `testing` subpath for the
  same reason `FakeClock` does. Its own honesty is tested separately (the "behaves
  plausibly" cases): if a change made near-identical texts score low, every
  semantic test would still pass while testing nothing.
- **One test opens a socket to the internet, and only on request.**
  `model.test.ts`'s cold-download case runs under `AGENTFUSE_TEST_DOWNLOAD=1`,
  fetches into a temporary directory so it proves a first-run install rather than a
  cache hit, and takes about 18.5 s. Its real-model siblings run automatically when
  the model is already cached.
- **No test touches a developer's real state.** Every approval-flow test takes its
  own socket via `AGENTFUSE_APPROVAL_SOCKET`; nothing writes into `~/.agentfuse`.
  To produce a stale socket, the tests spawn a child and `SIGKILL` it — a clean
  `close()` already unlinks the path, so a stale socket is by definition what a
  process that never got to close leaves behind.
- **Architectural rules are tests, not paragraphs.** Before adding a dependency,
  an import or a `console.log`, know that `purity.test.ts` (core),
  `boundary.test.ts` (proxy), `discipline.test.ts` (CLI and embeddings) and
  `host.test.ts` (CLI) will tell you no, and that the lists inside them are
  deliberate. Adding a file to `boundary.test.ts`'s engine-importer list is a
  decision: every entry is one more thing McpGuard cannot lift into the shared
  package without a rewrite.

---

## Commit messages

**Imperative mood, and prose that explains *why*.** Look at `git log` for the
house style — the subject lines are sentences about intent, not summaries of the
diff:

```
Ask whether the answers moved, not only whether the requests did
Make releasing a decision somebody makes, not a push
Stop CI fetching a CUDA runtime it will never load
Give the real-process tests a wall clock they can meet
```

The body is where the reasoning goes: what was measured, what was rejected and
why, what the alternative would have cost. Several commit bodies in this
repository are the only surviving record of a rejected design, and that is
intentional.

**No trailers of any kind.** The message ends with the last sentence of the
prose; nothing follows it. Specifically forbidden, and this is not an exhaustive
list:

- `Co-Authored-By:` — any agent, any tool, any vendor
- `Generated-By:` and every other tool signature
- `🤖 Generated with …` attribution lines
- session links of any form
- `Signed-off-by:` — unless a maintainer explicitly asks for it

The same applies to pull request bodies and issue text: no attribution block.

One more habit, relevant if you ever run more than one agent or worktree against
this repository: **`git add` stages explicit paths, never `git add -A`.** After a
`changeset version`, for instance, the working tree also holds build output and a
coverage directory, and neither belongs in a release commit.

---

## The benchmark rule

**The numbers are not softened.**

`bench/` holds the detection corpus (200 labelled sessions, 2084 calls,
committed as `bench/detection/corpus.jsonl` with its sha256 pinned by a test)
and the latency harness. They run separately from `npm test`, because they need a
23 MB model and minutes rather than seconds:

```sh
npm run bench:corpus     --workspace @tunedness/agentfuse-bench
npm run bench:detection  --workspace @tunedness/agentfuse-bench
npm run bench:latency    --workspace @tunedness/agentfuse-bench
```

`bench.yml` runs both on `main` and on pull requests that touch any package's
`src/` or `bench/`, on Node 24 only — the matrix in `ci.yml` proves the product
runs on 20, 22 and 24, while a benchmark on three Node versions would produce
three sets of numbers and no way to say which is *the* measurement.

The recall gate is set to `GATE.recall = 0.85` against a measured 0.87, with the
gap allowing for int8 kernels not being bit-identical across platforms. The
false-positive gate sits at the product requirement's own figure, because that one
is met. **The gate deliberately does not check the ≥90% target**, and every run
prints the verdict against it unconditionally: gating on a number the current
design cannot reach would make the workflow permanently red, and a gate nobody
reads is not a gate.

**That recall number is the record of what was achieved, not a bar to be
lowered.** Reducing it is not how a change gets through. If detection gets worse,
the thing to lower is not the gate — the thing to discuss is the algorithm.
[Benchmarks](Benchmarks) has the method and the full sweep;
[Limitations](Limitations) has what the design currently cannot separate.

The same discipline applies to the corpus itself. One negative scenario
(`list-traverse-process`) reads templated file contents, which makes it look
*more* loop-like than reality and is precisely what squeezes the threshold.
Changing it would improve the headline number by weakening the trap, so it
stands. If you change the corpus, say in the commit body whether the change makes
the test harder or easier, and be ready to defend the direction.

One thing that must not change casually: **`semanticEmbeddingText` in
`packages/core/src/loop/embed-text.ts` is a contract.** Every threshold the
calibration produced is a property of that exact text layout. If it changes, the
calibration is void and has to be redone.

---

## Release mechanics

Publishing is a button, not a consequence of merging. `release.yml` has no
`on: push` on purpose — a workflow that publishes whatever lands on `main` turns
"we merged the version PR" into "we shipped", and for a tool that sits in front of
somebody's agent, the gap between those two sentences is where the last look
happens.

**Changesets**, with independent per-package versions (`fixed: []`,
`linked: []`, `@tunedness/agentfuse-bench` ignored). A change that should appear in a
release note gets a changeset:

```sh
npm run changeset
```

Then, as two `workflow_dispatch` steps that can be days apart:

1. **`step: version`** — runs `npm run version`, which is `changeset version`
   (consumes `.changeset/*.md`, bumps the manifests, writes the changelogs)
   followed by `scripts/sync-versions.mjs` (carries the new numbers over to the
   exported `*_VERSION` constants), then opens a pull request. Nothing is published. **That diff is the release notes; read it as
   such.**
2. **`step: publish`** — after that pull request is merged, uploads the four
   packages with `npx changeset publish`.

Both steps run the full five-command gate first, on the exact commit being
released rather than trusting what `ci.yml` said about some earlier merge commit.
A release is the one build where "it was green yesterday" is not good enough, and
re-running the gate costs two minutes.

Things worth knowing before you touch the release path:

- **Publishing is gated on a GitHub `npm` environment.** Until somebody creates it
  and puts `NPM_TOKEN` in it, the `publish` job cannot run at all; once it exists
  it can carry required reviewers, so publishing needs a second pair of eyes
  without this workflow having an opinion about whose.
- **Provenance is on** (`NPM_CONFIG_PROVENANCE: 'true'` plus `id-token: write`),
  so the tarball on npm traces back to the workflow run and the commit that built
  it. For a tool people install to enforce limits, a verifiable build origin is
  worth the one line it costs.
- **`publish` refuses to run with changesets still pending**, because a non-empty
  `.changeset/` means the version pull request was never merged and the manifests
  carry versions nobody reviewed.
- **The exported `*_VERSION` constants are separate declarations from the manifest
  versions**, deliberately, so no package reads JSON at runtime. `changeset
  version` moves only the manifests, so `npm run version` follows it with
  `scripts/sync-versions.mjs`, which rewrites the constants in `src/`. If you
  ever bump a manifest by hand, run that script yourself;
  `npm run versions:check` reports drift without writing anything (it is not wired
  into CI yet). `packaging.test.ts` fails until they agree — which is exactly right: an
  `agentfuse 0.1.0` that reports `0.0.0` in its own trip reports is worse than a
  red build.
- **The `pack` job is a receipt, not the check.** `packaging.test.ts` already
  asserts the four file lists on every `npm test`; the job prints them and uploads
  the tarballs. It uses `npm pack --dry-run` rather than `npm publish --dry-run`,
  because the latter contacts the registry and exits non-zero without credentials —
  so it would be either permanently red or holding a token it has no business
  holding.
- **`bench` never ships.** `private: true`, no `files` field. The packaging audit
  confirms no tarball carries `.test.`, `src/testing/`, `.map`, `.tsbuildinfo`,
  `.onnx` or `bench/`.

### The name is decided and v0.1.0 is published

**The CLI's published name is decided (ADR-012, which replaced ADR-011):
`@tunedness/agentfuse`.** The unscoped npm name `agentfuse` belongs to somebody
else, and so does the `@agentfuse` scope, so every package ships in the
`@tunedness` scope; the command the CLI installs stays `agentfuse`. The name no
longer blocks anything. v0.1.0 is published on npm.
[Roadmap](Roadmap) keeps the
measured alternatives as a record.

The release path was also verified end to end once already, from outside the
repository: all four packages were `npm pack`ed, installed into a directory that
never sees the workspace, and driven with a raw JSON-RPC client. That step catches
a broken `exports` map, a missing `bin`, or a file that fell out of `files` — which
is the class of bug that only appears *after* publishing. It is worth repeating
before each later release rather than trusting the memory of it.
