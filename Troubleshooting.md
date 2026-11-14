# Troubleshooting

A runbook: **symptom → why it happens → what to do.** Every message and exit code
quoted here is the one the code actually produces.

Two things to know before anything else, because they explain half of what looks
like a bug:

- **AgentFuse's own output is on stderr, prefixed and structured.** Every line
  looks like `[agentfuse] {"event":"policy_loaded","path":"…", …}`. The prefix is
  plain text so you can tell AgentFuse's lines from the wrapped server's at a
  glance; the payload is JSON so you can grep it. In wrap mode **stdout is the
  agent's JSON-RPC stream and carries nothing else** — if you are looking for
  AgentFuse in stdout, that is why you cannot find it.
- **The default mode is `warn`.** In `warn` mode every decision is computed and
  every trip report is written, and **the call is forwarded anyway**. If you
  expected calls to be blocked and they are not, check the `mode` first.

---

## After wrapping, the agent says the tool server is broken

**Symptom.** The MCP client reports a parse error, "invalid JSON-RPC", a
connection that closes, or a server that was working fine a moment ago. Often
intermittent, and often only after the first tool call.

**Why.** In stdio wrap mode this process's **stdout is the agent's JSON-RPC
stream**. One stray line on it — a `console.log`, a progress bar, a banner —
corrupts every frame after it, and the client blames the server.

The two most common sources:

1. **The wrapped server writes to stdout.** An MCP server over stdio must write
   protocol frames to stdout and everything else to stderr. A server that prints a
   startup banner or a debug line to stdout was already broken before AgentFuse
   arrived; wrapping just makes it visible sooner. AgentFuse forwards the child's
   **stderr byte-for-byte**, so that is where to look.
2. **Something in a hook or a patched module writes to stdout.** If you passed
   `--hook ./hook.mjs`, a `console.log` inside it goes to this process's stdout
   and lands in the middle of a frame.

AgentFuse itself cannot be the cause, and this is enforced rather than promised:
`boundary.test.ts` fails the build if any source file in the proxy package
touches `console.*` or `process.stdout`, `discipline.test.ts` does the same for
the CLI outside `main.ts`, and `host.test.ts` restricts `process.stdin` /
`process.on` / `process.kill` to `main.ts` and `host.ts`. A real-process test
spawns the built entry point and asserts on the **raw bytes** of stdout that no
non-protocol line appears — a diagnostic that happens to be valid JSON would
still corrupt the stream, so parsing is not good enough and the assertion does
not parse.

**What to do.**

- Run the server **without** AgentFuse and watch its stdout. Anything that is not
  a JSON-RPC frame is the bug.
- Run the wrap with `--quiet`: under `--quiet`, AgentFuse emits nothing at all on
  stderr, so whatever remains on either stream is the server's.
- If you use `--hook`, move every `console.log` in it to `console.error`, or
  remove them.

---

## Nothing ever trips

**Symptom.** The agent loops, burns calls, and AgentFuse never says anything.

Work through these in order.

**1. You are in `warn` mode — which is the default.** `warn` never blocks. What it
*does* do is emit a `would_trip` line for every decision that would have broken
the circuit:

```
[agentfuse] {"event":"would_trip","sessionId":"…","tool":"fs__read_file","codes":["LOOP_EXACT_REPEAT"]}
```

Count those over real traffic. That number is what tells you whether `enforce` is
safe for you. Then:

```sh
agentfuse report list      # what is on disk, newest first
agentfuse wrap --mode enforce --name fs -- <server command>
```

**2. The semantic tier is not attached.** Look for one of these on startup:

```
[agentfuse] {"event":"semantic_attached","provider":"…","dims":384}
[agentfuse] {"event":"semantic_off","reason":"semantic loop detection is off in this policy …"}
[agentfuse] {"event":"semantic_unavailable","mode":"warn"}
```

