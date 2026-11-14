# Installation

This is the authoritative page for getting AgentFuse onto a machine: what it
needs, the honest state of the npm registry, the optional semantic tier and what
it really costs, every environment variable, and how to hand the whole thing to
an MCP client.

The [README](https://github.com/Tunedness/AgentFuse/blob/main/README.md) has the
five-step quickstart. This page has the parts that bite.

## Requirements

| | |
| --- | --- |
| Node.js | **≥ 20.19**, declared in every package's `engines`. |
| Module system | **ESM only.** Every package is `"type": "module"` and its `exports` map offers no `require` entry. |
| Package manager | npm. The repository is an npm workspace with a committed `package-lock.json`. |
| Tested on | Node 20, 22 and 24 in CI, on `ubuntu-latest`. The repository's `.nvmrc` pins 24 for development. |

Nothing in the repository exercises Windows, and CI does not run there. The
approval socket's fallback path does read `USERPROFILE` as well as `HOME`, so
the intent is present, but **Windows support is unverified** — treat it as
untested rather than as supported.

## The npm situation, stated plainly

**v0.1.0 is prepared and not published.** The release plumbing exists and has
not been run: a changeset describing the release, and a release workflow with no
`on: push` trigger at all — publishing is two deliberate `workflow_dispatch`
steps (`version` opens a release pull request; `publish`, gated on a protected
`npm` environment, uploads with npm provenance and refuses to run while any
changeset is still pending). On top of that there was a real obstacle, and it
has been decided (ADR-011, replaced by ADR-012):

- The unscoped name **`agentfuse` on npm belongs to somebody else.** It was
  registered on 2026-03-07 at version 0.0.1, described as "Intelligent LLM agent
  cost optimization runtime. Coming soon." A `npm publish --dry-run` of this
  repository's CLI package failed on it.
- **Do not install `@agentfuse/*` packages from npm.** That scope is not this
  project's: npm refused to create the `agentfuse` organization ("The
  organization name 'agentfuse' is not available."), because it belongs to
  somebody else (ADR-012).
- So every package moved to the `@tunedness` scope, and the CLI is published as
  **`@tunedness/agentfuse`**. The package is `@tunedness/agentfuse`; the command
  it installs is **`agentfuse`**, because the `bin` field is independent of the
  package name. For a global install that means
  `npm i -g @tunedness/agentfuse`, after which you type `agentfuse …`.

Every `npx @tunedness/agentfuse …` line in this wiki and in the README is the shape of
the command once the release is cut. It has not been cut yet, so today use
route 1 below.

## Three ways to get it

### 1. Clone and build — the only route that works today

```sh
git clone https://github.com/Tunedness/AgentFuse.git
cd AgentFuse
npm install          # see the linux/x64 warning below before running this
npm run build
node packages/cli/dist/main.js --help
```

`node packages/cli/dist/main.js` is `agentfuse` for the rest of the
documentation. An alias keeps the examples readable:

```sh
alias agentfuse="node $PWD/packages/cli/dist/main.js"
```

> **On linux/x64, run `ONNXRUNTIME_NODE_INSTALL=skip npm install` instead.**
> A workspace install installs *every* package, and
> `@tunedness/agentfuse-embeddings-local` depends on `onnxruntime-node` — whose postinstall
> downloads a 236 MB CUDA runtime on linux/x64 that AgentFuse never loads. This
> applies even if you never intend to use the semantic tier. Details in
> [The optional semantic tier](#the-optional-semantic-tier) below; the
> repository's own CI sets the variable workflow-wide for exactly this reason.

### 2. `npx`, once a release exists — the intended shape

```sh
npx @tunedness/agentfuse init
npx @tunedness/agentfuse wrap --name filesystem -- \
  npx -y @modelcontextprotocol/server-filesystem /srv/projects
```

This is what the README's quickstart assumes. It will not work until the release
is published.

### 3. Global install — also once published

```sh
npm install -g @tunedness/agentfuse
agentfuse --version
```

Prefer `npx` or a project-local dependency for anything an MCP client launches:
the client holds an absolute `command` and `args`, and a globally pinned version
is one more thing that can drift out from under it.

## Verifying it worked

Four checks, in the order that isolates a problem fastest.

```sh
agentfuse --help        # exits 0 and lists eight commands
agentfuse --version     # the versions of the packages that shipped together
agentfuse init          # writes ./fusepolicy.yaml, mode: warn
agentfuse validate      # exits 0 and prints what the policy resolves to
```

From a clone, `--version` prints `agentfuse 0.0.0 (core 0.0.0, proxy 0.0.0)`.
That is correct and not a broken build: versions are held at `0.0.0` in the
repository until a release is cut, precisely because the release has not been
cut.

`validate` is the check worth reading closely. On a freshly written starter
policy it prints:

```
… /fusepolicy.yaml is a valid FusePolicy.

  mode             warn
  policy sha256    <64 hex characters>
  found via        a search upwards from the working directory

  budgets (per session)
    max_duration            30m   exact
    max_calls               200   exact
    max_tokens_estimated    400000   floor estimate of tool I/O only
    max_usd_estimated       $5.00   floor estimate, at $3/$15 per Mtok
    on_exceeded             halt

  loop detection
    window                  5 calls, min_calls 5
    exact_repeat            3
    error_repeat            3
    cycle.max_period        4
    semantic                local, threshold 0.905, one window
    on_trip                 halt
    cooldown                3 approvals or 2m

  tool rules       1 (first match wins)
    tools[0]   *                        allow

  reports          …/.agentfuse/reports

  Note: the semantic tier needs @tunedness/agentfuse-embeddings-local, which is not a
  dependency of this CLI.
  Without it, mode: warn warns and continues on the deterministic rules;
  mode: enforce refuses to start.
```

Two things to note. The **resolved absolute path and how it was found** are
printed, which is the fastest way to catch a policy file you did not mean to
load. And that closing note is printed **whenever the policy asks for
`provider: local`** — it is a statement about the dependency graph, not a probe
of your machine. `validate` does not check whether the companion package is
installed; the `wrap` startup path does, and that is the next section.

Exit codes are the other half of verification: `0` success, `2` usage (a bad
flag, a missing file, a typo), `3` a policy that does not validate, `4` a
configured capability is not installed, `70` the wrapped server or the run
itself failed. **There is no `1`.** See [CLI](CLI).

## The optional semantic tier

AgentFuse's deterministic loop rules — exact repeats, repeated error signatures,
short cycles — need no model, no network and no second install. They catch 60 of
the 87 loops the benchmark corpus contains. The semantic tier catches the other
27, and it needs a companion package that **no published AgentFuse package
depends on**. That separation is deliberate and this is the measurement behind
it.

### What it costs

| | |
| --- | --- |
| `@tunedness/agentfuse-embeddings-local` itself | 29.3 kB packed, 86.8 kB unpacked, 22 files |
| `onnxruntime-node` | **113.5 MB compressed, 292 MB unpacked** (npm's own `unpackedSize` field reports 301 MB) |
| `@huggingface/tokenizers` | 600 kB, zero dependencies |
| Measured `node_modules` growth | 177 MB → 472 MB, i.e. **+295 MB** |
| The model | **23.7 MB** in three files, fetched separately on first use |
| Extra on linux/x64, unless skipped | **236 MB** of CUDA runtime, from nuget.org, never loaded |

`onnxruntime-node` ships every platform's binaries in one tarball with no
per-platform `optionalDependencies` to narrow it down. A 300 MB `npx @tunedness/agentfuse`
would end adoption for a tool whose whole pitch is a frictionless drop-in — so
the runtime lives in a companion package, and the CLI finds it with a dynamic
`import()` at runtime. A test fails the build if `@tunedness/agentfuse-embeddings-local`
ever appears in the CLI's dependencies.

### The linux/x64 trap

```sh
ONNXRUNTIME_NODE_INSTALL=skip npm install @tunedness/agentfuse-embeddings-local
```

On linux/x64, `onnxruntime-node`'s postinstall script reads a per-platform
manifest whose default requirement there is `cuda12`. Those binaries are
deliberately **absent** from the npm tarball, so every install fetches
`Microsoft.ML.OnnxRuntime.Gpu.Linux` from nuget.org — measured at
**236,037,232 bytes** — outside any npm cache, for a GPU runtime this code never
touches.

**`ONNXRUNTIME_NODE_INSTALL=skip` costs nothing.** The inference session is
pinned to `executionProviders: ['cpu']`: this is a background embedding queue on
a developer's machine, not a training rig. The repository's CI sets the variable
at workflow level, saving close to a gigabyte per run across its matrix. The
same trap catches anyone cloning the repository, because a workspace install
installs the companion package too.

On macOS (darwin/arm64) the binaries ship inside the tarball and the postinstall
is not needed at all; under npm 11's install-scripts gate it was observed not to
run, with no ill effect.

### Getting the model

```sh
agentfuse models install
```

`--model <id>` defaults to the policy's `loop_detection.semantic.model`, or
`Xenova/all-MiniLM-L6-v2` when there is no policy yet — the command has to work
before a policy exists, because the starter file recommends installing the model
first.

Three files are fetched, each pinned by revision, byte count and sha256:

| File | Bytes |
| --- | --- |
| `onnx/model_quantized.onnx` | 22,972,370 |
| `tokenizer.json` | 711,661 |
| `tokenizer_config.json` | 366 |

Total **23,684,397 bytes (≈23.7 MB)**. The tokenizer files are fetched first, on
purpose: they are a thousandth of the download and they prove the network path
works, so a bad proxy or a 403 costs a second instead of 23 MB.

**`Xenova/all-MiniLM-L6-v2` is the only model in the pinned table today.** A
model id that is not in it is refused rather than downloaded unverified — "we
have no digest, so skip verification" is not a gate — and the error lists the ids
it knows. The realistic cause is a typo in a policy file. Note also that the
calibrated `threshold: 0.905` belongs to *this* model's embedding space:
changing `loop_detection.semantic.model` invalidates it. See
[Loop-Detection](Loop-Detection).

### The model cache

```
<cache root>/agentfuse/models/<owner>--<model>/<revision>/<file>
```

The cache root is the first of: an explicit `cacheDir` option, then
`AGENTFUSE_CACHE_DIR`, then `$XDG_CACHE_HOME/agentfuse`, then
`~/.cache/agentfuse`. An empty string counts as unset, so a shell carrying
`export XDG_CACHE_HOME=` does not send the cache to `/agentfuse`.

Two details that matter later:

- **The revision is a directory step, not part of a filename.** Re-pinning the
  model writes beside the old copy rather than over it, so bisecting,
  downgrading, and two checkouts on one machine all keep working.
- **`/` in a model id becomes `--`.** One directory per repo, and no id can walk
  out of the cache root with `..`. Only pinned ids reach this path anyway; this
  is the second lock on a closed door.

The download is written as a gate, because the bytes on the other end are about
to be handed to a native inference runtime:

1. **`AGENTFUSE_OFFLINE=1` refuses before a socket is opened**, naming both the
   variable and the path it wanted. `0` and the empty string count as off; every
   other value counts as on. What it prevents is the ambiguous failure — a
   thirty-second DNS timeout on a machine you believed was offline.
2. **The pinned byte count is a ceiling.** A longer body is cut mid-stream by an
   `AbortController` rather than buffered and then rejected, so an endless
   response can neither exhaust memory nor fill the disk.
3. **The temporary file lives in the destination directory** with a random
   suffix — same directory so the `rename` is atomic on one filesystem, random
   suffix so two processes downloading the same model each write their own file
   and each rename a *complete* one into place. A reader sees nothing, or a whole
   file.
4. **The digest is checked before the rename.** A mismatch deletes the temporary
   file and throws with both digests. There is no "try anyway" path.

**Verification is a precondition of loading, not a side effect of downloading.**
Every file is verified even when nothing is downloaded, which makes
`agentfuse models install` a repair tool as well: a cache corrupted later is
caught by the same check, and only the bad file is re-fetched.

And starting a proxy never turns quietly into a 23 MB download:
`createEmbeddingProvider` does not fetch. A missing model is an error that names
`agentfuse models install`.

### Configured but absent: the decision table

There is one decision point in the CLI for this, and every row below is pinned
by its own test.

| Policy says | Companion package | What happens |
| --- | --- | --- |
| `semantic.enabled: false` | — | The detector is **not attached, silently.** Asking for it to be off and getting it off is not a degradation — including in `enforce`. |
| `semantic.provider: none` | — | The same. This is the documented off switch. |
| `provider: local` | present | Attached. |
| `provider: local`, `mode: warn` | missing | **A warning on stderr, and the run proceeds** with the deterministic rules at full strength. |
| `provider: local`, `mode: enforce` | missing | **A hard error before the first call, exit `4`**, naming what to install and offering `provider: none`. |
| `provider: openai`, any mode | — | No backend for it ships in v0.1.0: a warning in `warn`, an error in `enforce`. Better than attaching nothing and letting a report imply it scored. |
| `provider: local` | present but exporting no `createEmbeddingProvider`, or unable to load the model | The warn/enforce split above, with a **different message** — "upgrade it" and "install it" are different instructions. |

The `enforce` row is the only one carrying a judgement. In `enforce` the operator
has said "break the circuit on my behalf"; starting anyway with one of the named
detectors missing would be the tool quietly deciding that a subset of the
requested protection was close enough. In `warn` nothing is being enforced yet,
the run is an observation, and refusing to start would cost a whole session to
protect somebody from a weaker report.

The platform's open-core rule is that the open core must be genuinely useful
without the commercial layer — no crippleware. Here that cashes out as: the
deterministic tier is complete without the second install step.

## Environment variables

| Variable | Read by | Effect |
| --- | --- | --- |
| `AGENTFUSE_POLICY` | CLI | Names the policy file. Rung 2 of the search, after `--policy` and before the upward search for `fusepolicy.yaml`. |
| `AGENTFUSE_APPROVAL_SOCKET` | CLI | Absolute path for the approval socket, overriding the default locations. |
| `XDG_RUNTIME_DIR` | CLI | Where the approval socket goes otherwise: `$XDG_RUNTIME_DIR/agentfuse/approvals.sock`. |
| `HOME`, `USERPROFILE` | CLI | Last resort for that socket: `~/.agentfuse/approvals.sock` — the usual case on macOS, where `XDG_RUNTIME_DIR` is conventionally unset. |
| `AGENTFUSE_CACHE_DIR` | `embeddings-local` | Cache root for the model, ahead of `XDG_CACHE_HOME`. |
| `XDG_CACHE_HOME` | `embeddings-local` | Cache root otherwise; falls back to `~/.cache`. Empty counts as unset. |
| `AGENTFUSE_OFFLINE` | `embeddings-local` | `1` (or anything other than `0`/empty) forbids every download, before any socket is opened. |
| `ONNXRUNTIME_NODE_INSTALL` | npm, at install time | `skip` avoids the 236 MB CUDA fetch on linux/x64. |
| `AGENTFUSE_TEST_DOWNLOAD` | test suite | `1` enables the one test that opens a socket to the internet. Development only — see [Contributing](Contributing). |

One more variable is *named by you*: `approvals.webhook.secret_env` holds the
**name** of the environment variable carrying the webhook's shared secret, never
the secret itself, because the policy file is meant to be committed and diffed.
See [Approvals](Approvals).

The socket variables and the policy variable exist for the same reason: an MCP
client can set `args` and `env` but usually cannot set a working directory.

## Wiring it into an MCP client

In a client's server configuration, `agentfuse wrap` takes the place of the
server's own command, and everything after the bare `--` is that server's
untouched command line.

[`examples/claude-desktop.json`](https://github.com/Tunedness/AgentFuse/blob/main/examples/claude-desktop.json)
is a working configuration with three entries, and it is checked against the
real argument parser by a test — a `--mode warm` typo in a file people paste
from is a support burden nobody can see. The three entries are chosen to cover
the three shapes you will actually need:

- **`filesystem`** — the minimal case: `--name`, `--policy` as an absolute path,
  then `--` and the server.
- **`github`** — `--mode enforce`, with the policy supplied through
  `AGENTFUSE_POLICY` in the entry's `env` alongside the server's own
  `GITHUB_PERSONAL_ACCESS_TOKEN`. Use this shape when you would rather keep
  paths out of `args`.
- **`slow-local-server`** — a long-running local server:
  `--request-timeout 600000` because the SDK's 60-second default would kill a
  tool that genuinely takes ten minutes, `--relay sampling,elicitation,roots` to
  declare those client capabilities upstream, and `--quiet` to keep AgentFuse's
  own stderr out of the client's log.

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y", "@tunedness/agentfuse", "wrap",
        "--name", "filesystem",
        "--policy", "/absolute/path/to/fusepolicy.yaml",
        "--",
        "npx", "-y", "@modelcontextprotocol/server-filesystem", "/srv/projects"
      ]
    }
  }
}
```

From a clone today, replace `"command": "npx"` and the `"-y", "@tunedness/agentfuse"` pair
with `"command": "node"` and the absolute path to
`packages/cli/dist/main.js`.

**Always name the policy explicitly**, with `--policy` or with
`AGENTFUSE_POLICY`. An MCP client launches the server in a working directory you
did not choose — often `/` — so the upward search for `fusepolicy.yaml` cannot be
relied on there. The resolved absolute path appears in the `policy_loaded`
diagnostic and in `validate`, so a surprising choice is visible rather than
mysterious.

Two more things worth knowing before the first run:

- **stdout carries JSON-RPC frames and nothing else**, asserted on raw bytes by
  a test that spawns the built binary as a real process. The wrapped server's
  stderr passes through byte-for-byte; AgentFuse's own lines are prefixed
  `[agentfuse]`.
- **`agentfuse serve` is not a guarded gateway in v0.1.0.** It binds an HTTP
  endpoint and resolves session identity, but it does not forward tool calls, and
  it says so in `--help`, on startup and in every response. Install AgentFuse in
  `wrap` mode. See [CLI](CLI) and [Design-Decisions](Design-Decisions).

## Next

[Configuration](Configuration) for the policy file itself, [CLI](CLI) for the
commands, [Recipes](Recipes) for worked setups, and
[Troubleshooting](Troubleshooting) when an install does not behave.