`semantic_off` means the policy asked for it to be off (`semantic.enabled: false`
or `provider: none`) — that is not a degradation. `semantic_unavailable` means it
was asked for and could not be loaded; see
[the companion-package section](#loop_detectionsemanticprovider-is-local-but-agentfuseembeddings-local-is-not-installed).
Without the semantic tier you still get the three deterministic rules, which
caught 60 of the 87 loops in the benchmark on their own — but the reworded-retry
and drifting-loop shapes are structurally invisible to them.

**3. The loop shape is one the rules cannot see, or one the semantic tier misses.**
The deterministic rules need an identical fingerprint (R1), a repeated error
signature (R2), or a short rotation (R3). If the agent's arguments change every
turn and nothing errors, only the semantic tier can see it — and 13 of the
benchmark's 100 positive sessions are missed on purpose, all of them the "same
request asked again in different words" shape. See [Limitations](Limitations).

**4. `min_calls` has not been reached.** `min_calls` (default 5) gates **the
semantic rule only**. The deterministic rules deliberately ignore it, so
"the same call three times trips on the third" still works.

**5. A tool rule is matching before the loop rules run.** The pipeline order is
breaker → policy → budget → rule loops, and a `deny` or an `allow` that stops the
chain makes the later questions moot. Run `agentfuse validate` and read the
resolved rules; **the first matching glob wins**, and an unmatched tool is
allowed.

**6. The session is not the one you think it is.** Budgets and windows are per
session. In `wrap` mode one child process is exactly one session, so this is
unambiguous — but if your MCP client spawns a fresh `agentfuse wrap` per call,
every call is its own session with its own empty window. Check the
`session_start` / `session_end` lines: one pair per agent run is what you want.

---

## Everything trips

**Symptom.** Legitimate work is being halted, repeatedly.

**Why, most likely.** You are in `enforce` mode without having measured `warn`
mode on your own traffic first. The product's own first recorded risk is that a
breaker which cuts in the wrong place gets removed, and then it catches nothing
at all — which is why `warn` is the default and a first-class code path rather
than a disabled one.

**What to do, in this order.**

1. **Go back to `warn`.** `--mode warn` overrides the file without editing it.
   Nothing is blocked; every decision is still computed, every trip report is
   still written, and every would-be trip is counted on stderr as `would_trip`.
   That is the whole purpose of the mode: measuring your false-positive rate
   before enforcement costs you anything.
2. **Read the reports.** `agentfuse report last` renders the most recent trip with
   its trigger code, its reason, the recent calls and the cost breakdown.
   `agentfuse report last --json` gives the stored document unwrapped, for a
   script.
3. **Identify the trigger code**, then act on it specifically:
   - `LOOP_EXACT_REPEAT` — the same tool, byte-identical arguments, *and* the
     answers agreeing. If the tool is genuinely idempotent and repetition is
     normal, mark it: `idempotent: true` on the matching rule doubles the
     exact-repeat threshold for it.
   - `LOOP_CYCLE` — an A→B→A→B rotation. Raise `cycle.max_period` or the window.
   - `LOOP_SEMANTIC` — raise `threshold`, raise `consecutive_windows`, raise
     `min_calls`, or set `semantic.enabled: false` for the rules where it is
     wrong. **Note that a window of 6 or more was measured to be unable to hold
     the false-positive line at any threshold**, so raising `window` is usually
     the wrong lever.
   - `BUDGET_*` — the limit is too tight, or you are trusting an estimate. Reach
     for `max_duration` and `max_calls` first: those are exact.
     `max_tokens_estimated` and `max_usd_estimated` are lower bounds on tool I/O
     only, useful as a tripwire and not as an invoice. See [Budgets](Budgets).
   - `POLICY_DENY` / `POLICY_WARN` / `POLICY_APPROVAL` — this is your own tool rule
     firing, not loop detection. `agentfuse validate` prints what the globs
     resolve to.
   - `BREAKER_OPEN` — the circuit is already open from an earlier trip, so this
     call was refused without being evaluated. It moves to `half_open` when
     `cooldown.duration` elapses (default `2m`); from `half_open` it closes after
     `cooldown.calls` successes without re-tripping (default `3`), and a human's
     denial there re-opens it. A human can also close it outright with
     `approve --session <id> --reset`.
4. **Per-rule overrides exist.** `loop_detection` can be overridden per tool rule,
   so one noisy tool does not force you to loosen the whole policy.

---

## `loop_detection.semantic.provider is local, but @tunedness/agentfuse-embeddings-local is not installed`

**Symptom, in `warn` mode** — a multi-line warning on stderr and the run
continues:

```
[agentfuse] loop_detection.semantic.provider is local, but @tunedness/agentfuse-embeddings-local is not installed.
  <the underlying import error>
  Install it with `npm install @tunedness/agentfuse-embeddings-local`, then `agentfuse models install` to fetch Xenova/all-MiniLM-L6-v2.
  Or set loop_detection.semantic.provider: none to run on the deterministic rules alone — exact repeats, error repeats and short cycles all work without any model.
  Continuing in warn mode with the deterministic loop rules only.
[agentfuse] {"event":"semantic_unavailable","mode":"warn"}
```

The deterministic tier runs **at full strength** — a test measures exactly that:
with the package absent, `exact_repeat` still trips on the third call.

**Symptom, in `enforce` mode** — a hard error before the first call, and **exit
4**:

```
agentfuse: loop_detection.semantic.provider is local, but @tunedness/agentfuse-embeddings-local is not installed
  <the underlying import error>
  Install it with `npm install @tunedness/agentfuse-embeddings-local`, then `agentfuse models install` to fetch Xenova/all-MiniLM-L6-v2.
  Or set loop_detection.semantic.provider: none to run on the deterministic rules alone — …
  This is fatal in `mode: enforce` on purpose: you asked AgentFuse to break the circuit using a detector that is not here. It is a warning in `mode: warn`.
```

**Why the two differ.** In `enforce` the operator has said "break the circuit on
my behalf". Starting anyway with one of the named detectors missing would be the
tool quietly deciding that a *subset* of the requested protection is close
enough. In `warn` nothing is being enforced yet, the run is an observation, and
refusing to start would cost you the whole session to protect you from a weaker
report.

**What to do — pick one.**

```sh
# Install the tier (see the size note below):
ONNXRUNTIME_NODE_INSTALL=skip npm install @tunedness/agentfuse-embeddings-local
agentfuse models install
```

…or turn the tier off deliberately, which silences both the warning and the hard
error:

```yaml
loop_detection:
  semantic:
    provider: none
```

**Two neighbouring variants, with different messages on purpose:**

- `@tunedness/agentfuse-embeddings-local is installed but does not export createEmbeddingProvider`
  — a **version mismatch**, not a missing install. "Install it" and "upgrade it"
  are different instructions, so they get different text. Fix:
  `npm install @tunedness/agentfuse-embeddings-local@latest @tunedness/agentfuse@latest`.
- `loop_detection.semantic.provider is openai, and this build has no backend for it`
  — `openai` is in the schema because API embedding remains an option, but no
  backend for it ships in v0.1.0. Set the provider to `local` or `none`.

---

## No policy file found

**Symptom** — exit **2**:

```
agentfuse: no fusepolicy.yaml found in /some/dir or any parent directory
  Run `agentfuse init` to write a starter policy (it defaults to mode: warn).
  Or name one explicitly with --policy <path>.
```

**Why.** The search order is four rungs, and **the first two are hard stops** — if
they name a file that does not exist, that is an error and the search never falls
through:

1. **`--policy <path>`**. A non-existent path errors:
   `the policy file --policy names does not exist: <path>`. Silently applying a
   different policy than the one the operator named is the worst possible
   outcome for a tool whose job is enforcing limits.
2. **`AGENTFUSE_POLICY`**, with the same strictness:
   `AGENTFUSE_POLICY names a file that does not exist: <path>`.
3. **An upward search** from the working directory to the filesystem root. In each
   directory, in this order: `fusepolicy.yaml` → `fusepolicy.yml` →
   `.agentfuse/fusepolicy.yaml` → `.agentfuse/fusepolicy.yml`. Upward, for the
   same reason as `tsconfig.json`: a repository's policy should apply to an agent
   started in any of its subdirectories. It does **not** stop at a `.git`
   boundary, so you can keep a personal default in your home directory.
4. Nothing found → the error above.

**The usual cause is an MCP client.** A client launches servers in a working
directory you did not choose — frequently `/` — so **the upward search cannot be
relied on there.** Name the policy explicitly, in `args` or in `env`:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@tunedness/agentfuse", "wrap", "--name", "filesystem",
               "--policy", "/absolute/path/to/fusepolicy.yaml",
               "--", "npx", "-y", "@modelcontextprotocol/server-filesystem", "/srv"]
    }
  }
}
```

Both explicit channels exist because an MCP client can set `args` and `env` but
usually cannot set a working directory — sometimes `AGENTFUSE_POLICY` is the only
channel available.

**To see which rung answered**, the resolved absolute path is always printed:

```
[agentfuse] {"event":"policy_loaded","path":"/abs/path/fusepolicy.yaml","origin":"flag","mode":"warn","sha256":"3f2a…","reportDir":"…","tokenizer":"…"}
```

and `agentfuse validate` prints a `found via` line in words — "the --policy flag",
"the AGENTFUSE_POLICY environment variable", or "a search upwards from the working
directory".

---

## A policy that fails validation

**Symptom** — exit **3**, with the file, the line, the column and the key named:

```
agentfuse: /abs/path/fusepolicy.yaml is not a valid FusePolicy
  /abs/path/fusepolicy.yaml:14:3  budgets.max_cals: unrecognized key — this setting does not exist
  /abs/path/fusepolicy.yaml:22:14  loop_detection.semantic.threshold: Too big: expected number to be <=1
  The published JSON Schema is at https://schemas.tunedness.com/agentfuse/fusepolicy.v1.schema.json — adding the `# yaml-language-server: $schema=` line to the file makes an editor catch this before AgentFuse does.
```

The closing hint is worth acting on: `agentfuse init` writes that `$schema` line
on the first line of the starter file for exactly this reason.

**Why.** The schema is Zod `strict`, so **a misspelled key is a load-time error
rather than a silently ignored setting.** That is deliberate: a policy where
`max_cals` was quietly dropped is a policy that does not do what its author
believes.

For an unrecognized key the line number points at **the offending key**, not at
the object containing it — Zod reports unrecognized keys against the parent path,
and pointing a line number at the parent object would be worse than no line
number at all.

**What to do.**

```sh
agentfuse validate                     # names every problem, with lines
agentfuse validate --policy ./p.yaml   # a specific file
```

`validate` does two separate jobs and it is worth using it for the second one
even when nothing is wrong: it says what is **broken**, and it says what the
policy **resolves to** — every budget with `exact` or `estimated` marked against
it, every rule's effective glob and action, the resolved report directory, and
the tokenizer in use. A `--mode` override is applied before it prints.

**Malformed YAML** gets a different headline — `<file> is not valid YAML` — with
positions computed from the same line counter, plus the reminder that YAML is
indentation-sensitive. Two YAML hazards are handled explicitly: an unresolved
`*alias`, and an alias-expansion bomb stopped by `maxAliasCount` — both are caught
rather than showing you AgentFuse's internal stack.

Three neighbouring headlines, same exit code: `cannot read the policy file <path>`
(permissions), `<path> is empty` (a minimal policy is one line, `version: 1`), and
`<path> is not a FusePolicy document` (the top level is a list or a scalar rather
than a mapping).

---

## An approval that never arrives

**Symptom.** A `require_approval` rule fires and nothing happens, or the call is
denied after `approvals.timeout` (default 120 s) with `APPROVAL_TIMEOUT` reaching
the agent.

Work through these.

**1. Are you in `enforce`?** The engine resolves approvals **only** in
`mode: enforce`. `warn` mode never asks anybody — it computes the decision,
records it, and forwards.

**2. Did you pass `--quiet`?** `--quiet` does **not** silence the prompt, by
design: a prompt is not chatter, it is the policy's own question, and silencing it
would turn every `require_approval` into a two-minute hang followed by a denial
nobody can explain. The machine-readable `approval_pending` **event** does respect
`--quiet`, so the human line and the machine line stay separable. If you see
neither, the channel is not open — go to step 4.

**3. Look at the prompt.** It is on **stderr**, with the same `[agentfuse]`
prefix, and it carries the server, the tool, the **policy's own reason for
asking**, the trimmed arguments, the approval id, and the exact command to answer
it — including `--socket <path>` if this wrap is not on the default path:

```sh
agentfuse approve <approval id> --reason "checked the path by hand"
agentfuse deny    <approval id> --reason "not on prod"
```

`--reason` is **required** on both. Without it: `approve needs --reason`.

**4. Check whether the channel opened at all.** On startup, the wrap emits one of:

```
[agentfuse] {"event":"approval_socket_open","path":"…"}
[agentfuse] {"event":"approval_gateway","…"}
[agentfuse] {"event":"approval_gateway_off","…"}
[agentfuse] {"event":"approval_gateway_unavailable","…"}
[agentfuse] {"event":"approval_socket_bind_failed","path":"…","message":"…"}
[agentfuse] {"event":"approval_socket_unavailable","path":"…","why":"…"}
```

**A channel that cannot be opened warns loudly and keeps running** — it is not a
hard error. The reason is directional: with no channel, `require_approval`
resolves to a **denial**, which is stricter than asked for and never looser.
Refusing to start would take your MCP server down with it and leave the agent with
no fuse at all. (This is the one place the approval table deliberately parts
company with the embedding table, where `enforce` plus a missing package *is*
fatal.)

Also check that the policy actually configures a gateway. `enforce` with
`gateways: []` is **off, with a warning**.

**5. The socket path ladder.** Tried in this order:

| Rung | Path | Why |
| --- | --- | --- |
| 1 | `AGENTFUSE_APPROVAL_SOCKET` | An absolute path, taken as an instruction. Same reason as `AGENTFUSE_POLICY`: an MCP client can set `env` but usually cannot choose `$HOME` or the working directory. A relative value is refused: `AGENTFUSE_APPROVAL_SOCKET must be an absolute path, not <value>`. |
| 2 | `$XDG_RUNTIME_DIR/agentfuse/approvals.sock` | The correct place on Linux, and the reason the rung exists: a per-user tmpfs, mode 0700, **removed at logout**, so a socket left by a killed process cannot outlive the session. |
| 3 | `$HOME/.agentfuse/approvals.sock` | Everywhere else, macOS included, where `XDG_RUNTIME_DIR` is conventionally unset. |

**6. Permissions.** The socket is mode **0600** inside a directory that is mode
**0700**, and the directory is the real gate: a unix socket file is created with
the process umask, so there is a window between `bind` and `chmod`. A parent
directory nobody can traverse closes that window. On rung 3 the directory's mode
is **re-set on every start**, because `mkdir`'s mode argument is also subject to
umask and does nothing at all if the directory already exists — that is what
recovers the guarantee rung 2 gets from the operating system for free.

If the directory exists with looser permissions from some earlier state, fix it:
`chmod 700 ~/.agentfuse`.

**7. Path length.** Exit **2**:

```
agentfuse: the approval socket path is too long: /very/long/…/approvals.sock
  A unix socket path may be about 100 bytes; this one is 137.
  Set AGENTFUSE_APPROVAL_SOCKET to something shorter, for example /tmp/agentfuse.sock.
```

`sun_path` is 104 bytes on macOS and 108 on Linux, and the kernel does not
truncate — it refuses, with an `EINVAL` that says nothing about paths. Hence the
explicit check and the explicit message.

**8. Answering the wrong wrap.** If the id is not pending where you sent it:

```
no call is waiting for approval 01J…; nothing is pending here
no call is waiting for approval 01J…; 2 other prompt(s) are
```

The second form means you hit the right wrap with the wrong id; the first usually
means you hit the wrong wrap. See the next section.

**9. Racing the startup.** `this wrap is still starting up; try again in a moment`
means the socket is listening but the engine is not bound to it yet — the socket
deliberately listens before the engine exists, so a verdict arriving in that
window gets an honest answer rather than being dropped.

**10. If you configured a webhook.** The verdict directions are deliberately
different: a proper `approved`/`denied` is itself; no answer in time is
`timeout`, which `approvals.on_timeout` then interprets; and an **HTTP error, a
transport error, a redirect, or an oversized or malformed body all deny.** A
broken channel does **not** go through `on_timeout` — an operator setting
`on_timeout: allow` is saying "a slow human should not block my agent", not
"approve everything when the network breaks". Check that `secret_env` names a
variable that is actually set in the wrap's environment, and that your receiver
verifies the **raw** body, compares in constant time, and checks the age of the
**signed** timestamp (it is inside the body, not in a header, for exactly that
reason). `examples/approval-webhook.mjs` is a dependency-free receiver that gets
all three right, and a test runs it against the real signer.

**11. With two gateways configured**, the first definite answer wins and the
others are stopped; a late verdict is recorded as `approval_discarded` rather than
dropped, so "I approved it but it was denied" can be answered from the log. A
channel timing out does not end the request — the others keep their full window —
and only when *every* channel times out does the composite report `'timeout'`. A
channel that throws denies.

---

## A second `wrap` is running and approvals go to the wrong one

**Symptom.** Two wraps are up, and `agentfuse approve <id>` answers "nothing is
pending here", or reaches the wrong session.

**Why.** **A second wrap never steals the first one's socket.** If the known path
answers, there is a live process there waiting for verdicts. So the newcomer binds
a fallback path — `approvals-<pid>.sock` beside the preferred one — and **prints
that path in its own prompts** as `--socket <path>`. Both wraps stay answerable.

**What to do.** Read the prompt. It tells you the socket to use:

```sh
agentfuse approve 01J… --reason "…" --socket ~/.agentfuse/approvals-48213.sock
```

Or give each wrap an explicit path up front with `AGENTFUSE_APPROVAL_SOCKET`,
which is the tidier arrangement when you run several deliberately.

**A related note:** `agentfuse serve` also opens the socket when its policy asks
for approvals, even though it never asks for one (`serve` does not forward tool
calls in v0.1.0). It is harmless — no wrap's socket is stolen — but a long-running
`serve` may be holding the preferred path, which is why a later `wrap` takes a
fallback.

**A stale socket** — left by a process that died without closing — is detected by
**connecting to it**, and only then removed, because that is the ordinary state
after a crash and forcing the user to run `rm` would be the wrong answer. Two
things are never unlinked: a path that is not a socket, and a socket owned by
another user. "There is something in my way" reads safely as "it is somebody
else's", not as "clean it up". And a probe that proves nothing — neither
connecting nor being refused — counts the socket as **live**: "I could not prove
it was dead" is not a licence to delete.

---

## `--reset` did not do what I expected

**Symptom.** You ran `agentfuse approve --session <id> --reset --reason "…"`,
and either it reports something unexpected, or the breaker behaves differently
from what you assumed.

**What it actually does.** It closes the breaker **all the way to `closed`**, and
it says so:

```
Reset the breaker for session 01J…
The breaker is now closed.
```

**Why `closed` and not `half_open`.** The two other routes into `half_open` have
something in common: **in both, nobody looked.** One is an instruction the policy
gave in advance (`on_trip: require_approval`); the other is a cooldown counter
expiring. A `--reset` typed by hand is a different signal — a person read the trip
report and overruled it — and waking that person again for the next three calls
adds friction, not information.

**What it does not do.**

- **It does not reset the budget counters.** A budget is a cumulative fact. If you
  reset a breaker that tripped on `BUDGET_CALLS`, the next call trips again
  immediately.
- **It does not grant unlimited licence.** If the loop is genuinely still running,
  the deterministic tier trips again within three calls. A mistaken `--reset`
  costs three calls.

**Other things `--reset` can tell you.**

- `this wrap has no session 01J…` — the session id does not exist in *this* wrap.
  The existence check runs before anything is reset, and the phase is returned
  afterwards, precisely so you can tell "no such session here" from "closed it".
  Get the id from a `session_start` line or from the trip report.
- `agentfuse deny --reset` is **rejected as an unknown flag**. Resetting a breaker
  is an act of permission — it says "carry on" — so it lives on `approve` only
  rather than quietly meaning something on `deny`.
- In a `half_open` circuit, a human's **denial re-opens** the breaker. The spec
  said only "re-trip"; a person saying no is at least as strong a signal.

---

## Reports are not where I expected them

**Symptom.** `agentfuse report list` is empty, or the reports are in a directory
you did not choose.

**1. `report.dir` resolves against the policy file, not the process working
directory.** With `report.dir: .agentfuse/reports`, the reports land next to the
policy that asked for them. This is deliberate and it is the same reasoning as
naming the policy explicitly: an MCP client launches `agentfuse wrap` in a
directory the user did not choose, so relative paths anchored to the cwd would put
reports somewhere nobody looks.

**2. Check where it resolved to.** Both of these print it:

```
[agentfuse] {"event":"policy_loaded", …,"reportDir":"/abs/path/.agentfuse/reports"}
```

```sh
agentfuse validate            # prints the resolved report directory
agentfuse report --dir <path> # read a specific directory, no policy needed
```

**3. Writing failed.** A report write **never** takes a tool call down. If it
fails you get a diagnostic and nothing else:

```
[agentfuse] {"event":"report_write_failed","message":"EACCES: permission denied, …"}
```

Usually permissions, a read-only filesystem, or a path that does not exist and
cannot be created.

**4. Nothing tripped, so nothing was written.** In `warn` mode reports *are*
written for would-be trips, so an empty directory after a loopy run means no
decision reached a trip at all — go to
[Nothing ever trips](#nothing-ever-trips).

**5. One narrow case writes a report without a block:** a call that was put to a
human and **approved** writes one too, because a report is an audit artefact and
"why was this call allowed" is exactly what an audit asks. A rule-level
`require_approval` that never trips the breaker still writes nothing, and in
`warn` mode approvals are never resolved at all.

**6. An unreadable file does not break the listing.** `report list` shows that row
as `UNREADABLE` and carries on, rather than dropping the whole listing because of
one bad file.

Piping: `agentfuse report last` writes the rendered, box-drawn report to stdout
and nothing else, so `agentfuse report last > incident.txt` is clean.
`--json` gives the stored document exactly as core wrote it, unwrapped.

---

## The model download fails

All of these come from `@tunedness/agentfuse-embeddings-local`, and the download is written
as a **gate** rather than a convenience: the bytes on the other side are about to
be handed to a native inference runtime, so they are treated as hostile.

**Offline is refused before any socket is opened:**

```
AGENTFUSE_OFFLINE is set, so onnx/model_quantized.onnx was not downloaded.
Unset it to allow the download, or place a verified copy at <path>.
```

The message names both the variable and the path it wanted. `0` and the empty
string count as off; every other value counts as on. What this prevents is an
ambiguous failure — a thirty-second DNS timeout while you are working offline.

**An HTTP failure:**
`fetching <url> failed with HTTP 403 Forbidden` — or `returned no body`. Usual
causes: a proxy, a corporate TLS interceptor, or Hugging Face being unreachable.

**A truncated or oversized download:**

```
<url> delivered 12345 bytes, expected 22972370 — the download is truncated
<url> is larger than the pinned 22972370 bytes; aborted after 22972371
```

The pinned byte count is a **ceiling**, enforced mid-stream with an
`AbortController` rather than by reading everything and rejecting it afterwards —
so an endless body cannot fill your disk either.

**A digest mismatch:**

```
<url> has sha256 <actual>, expected <pinned>. The file was not installed.
This is either corruption in transit or a different artefact than the one this
build pins; either way it is not loaded.
```

There is **no "try it anyway" path.** The digest is checked **before** the
rename, so a mismatch deletes the temp file and nothing lands. The temp file
itself lives in the destination directory with a random suffix, which is what
makes the final `rename` atomic on the same filesystem and lets two concurrent
installers each write their own file and each rename a *complete* one into place.
A reader sees either nothing or a whole file.

**A corrupted cache, later.** Verification is a **precondition of loading**, not a
side effect of downloading, so a file that rotted after installation is caught by
the same check:

```
<path> has sha256 <actual>, expected <pinned>
<path> is 12345 bytes, expected 22972370 — the download is truncated or the file was modified
<path> is not in the cache
```

That is why **`agentfuse models install` is also a repair tool**: run it again and
only the bad file is re-fetched.

**An unknown model id** — usually a typo in the policy, which is why the message
lists what is known:

```
unknown embedding model "Xenova/all-MiniLM-L12-v2"; this build pins Xenova/all-MiniLM-L6-v2.
Models are pinned by revision and sha256 so the downloaded bytes can be verified
before they are loaded, which is why an arbitrary id cannot be accepted.
```

**A missing model at proxy startup.** `createEmbeddingProvider` deliberately does
**not** download: starting a proxy must not silently become a 23 MB download. You
get an error naming the command instead:

```
<path> is not in the cache. Run `agentfuse models install --model Xenova/all-MiniLM-L6-v2` to fetch it.
```

**Where the cache lives**, in order: an explicit `cacheDir` option →
`AGENTFUSE_CACHE_DIR` → `$XDG_CACHE_HOME/agentfuse` → `~/.cache/agentfuse`. Then
`models/<owner>--<model>/<revision>/<file>`. The empty string counts as unset, so
a shell with `export XDG_CACHE_HOME=` does not send the cache to `/agentfuse`. The
revision is a **directory level**, not part of the filename, so re-pinning a model
writes beside the old one rather than over it — bisecting, downgrading and two
checkouts on one machine all keep working.

Three files, about **23.7 MB** total: `onnx/model_quantized.onnx` (22,972,370 B),
`tokenizer.json` (711,661 B), `tokenizer_config.json` (366 B).

---

## `npm install` pulled down 236 MB I did not ask for

**Symptom.** Installing `@tunedness/agentfuse-embeddings-local` on **linux/x64** downloads
a large file from `nuget.org`, outside any npm cache, on every install.

**Why.** `onnxruntime-node`'s postinstall reads a per-platform manifest, and the
`linux/x64` entry asks for `cuda12`. Those binaries are deliberately absent from
the npm tarball, so the script fetches `Microsoft.ML.OnnxRuntime.Gpu.Linux` —
measured at **236,037,232 bytes** — for a GPU runtime **AgentFuse never loads.**

**What to do.** Skip it. It costs nothing at all:

```sh
ONNXRUNTIME_NODE_INSTALL=skip npm install @tunedness/agentfuse-embeddings-local
```

Nothing is given up, because `session.ts` already pins
`executionProviders: ['cpu']` — this is a background embedding queue on a
developer's machine, not a training rig. This repository's own CI, bench and
release workflows all set it workflow-wide.

The remaining cost is the one the decision record already accepted:
`onnxruntime-node` is **113.5 MB compressed and 292 MB unpacked**, because it
ships every platform's binaries in one tarball with no per-platform
`optionalDependencies` to narrow it down. That is the entire reason the embedding
runtime is an optional companion package rather than part of `npx @tunedness/agentfuse`.

---

## Added latency is higher than I expected

**Symptom.** You read "0.2 ms" somewhere and are measuring nearer 5 ms.

**Why.** Both numbers are real; they are different configurations. Added latency,
measured over 1000 warm calls per configuration with the first 200 discarded:

| configuration | p50 | p95 | p99 |
| --- | --- | --- | --- |
| in-memory · rules · telemetry off | 0.017 | 0.022 | 0.020 |
| in-memory · semantic · telemetry off | 0.013 | 0.007 | ~0 |
| stdio · rules · telemetry off | 0.072 | 0.134 | 0.315 |
| stdio · rules · telemetry on | 0.082 | 0.207 | 0.571 |
| stdio · semantic · telemetry off | 4.455 | 4.737 | 7.388 |
| **stdio · semantic · telemetry on** | **4.473** | **4.835** | **7.837** |

All in milliseconds. The budget is p95 < 50 ms; the worst case uses a fifth of
it.

**With the semantic tier on, through a real pipe, expect ~4.8 ms — and the reason
matters.** In memory the client calls faster than any model can keep up, the queue
sheds load, and the semantic tier is genuinely free. Over a pipe the calls are
slow enough for the queue to keep up, so the tier **actually runs** — and ONNX
competes with the proxy for the same process and the same cores. Measured: 300
calls, 300 batches. Under a steady arrival rate the worker is always idle when the
next call finishes, so it takes a batch of one and pays the model's fixed
per-call cost every time. The queue cannot wait for company because it
deliberately owns no timer. With ten times the budget unspent, that was left alone
rather than traded against detection coverage.

Telemetry's own contribution is **+0.089 ms** at p95 with the semantic tier on.

**If you need the lower number**, set `loop_detection.semantic.provider: none` and
run the deterministic rules — ~0.13 ms at p95 over a real pipe, and still 60 of
the benchmark's 87 catches.

**If something is *far* worse than 5 ms**, it is probably not AgentFuse. Check for
a `--request-timeout` you did not set (the SDK's default is 60 s, and `wrap` grew
`--request-timeout` because a tool that genuinely takes ten minutes and reports no
progress would otherwise be killed by a timeout the agent never asked for), and
check the session-open cost: opening the embedding session takes ~75 ms once,
including the sha256 of 23 MB and graph optimisation, and it is not on the hot
path.

---

## The collector is receiving nothing

**1. Telemetry is off by default, and off means nothing is constructed** — no
queue, no timer, no socket, and **no line on stderr**. The silence is deliberate:
writing a line every run about a feature nobody turned on is noise in the stream
where you are reading your own server's output.

```yaml
telemetry:
  enabled: true
  otlp_endpoint: http://localhost:4318
  service_name: agentfuse
```

**2. Check that it came up.** With telemetry on and the endpoint parseable, you
get a line naming the endpoint:

```
[agentfuse] {"event":"telemetry_enabled","endpoint":"http://localhost:4318", …}
```

If the endpoint does not parse, you get **a warning and the run continues**:

```
[agentfuse] telemetry.enabled is true but telemetry.otlp_endpoint (htp://bad) cannot be used: <reason>.
[agentfuse] {"event":"telemetry_unavailable","endpoint":"htp://bad"}
```

Taking your MCP server down over a telemetry typo would leave the agent with no
fuse — same reasoning as an approval channel that will not open.

**3. Check the paths.** Spans go to `<endpoint>/v1/traces`, events to
`<endpoint>/v1/logs`, as OTLP/HTTP **JSON** (not protobuf). If your collector only
speaks gRPC or only protobuf, nothing will land.

**4. Look for export failures.** A dead collector costs **one** diagnostic line —
the first failure of a streak, not one per batch — plus one on recovery, plus a
counter summary at shutdown:

```
[agentfuse] {"event":"telemetry_export_failed","signal":"traces","records":12,"message":"…","retryInMs":1000}
[agentfuse] {"event":"telemetry_export_recovered","after":4}
[agentfuse] {"event":"telemetry_stats", …}
```

**Failed batches are dropped and counted, never retried.** Retrying piles load onto
a collector that is already struggling, and the data is observational — the
decisions themselves are on stderr and in the trip reports. Queue limits: 1024
records per signal with the **oldest** dropped on overflow, batches of at most 128,
a 1000 ms flush interval on an unref'd timer, a 5000 ms POST timeout, and backoff
from 1000 ms doubling to 30 s.

**5. `--quiet` does not stop export.** `--quiet` is about a terminal; it is not an
instruction to stop recording what the circuit breaker did. A test asserts both
halves at once: under `--quiet`, stderr is completely empty *and* export still
flows.

**6. Check what you are looking for.** There are exactly four event types, all
under `tunedness.*`:

| Event | When |
| --- | --- |
| `tunedness.tool_call` | every forwarded `tools/call` (plus an `mcp.tools/call` span) |
| `tunedness.policy_decision` | every decision that is not a plain `allow` |
| `tunedness.budget_event` | crossing 50% / 80% / 100% of a budget |
| `tunedness.loop_detection` | a rule or the semantic tier firing, `warn`-mode `wouldTrip` included |

There is no fifth type and a test makes one impossible. **AgentFuse never emits
`security_event`** — that one belongs to McpGuard. Events go as **log records**
rather than span events, because budget and loop events can happen without a
forwarded call and there is not always a span to hang them on. If your collector
was written before the log data model gained `eventName`, note that the name is
written **twice**: in the `eventName` field and as an `event.name` attribute.

**7. Nothing is ever invented.** If the agent's request carries a `traceparent`,
AgentFuse's span is its child and the wrapped server's work hangs beneath. If it
does not, the span is the root of a new trace and **nothing is written to the
wire**; `tunedness.session_id` is then the correlation key, and every span and
event carries it. `budget_event` and `loop_detection` carry no trace id at all —
a budget crossing is a session's event, not a call's.

To see it work with no collector to install:

```sh
node examples/otlp-receiver.mjs
```

---

## `[agentfuse] {"event":"diagnostics_suppressed","dropped":N}`

**Symptom.** Diagnostic lines look incomplete, with a `diagnostics_suppressed`
line in the middle.

**Why.** AgentFuse's own diagnostics are rate-limited to 20 lines per second.
A breaker tripping on every call in a tight loop must not bury the wrapped
server's output under its own. The dropped count is **reported rather than
forgotten** — silently dropping diagnostics during the exact burst somebody is
investigating is how a log lies.

**What to do.** Nothing is lost that matters: the decisions themselves are in the
trip reports on disk, and in the telemetry if it is on. Read
`agentfuse report list` for the full picture.

---

## Exit codes

There is **no exit 1.**

| Code | Meaning | Usual cause |
| --- | --- | --- |
| **0** | Success | A wrap that ended because the agent disconnected (`stdin` closed), or because `SIGINT`/`SIGTERM` arrived — the signal is forwarded to the child by name first. Also every successful `init`, `validate`, `report`, `approve`, `deny`, `models install`, and any `--help` or `--version`. |
| **2** | Usage | An unknown command or flag (with a "did you mean" suggestion — the distance metric handles transpositions, so `--quite` suggests `--quiet`); `wrap` with no command after a bare `--`; a `--policy` or `AGENTFUSE_POLICY` path that does not exist; no policy found anywhere; `approve`/`deny` without `--reason`; an approval socket path over ~100 bytes; a non-absolute `AGENTFUSE_APPROVAL_SOCKET`. **Running `agentfuse` with no arguments also exits 2** — it prints usage, which is not a failure but is not a success either, and a script that ignores the code should not think it did something. A rejected verdict (`no call is waiting for approval …`) exits 2 too. |
| **3** | Invalid policy | The file exists and does not validate: a misspelled key, a value out of range, a bad duration, a rule with no `action`, malformed YAML, or an unreadable file. Every problem is printed with the file, the line, the column and the key. |
| **4** | A configured capability is not installed | `loop_detection.semantic.provider: local` in `mode: enforce` with `@tunedness/agentfuse-embeddings-local` absent, installed-but-too-old, or unable to load its model. Also `agentfuse models install` when the companion package is not there. In `mode: warn` the same condition is a warning and exit 0. |
| **70** | The wrapped server or the run failed | The wrapped server died under the wrap (the upstream connection closed), or the child never started at all (a spawn error before the connection). |

**On exit 70 and the child's own status.** The child's exit code is **not**
mirrored, and that is a recorded trade rather than an oversight: the installed
SDK's `StdioClientTransport` drops the code (`_process.on("close", (_code) => …)`)
and keeps `_process` private, and the proxy does not surface the `ChildProcess`.
The honest options were the four-row table above or reading a dependency's
private field — and the second would produce a **silently wrong** exit code after
an SDK upgrade. A `StdioWrapOptions.onChildExit` hook would close this; see
[Roadmap](Roadmap).

**Also worth knowing about exit 70:** when the child dies, the downstream
connection does not automatically die with it. `wrap` handles this explicitly and
exits, because otherwise the wrap would stay up and answer every subsequent
`tools/call` with an error — and an MCP client would see "a server that runs but
explodes on every call" rather than a dead server it can restart.

---

## Before opening an issue

Collect these. Together they answer almost every question a maintainer would ask
first.

**1. The versions.**

```sh
agentfuse --version
# agentfuse 0.1.0 (core 0.1.0, proxy 0.1.0)
```

Plus `node --version`, your platform and architecture, and — if the semantic tier
is involved — whether `@tunedness/agentfuse-embeddings-local` is installed and at what
version.

**2. The startup diagnostic lines.** Everything the wrap printed on stderr before
the first tool call, verbatim. The important ones:

- `policy_loaded` — the resolved absolute path, which rung found it (`origin`),
  the effective `mode`, the **first 12 characters of the policy sha256**, the
  resolved `reportDir`, and the tokenizer id
- `session_start` — the session id, the protocol era, the negotiated protocol
  version, the server alias and the upstream command
- one of `semantic_attached` / `semantic_off` / `semantic_unavailable`
- `approval_socket_open` or one of the `approval_gateway*` lines, if approvals are
  configured
- `telemetry_enabled` or `telemetry_unavailable`, if telemetry is configured

Do **not** run with `--quiet` when reproducing: under `--quiet` AgentFuse writes
nothing at all on stderr, which is exactly the output being asked for.

**3. The policy hash the report prints.** Every trip report carries it, and the
rendered footer shows the first 12 hex characters:

```
  policy sha256=3f2a9c1d4e5b  ·  trip=01JABC…  ·  agentfuse 0.1.0
```

The same 12 characters appear in the `policy_loaded` diagnostic; the full digest
is in the JSON at `policy.sha256` and in `agentfuse validate`'s
`policy sha256` line. Note that if you used `--mode`, the hash is the hash of the
**effective** policy and legitimately differs from the hash of the file on disk —
which is the intended behaviour, not a discrepancy.

**4. The report itself.**

```sh
agentfuse report last --json
```

Redact it if you need to — and if arguments are sensitive in general, set
`report.redact_args: true`, which makes the engine record fingerprints instead of
argument previews. (The approval prompt cannot redact: it is downstream of the
only component that sees raw arguments, and it prints what it was given.)

**5. The resolved policy**, which is more useful than the file:

```sh
agentfuse validate
```

**6. For a stream-corruption problem**, the raw bytes rather than a parsed
transcript, and the answer to: does the server work with AgentFuse removed from
the command line?

**7. For a detection problem**, whether the semantic tier was attached, what
`loop_detection` resolved to, and — if you changed `semantic.model` — that you did.
**Changing the model invalidates `threshold`:** 0.905 is a property of
`Xenova/all-MiniLM-L6-v2`'s int8 embedding space, not of loop detection in
general, and nothing stops you changing it but nothing carries the calibration
across either. Thresholds finer than ±0.002 are noise on this model, because it is
dynamically quantised and one text embedded alongside different neighbours comes
back slightly differently.
