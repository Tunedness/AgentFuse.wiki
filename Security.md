# Security

This page is written for somebody who has to sign off on running AgentFuse — or
on not running it. It is a tour of the threat model: what AgentFuse is trusted
with, what it refuses to trust, what each of its privilege boundaries actually
enforces, and where the limits are.

Two ground rules for reading it. First, **every claim below is traceable to code
in the repository**, and the file or symbol is named so you can check it rather
than believe it. Second, where something is best-effort, it says best-effort;
where something is untested or not implemented, it says that too. A security
page that overstates is worse than no security page, because it gets trusted.

> **v0.1.0 is prepared but not published to npm.** Nothing here has had the
> exposure that a released package gets. There has been no third-party security
> review, no penetration test and no fuzzing campaign. See
> [Installation](Installation) for how to run it today, and
> [Reporting a vulnerability](#11-reporting-a-vulnerability) below.

---

## 1. What AgentFuse is, and what it is not

AgentFuse is a **decision point**, not a content filter. It sits between an
agent and one of its MCP tool servers, sees every `tools/call`, and decides
whether that call happens: `allow`, `warn`, `deny` or `require_approval`. When
nothing trips, the request and the result pass through untouched.

**It never rewrites what a call says.** That is a deliberate architectural
boundary (ADR-004), and it is enforced by the shape of the one escape hatch.
`onDecision` — the single programmatic hook — receives `{ decision, call,
session }` and may return only `{ action?, reasons? }`:

```ts
// packages/core/src/engine.ts
export interface DecisionHookResult {
  action?: DecisionAction;   // may raise allow → deny, or lower it
  reasons?: Reason[];        // may append an explanation
}
```

The engine reads those two fields and nothing else, so an `args` field on a
hook's return value is ignored by construction. The call view handed to a hook
(`HookCallView.args`) is a **frozen deep copy** — `deepFreeze(structuredClone(…))` —
so mutating it in place is impossible too. A hook that throws is caught,
recorded on the `policy_decision` event as `hookError`, and treated as a no-op.

### What you should *not* expect this tool to protect you from

Read this list as the scope boundary, not as a list of things nobody handles —
most of it is McpGuard's job, and the two tools are designed to chain.

- **Prompt injection.** AgentFuse does not scan tool results for instructions
  aimed at the model. Malicious content in a result is forwarded unchanged.
- **Data exfiltration and PII leakage.** Arguments and results are not masked,
  redacted or inspected for sensitive data on the way through. `report.redact_args`
  affects what AgentFuse writes to *its own* reports (see
  [Data handling](#7-data-handling-what-stays-local-and-what-does-not)); it does
  nothing to the traffic.
- **Egress control.** AgentFuse does not restrict where a wrapped server
  connects, what hosts it reaches, or what it sends.
- **Rug-pulls / manifest tampering.** Tool definitions are not hashed or pinned.
  A server that changes what a tool does between sessions is invisible to
  AgentFuse. (It does validate the *hints* a server sends — see
  [§2](#2-the-trust-boundaries).)
- **A tamper-evident audit log.** Trip reports are ordinary JSON files in a
  directory. They are not hash-chained, not append-only and not protected
  against an attacker who can write to that directory.
- **Authentication or authorisation of the agent.** There is no identity model
  beyond "which session is this" ([Sessions and Identity](Sessions-and-Identity)),
  and that is a metering concept, not an access-control one.
- **A malicious wrapped server.** The server AgentFuse wraps runs as a child of
  AgentFuse with the same privileges and the same environment. See
  [§2](#2-the-trust-boundaries) — this is the sharpest edge on the page.

The division of labour with the sibling tool is clean and deliberate:

| | AgentFuse | McpGuard |
| --- | --- | --- |
| Decides **whether a call happens** | loops, budgets, per-tool policy, human approval | — |
| **Rewrites** content in flight | never | PII masking, injection strip |
| **Egress** and content control | out of scope | injection scanning, manifest pinning, audit log |

Keeping that line sharp is what lets the two sit in one pipeline without
fighting over ownership of the message, and the platform's shared telemetry
contract records the split: the umbrella decision record (Tunedness ADR-003)
reserves the `security_event` event type for McpGuard, and **AgentFuse never
emits it.** That is not a convention, it is a test —
`packages/cli/src/telemetry/event-types.test.ts` derives its assertions from the
four-name `EVENT_NAMES` table, checks there is exactly one place in the sink that
produces a log record and that its name comes from that table, and asserts that
the string `security_event` appears in no source file outside a comment. A fifth
event type breaks the build.

---

## 2. The trust boundaries

| AgentFuse is trusted with | Meaning |
| --- | --- |
| The full text of every tool call and result on the connection it wraps | It has to see them to fingerprint, tokenise and embed them. They stay in the process; see [§7](#7-data-handling-what-stays-local-and-what-does-not). |
| Blocking or releasing calls | A wrong decision either halts a working agent or lets a runaway one continue. |
| The approval channel | Whoever can write a verdict can release a call a policy stopped for a human. See [§3](#3-the-approval-socket) and [§4](#4-the-approval-webhook). |
| The webhook shared secret | Read from the environment, used for one HMAC, never logged. See [§4](#4-the-approval-webhook). |
| Spawning and inheriting a child process | `wrap` launches the server command you give it. |

| AgentFuse does not trust | How that shows up in the code |
| --- | --- |
| **The tool hints a server sends** | `annotations.trust_hints` defaults to `false`, and with it off no `tools/list` request is made at all. When it is on, hints are validated field by field rather than coerced: a `readOnlyHint: "yes"` is dropped, a tool entry with no usable name is ignored (`packages/cli/src/annotations.ts`). An absent hint makes AgentFuse **stricter**, never looser — the only thing a hint does is *double* the exact-repeat threshold for a tool the server calls idempotent, so a hint that has not arrived yet means the tighter threshold. |
| **Frames arriving on the approval socket** | Totally validated, never cast. See [§3](#3-the-approval-socket). |
| **The approval webhook's response** | Size-capped while reading, validated field by field, redirects refused. See [§4](#4-the-approval-webhook). |
| **The bytes of a downloaded model** | Pinned revision, sha256 and exact byte count, verified before the runtime sees them. See [§6](#6-the-model-download-as-a-supply-chain-surface). |
| **Free text written by a human or a webhook** | Sanitised and capped before it reaches a report, a terminal or a model. See [§8](#8-untrusted-text-reaching-a-model-or-a-terminal). |
| **A policy file's own claims about secrets** | The schema accepts only the *name* of an environment variable, never a secret value. See [§4](#4-the-approval-webhook). |

### The wrapped server is inside the boundary, not outside it

This deserves stating plainly because nothing in the tool warns about it.
`agentfuse wrap -- <command>` spawns that command as a child process with
**the full inherited environment** — `env: context.env` in
`packages/cli/src/commands/wrap.ts`, which `wrapStdioServer` passes straight to
`StdioClientTransport`; the fallback when no env is supplied
(`inheritedEnvironment()` in `packages/proxy/src/stdio-wrap.ts`) copies every
defined variable of `process.env`. There is no allowlist and no filtering.

Consequences an auditor should price in:

- Whatever `approvals.webhook.secret_env` names is in the child's environment,
  and so is `AGENTFUSE_APPROVAL_SOCKET` if you set it.
- The child runs as the same user, so the approval socket's `0600` mode and its
  `0700` directory give no protection against it at all — those permissions
  keep *other users* out, and the wrapped server is not another user.
- The child's stderr is the parent's file descriptor (`stderr: 'inherit'`),
  which is deliberate — those bytes never pass through AgentFuse and cannot be
  mangled by it — but it also means the child shares the stream the approval
  prompt is written to.

**So AgentFuse is not a sandbox for the server it wraps.** It is a policy gate
in front of that server for the benefit of the agent. If the server itself is
untrusted, the isolation has to come from somewhere else — a container, a
separate user, a filtered environment — and `wrap` does not provide it.

### `--hook` loads code you supply

`--hook ./hook.mjs` imports an ES module by absolute `file://` URL and calls its
default export (or a named `onDecision`) on every decision, in AgentFuse's own
process (`packages/cli/src/hook.ts`). It is ordinary `import()`: no sandbox, no
capability restriction. Treat a hook path as executable code in your policy
pipeline, and review it as such. The narrow return type in
[§1](#1-what-agentfuse-is-and-what-it-is-not) limits what a hook can do *to a
decision*; it does not limit what the module can do to the machine.

---

## 3. The approval socket

When a policy rule's action is `require_approval` and the mode is `enforce`, a
`tools/call` is suspended inside the wrap process until a human answers. The
human is somewhere else — another terminal — so there is a channel, and
**whoever can write a frame on that channel can release a call a policy
stopped.** That makes it a privilege boundary, and it is built as one.

### Why a unix socket

A file would need polling and would leave verdicts lying on disk. A TCP port is
reachable by anything on the machine — including anything that can make a
browser issue a request — for a channel whose entire purpose is to unblock a
tool call. A signal carries no payload. A unix socket is
filesystem-permissioned, needs no port allocation, and cannot be reached from a
page the user happens to have open (`packages/cli/src/approvals/protocol.ts`).

### Where it lives, and why `XDG_RUNTIME_DIR` comes first

`resolveApprovalSocketPath` tries three rules in order, each one tested:

1. **`AGENTFUSE_APPROVAL_SOCKET`** — an absolute path, taken as an instruction.
   A relative value is a usage error, because it would otherwise resolve against
   whatever directory an MCP client happened to launch AgentFuse in. This exists
   because an MCP client's server configuration can set `env` but usually cannot
   choose `$HOME` or the working directory.
2. **`$XDG_RUNTIME_DIR/agentfuse/approvals.sock`** — the correct location on
   Linux, and the reason this rung exists. That directory is a per-user tmpfs,
   mode `0700`, owned by the user, and **removed at logout** — so a socket left
   behind by a killed process cannot outlive the login session. `$HOME` offers
   none of that, and may be NFS, where unix sockets range from unreliable to
   unsupported.
3. **`$HOME/.agentfuse/approvals.sock`** — everywhere else, macOS included,
   where `XDG_RUNTIME_DIR` is conventionally unset. Here the `0700` directory is
   created and re-checked by AgentFuse, which is what recovers by hand the
   guarantee rule 2 gets from the operating system.

The path length is checked against 100 bytes, because `sun_path` is 104 bytes on
macOS and 108 on Linux and the kernel **refuses rather than truncates** — the
resulting `EINVAL` says nothing about paths, so the check exists to produce an
error that names the limit and the variable that fixes it.

### The properties that are load-bearing

Each of these is in `packages/cli/src/approvals/socket.ts` and each has a test.

- **Mode `0600` inside a mode `0700` directory.** The directory is the real
  gate. A unix socket file is created with the process umask, so there is a
  window between `bind` and `chmod` during which the file itself is permissive;
  a parent directory nobody else may traverse closes that window. The directory
  mode is **set on every open** (`mkdirSync(dir, { recursive: true, mode: 0o700 })`
  followed by an explicit `chmodSync(dir, 0o700)`) rather than requested once,
  because `mkdir`'s mode argument is masked by the umask *and* does nothing at
  all when the directory already exists. The socket file itself is `chmod`ed to
  `0600` as soon as `bind` returns.
- **The directory must be owned by this user.** `ensureSocketDir` stats it and
  refuses to proceed if the owner uid differs — AgentFuse will not put a socket
  that releases tool calls inside a directory it does not own. On Windows, and
  wherever the platform has no usable uid, the check is skipped rather than
  faked; that is a reason not to *perform* the check, not a reason not to start.
- **Nothing is adopted that AgentFuse did not create.** `prepareSocketPath`
  `lstat`s the path: a path that exists and is **not a socket** is refused; a
  socket owned by **another uid** is refused and **never unlinked**. The safe
  reading of "there is something in my way" is "somebody else's", not "clean it
  up".
- **A stale socket is detected by connecting, and replaced.** A socket left by a
  process that died is the ordinary case after a crash, and refusing to work
  until the user runs `rm` would be the wrong answer to it. So liveness is
  decided by `probeSocket` — an actual `connect`, because the question is
  precisely "will a verdict written here reach anybody", and nothing else
  answers it. Only a socket that is this user's *and* answers nobody is
  unlinked.
- **An unprovable probe counts as live.** If the probe neither connects nor is
  refused within 250 ms, `probeSocket` returns `true`. "I could not prove this
  socket is dead" must not license deleting it.
- **A second wrap does not steal the first one's socket.** If the well-known
  path answers a connection, a live process is waiting for verdicts on it. The
  newcomer binds a per-pid sibling instead — `approvals-<pid>.sock`, from
  `suffix: String(process.pid)` in `packages/cli/src/runtime.ts` — and prints
  that path as `--socket <path>` in its own prompts, so both wraps stay
  answerable and neither is silently disconnected from the human it is waiting
  for.
- **Malformed frames are answered and dropped, never thrown.** `parseCommandFrame`
  is total validation rather than a cast: the frame must be JSON, an object, carry
  the exact protocol version `1`, and match one of two shapes with a
  string `reason`, a non-empty id of at most 128 characters and a verdict that is
  literally `"approved"` or `"denied"`. Anything else produces a reply explaining
  the problem and a closed connection. A handler that throws is caught, logged as
  `approval_socket_handler_failed`, and answered with a generic failure — the
  process this runs in is proxying an agent's tool calls, and a bad frame from a
  local client must cost that agent nothing.
- **Frames are capped.** `MAX_FRAME_BYTES` is 8 KiB, enforced on the buffered
  bytes *before* a newline arrives, so a local process cannot make the wrap grow
  without bound by sending a gigabyte with no newline in it. A `--reason` is
  additionally capped at 1024 characters by the protocol. (That cap and the
  500-character sanitiser cap in [§8](#8-untrusted-text-reaching-a-model-or-a-terminal)
  are different layers and both apply.)
- **Idle connections are dropped.** 5 seconds by default, then `destroy`, with
  an `approval_socket_idle` line. One command per connection, one reply, close —
  no session, no handshake, nothing to stream.
- **The listener is `unref`ed.** A wrap's lifetime is the agent's pipe, never a
  prompt nobody is going to answer.
- **Socket errors never reach the process.** Both the server and every
  connection get an error reporter, because an unhandled `error` on either would
  be a process-level throw in a process that is proxying tool calls.

### What the socket does not protect against

- **The same user.** Any process running as you can connect. That includes the
  wrapped server ([§2](#2-the-trust-boundaries)). Releasing a specific call also
  needs its approval id, which is a ULID printed on stderr — that is obscurity,
  not authorisation.
- **Frames are not authenticated.** There is no MAC or token on a socket frame;
  the filesystem permission *is* the authentication.

If a channel cannot be opened at all, AgentFuse warns loudly and keeps running,
and approvals then resolve to denials — stricter than asked for, never looser.
See [§5](#5-fail-open-versus-fail-closed).

---

## 4. The approval webhook

`approvals.gateways: [webhook]` POSTs the pending approval to an endpoint
instead of (or as well as) prompting on stderr.
`packages/cli/src/approvals/webhook-gateway.ts` is the whole of it.

### The signature

```
X-AgentFuse-Signature: v1=<hex>
```

where `<hex>` is `HMAC-SHA256(secret, exact request body bytes)`. The body is
serialised **once** and both signed and posted, rather than being rebuilt by the
receiver from parsed JSON — two JSON serialisers agree on meaning and not on
bytes.

**The timestamp is inside the signed body, not in a header.** The payload
carries a `timestamp` field (epoch milliseconds) alongside `v`, `type`,
`approvalId`, `sessionId`, `server`, `tool`, `argsPreview`, the reason codes and
messages, and `timeoutMs`. The reason this matters: a receiver that rejects
stale requests in order to stop replay needs the age it checks to be covered by
the MAC. If the timestamp lived in a header, an attacker could replay an old
body with a fresh header and the freshness check would prove nothing.

`packages/cli/src/approvals/webhook-gateway.ts` also exports `verifySignature`
for receivers to use, comparing with `timingSafeEqual` on equal-length buffers
(digests are fixed-length hex, so a length mismatch is a malformed header rather
than a near miss). [`examples/approval-webhook.mjs`](https://github.com/Tunedness/AgentFuse/blob/main/examples/approval-webhook.mjs)
is a dependency-free receiver, with the three things a receiver must get right
written at the top of it — verify the raw body, compare in constant time, check
the age of the *signed* timestamp — and a test runs it against the real signer.

### The secret comes from the environment, never from the policy

The schema accepts only `approvals.webhook.secret_env`, a non-empty string
naming an environment variable:

```yaml
approvals:
  gateways: [webhook]
  webhook:
    url: https://example.internal/agentfuse/approvals
    secret_env: AGENTFUSE_WEBHOOK_SECRET      # the NAME, never the value
```

There is no key in `FusePolicySchemaV1` that takes a secret value, so the schema
cannot be used to commit one. The reason is that `fusepolicy.yaml` is *meant* to
be committed, diffed and (per ADR-004) distributed by a control plane: a schema
that accepted the secret itself would be a schema that invites people to commit
it, and the first `git log -p` would publish it. If the named variable is unset
or empty, the channel does not open and the failure message names the variable
and how to export it.

A non-`https`, non-loopback URL earns a startup warning that says exactly what
is and is not exposed: the secret never leaves the machine — only the HMAC does —
but **the verdict comes back unauthenticated**, so anybody on the path can
approve a call.

### The response is untrusted input

It arrives from a network endpoint and it can release a tool call.

- **Size-capped while reading, not after.** `readCapped` pulls the body through
  a reader and cancels at `MAX_RESPONSE_BYTES` (64 KiB). `await response.text()`
  on an endpoint that streams for ever is an out-of-memory error whose trigger is
  the network.
- **Validated field by field.** `readAnswer` requires JSON, a non-array object,
  and a `verdict` that is exactly `"approved"` or `"denied"`. A `reason` is kept
  only if it is a string. Anything else is an error, and an error is a denial.
- **Redirects are refused outright** — `redirect: 'error'`. Following one would
  re-send the signed body to a host the operator never named, and hand the
  verdict to it.
- **Bounded by `approvals.timeout`.** A `setTimeout` at `request.timeoutMs`
  aborts the fetch; the timer is `unref`ed so it cannot keep the wrap alive. The
  engine's own `AbortSignal` (fired when the session ends or the breaker is
  reset) is chained in as well.

### The asymmetry that matters

| What happened | Verdict | Why |
| --- | --- | --- |
| A well-formed `approved` | `approved` | A human said yes. |
| A well-formed `denied` | `denied` | A human said no. |
| **No answer within the timeout** | `timeout` | The only case `approvals.on_timeout` gets to reinterpret. |
| HTTP error status | `denied` | Fail closed. |
| Transport error | `denied` | Fail closed. |
| Redirect | `denied` | Fail closed. |
| Oversized body | `denied` | Fail closed. |
| Malformed or unreadable body | `denied` | Fail closed. |
| The engine aborted (session ended) | `denied` | A dead session is not consent. |

The bottom rows are the point. **A broken channel is not routed through
`on_timeout`.** An operator who sets `on_timeout: allow` is saying "do not let a
slow human block my agent" — not "approve everything whenever the network
breaks". So an attacker who can break the network cannot convert that setting
into blanket consent. The same rule holds one layer up in the engine: a gateway
that *throws* yields `{ verdict: 'denied' }` with no reason attached, because
nobody gave one, and a verdict string the engine cannot read is also `'denied'`
(`approvalRecordOf` in `packages/core/src/engine.ts`).

### With two gateways configured

`gateways: [cli, webhook]` asks both at once and applies one rule
(`packages/cli/src/approvals/compose.ts`): the **first decisive answer wins**
and the other channel is stood down; **a timeout is not an answer**, so one
channel giving up does not shorten the other's window; and if every channel has
spoken and none was decisive, the composite denies when any of them *failed* and
reports `timeout` only when they all simply went quiet. Configuring two channels
means "either of these reaches somebody who can answer for me" — redundancy —
so requiring both to agree would make a silent channel refuse everything. The
composite can only ever shorten the window, never invent consent: every
`approved` it returns is traceable to exactly one channel that returned
`approved`, and a verdict that races in after the decision is recorded as
`approval_discarded` rather than silently dropped.

---

## 5. Fail-open versus fail-closed

Listed honestly, including the one setting that fails open.

| Situation | Direction | Detail |
| --- | --- | --- |
| `approvals.on_timeout: allow` | **FAIL OPEN** | An approval nobody answers inside `approvals.timeout` is forwarded as if approved. Marked **not recommended**, and AgentFuse prints a three-line warning every time a gateway is opened under it. It forwards the one call your policy singled out for a human, unattended, which is the opposite of what asking was for. |
| `approvals.on_timeout: deny` (default) | Fail closed | Unanswered approvals are denied and the breaker records a denial. |
| No gateway configured, but the policy asks for approval | Fail closed, with a warning | `approvals.gateways: []` under `enforce` warns that approvals will be denied without anybody being asked. |
| A configured approval channel cannot be opened | Fail closed, with a loud warning | The run **continues** and that channel's approvals resolve to denials. Refusing to start would take your MCP server down with it and leave the agent with no fuse at all; going quiet without saying so would be worse still. A multi-line warning names the channel and the underlying failure, plus an `approval_gateway_unavailable` diagnostic. Stricter than asked for, never looser. |
| An approval gateway throws mid-request | Fail closed | `denied`, with no reason attached. |
| No approval port supplied at all (embedding / SDK use) | Fail closed | The engine's default port is `DenyAllApprovalGateway`. With no gateway there is no way to obtain consent, and synthesising it would be the worst possible default. |
| `semantic.provider: local` configured but the package is missing — `mode: enforce` | **Hard error** | Exit code **4**. You asked to be protected by something named in your policy; deciding on your behalf that a subset was close enough would be the wrong call. |
| Same, under `mode: warn` | Warning, run proceeds | Nothing is being enforced yet, the run is an observation, and refusing to start would cost the whole session to protect you from a weaker report. The four deterministic rules keep working at full strength. |
| `semantic.provider: openai` | **Hard error** under `enforce`, warning under `warn` | The value is in the schema because API embedding remains an option, but **no backend for it ships in v0.1.0**. Saying so beats attaching nothing and letting a report imply it scored. |
| `semantic.enabled: false` or `provider: none` | Off, silently | Asking for it to be off and getting it off is not a degradation. |
| A bad or unreachable `telemetry.otlp_endpoint` | Warning, run continues | Checked at startup, not discovered on the first export. Nothing is exported; decisions are still on stderr and in the trip reports. **Telemetry decides nothing**, so taking an MCP server down over a telemetry misconfiguration would leave the agent with no fuse. Failed batches are dropped and counted, never retried. |
| `mode: warn` (the default) | Enforces nothing, by design | Every decision is computed and every report built and rendered to stderr — no report **files** are written in this mode — and the call is forwarded anyway with `wouldTrip: true`. This is the product's answer to its own first risk: a breaker that cuts in the wrong place gets removed, and then it catches nothing. |

One more semantic worth knowing because it reads like a fail-open and is not:
**`agentfuse approve --session <id> --reset` closes the breaker all the way to
`closed`**, not to `half_open` (ADR-009). The two other routes into `half_open`
are a standing policy instruction and a cooldown expiring — in both, nobody
looked. A `--reset` typed by hand means a person read the trip report and
overruled it. Budget counters are **not** reset, and if the loop is genuinely
still running the deterministic rules trip again within three calls, so a
mistaken `--reset` costs three calls rather than unlimited licence.

---

## 6. The model download as a supply-chain surface

The optional semantic tier runs a local ONNX model. Those bytes come off the
network and are handed to a native inference runtime, so
`packages/embeddings-local/src/{models,cache,download}.ts` is written as a gate
rather than as a download helper.

**Three things are pinned per file, as source constants** (`models.ts`):

| Pinned | Value for the one shipped model |
| --- | --- |
| Repository revision (a commit sha, not a branch) | `751bff37182d3f1213fa05d7196b954e230abad9` |
| `model_quantized.onnx` | sha256 `afdb6f1a…48bdb1`, exactly `22,972,370` bytes |
| `tokenizer.json` | sha256 `da0e7993…2c62a0`, exactly `711,661` bytes |
| `tokenizer_config.json` | sha256 `9261e7d7…172ab3`, exactly `366` bytes |

Hugging Face's `main` is a moving branch, so the URL carries the commit sha:
re-running the download a year from now fetches the artefact the digests were
taken from.

**The gate, in order** (`download.ts`):

1. **`AGENTFUSE_OFFLINE=1` is a wall, not a hint.** Checked before any socket is
   opened, with a message naming both the variable and the path it wanted. Any
   non-empty value other than `0` counts. The failure mode this prevents is the
   obscure one — a tool that "works offline" by hanging on a DNS lookup.
2. **The pinned byte count is the download's hard cap.** The body is streamed to
   disk, and a response that exceeds `file.bytes` is **aborted mid-stream**
   rather than buffered and then rejected. Nothing is held in memory.
3. **The temp file is in the destination directory** with a random suffix, so
   `rename` is atomic on the same filesystem and two processes downloading the
   same model concurrently each rename a complete file over the other. A reader
   sees either no file or a whole file — never the half-written one that a naive
   `createWriteStream(dest)` produces and that no digest check on *load* can
   distinguish from a bad network.
4. **Size and digest are checked before the rename**, i.e. **before the bytes
   can reach the runtime**. A short response is reported as truncated; a digest
   mismatch deletes the temp file and throws, naming both digests and saying
   plainly that the file was not installed. **There is no "try it anyway"
   path** — a graph whose bytes cannot be accounted for is exactly what the pin
   exists to keep out.
5. **Every failure cleans up.** The handle is closed and the temp file removed
   in the `catch`.

**Verification is a precondition of loading, not a side effect of downloading.**
`verifyFile` in `cache.ts` re-checks size and then sha256 on every load, so a
cache corrupted *later* — a bad disk, a half-written copy, an editor that
"fixed" the line endings — is caught by the same check, and `agentfuse models
install` doubles as a repair tool that re-fetches only the bad file.

**An unknown model id is refused.** `modelSpec(id)` throws for anything not in
`KNOWN_MODELS`, naming what is pinned and why: "verify, unless we happen to have
no digest for it" is not a gate. The cache layout also turns the `/` of a
Hugging Face id into `--`, so an id can never escape the cache root by
containing `..` — a second lock on a door that is already shut, since only
pinned ids reach that code.

**Practical consequence, stated because the schema does not make it obvious:**
`KNOWN_MODELS` has exactly **one** entry today (`Xenova/all-MiniLM-L6-v2`,
int8). So although `loop_detection.semantic.model` is a free-form string in the
policy schema, in practice it cannot be pointed anywhere else without adding a
pin to `models.ts` and rebuilding. And a different model would invalidate the
calibrated `threshold` anyway — see [Loop-Detection](Loop-Detection).

**Cache location** honours `AGENTFUSE_CACHE_DIR`, then `XDG_CACHE_HOME`, then
`~/.cache/agentfuse`, laid out as
`<root>/models/<owner>--<model>/<revision>/<file>`. The revision is a path
segment so re-pinning writes *beside* the old copy instead of over it.

One thing this section does **not** claim: the pinned digests protect against a
substituted or corrupted artefact, not against the upstream artefact having been
malicious at the moment it was pinned. Pinning is reproducibility plus integrity,
not provenance.

---

## 7. Data handling: what stays local, and what does not

### What stays on the machine

- **Tool arguments and results.** They are fingerprinted, normalised, tokenised
  and embedded inside the process. In `wrap` mode the wrapped server is a child
  process over stdio, so a call's payload travels only between the agent, the
  proxy and that child.
- **Embeddings are computed locally.** The semantic tier runs ONNX in-process,
  pinned to `executionProviders: ['cpu']`. Nothing is sent to an embedding API,
  and the only API-backed provider named in the schema (`openai`) has **no
  backend in v0.1.0** and is refused ([§5](#5-fail-open-versus-fail-closed)).
- **No tool payload is sent anywhere by default.** Telemetry is off by default;
  when on, it carries no arguments and no results ([below](#what-telemetry-exports-and-what-it-deliberately-does-not)).
  Model downloads are outbound GETs to `huggingface.co` for pinned files and
  carry nothing of yours.

The one configured exception is the approval webhook, and it is worth calling
out: when `approvals.gateways` includes `webhook`, the POST body contains an
`argsPreview` — a truncated preview of the blocked call's arguments — to the
URL you named. If those arguments are sensitive, see `report.redact_args` below,
which changes what the preview *is*.

### What a trip report contains

Built by `packages/core/src/report/trip-report.ts`; written by the CLI. It
carries the report version and kind, a trip id, the `sessionId`, the timestamp,
the mode, the trigger (code, message and evidence), the budget totals with
ADR-007's lower-bound note as plain text, the loop detail, the human's approval
record when there was one, and the last `report.recent_calls` calls (default 20)
including the one that tripped. Each reported call carries its id, `server__tool`
key, fingerprint, error flag, masked error signature, duration, start time and
an `argsPreview`.

**Results are never in the report.** There is no field for a tool's output —
only `isError` and a normalised `errorSignature` with volatile parts (temp
paths, hex ids) masked. So a report leaks arguments, not answers.

**`report.redact_args: true`** (default `false`) replaces every `argsPreview`
with the call's **fingerprint** rather than dropping it. That is the deliberate
design: a reader can still tell two calls apart and still see a repeat, without
any argument value leaving the process. The same substitution happens *upstream*
of every consumer, in the engine — so it also applies to the approval prompt
written on stderr and to the `argsPreview` in the webhook body, because the
engine is the only place that has seen the raw arguments. Nothing downstream
redacts, and nothing downstream can un-redact. Use it when arguments carry
secrets, paths or personal data; the cost is that a report tells you *that* the
agent repeated itself and not *what* it said.

Reports land in `report.dir` (default `.agentfuse/reports`, resolved against the
policy file). They are plain files with ordinary filesystem permissions — see
the "not a tamper-evident audit log" note in
[§1](#what-you-should-not-expect-this-tool-to-protect-you-from).

### What telemetry exports, and what it deliberately does not

Off by default, and off means nothing is constructed. When on, exactly four
event types go to OTLP/HTTP as JSON, plus one span per forwarded call, all under
the `tunedness.*` attribute namespace. The attribute lists in
`packages/cli/src/telemetry/sink.ts` are the complete surface. In summary:

- `tunedness.tool_call` — session id, call id, tool name, server name, error
  flag, duration, estimated tokens, masked error signature.
- `tunedness.policy_decision` — session id, call id, action, mode,
  `would_trip`, the matched rule, the decision codes, a hook-error flag, and —
  when a human was asked — `approval.verdict`, `approval.source` and
  `approval.wait_ms`.
- `tunedness.budget_event` — session id, dimension, ratio, value, limit, action.
- `tunedness.loop_detection` — session id, code, window score, threshold,
  enforced flag, and the ids of the calls in the window.

What is **not** on the wire, deliberately:

- **No tool arguments, and no tool results.** No attribute carries either.
- **The human's approval reason is not exported.** Exactly three fields of the
  approval diagnostics are copied by name — verdict, source and the timestamps
  that produce `wait_ms`. There is no reason to send a person's free-form prose
  to a collector, so it is not sent. A test feeds the sink a fabricated `secret`
  field, a socket path and a `reason` containing a secret, and asserts that none
  of them appear in the encoded export.
- **The webhook secret cannot appear in any event**, because no diagnostic
  carries it in the first place: the `approval_gateway` line records
  `secretEnv` — the variable's *name* — and nothing reads the secret except the
  HMAC.
- **`security_event` is never emitted** ([§1](#1-what-agentfuse-is-and-what-it-is-not)).
- **No `traceparent` is invented.** If the agent's request carries one, our span
  is its child; if not, our span is the root of a new trace and nothing is
  written back to the wire. The sampling flag is propagated but not *applied* —
  this telemetry is the record of what a circuit breaker allowed and refused,
  and letting somebody else's head sampler drop a blocked call would punch a
  hole in the audit trail.

[Telemetry](Telemetry) has the full attribute tables. Note that the decision
itself is always on stderr and in the trip reports, so nothing security-relevant
depends on the collector being reachable.

---

## 8. Untrusted text reaching a model or a terminal

An approval reason is free-form text with a long journey: a person types it into
a terminal, it crosses a unix socket or arrives in an HTTP response, and it ends
up in a JSON report file, rendered inside a fixed-width table on **somebody
else's** terminal, and — for denials — inside the text an agent reads. On the
webhook channel the author is not even the operator: it is a remote endpoint.
Untrusted is the only sane reading.

`sanitizeFreeText(value, limit)` in `packages/core/src/util/text.ts` is the one
place that handles it:

- **A non-string yields `undefined`**, so a gateway that answers with a number
  or an object cannot put it in a report.
- **C0 and C1 control characters, including newlines and tabs**, plus U+2028 and
  U+2029, become **spaces** rather than nothing — so two words never fuse into
  one. A newline would break the report's ruled table apart; `\r` overwrites the
  line a reader just saw; `\b` deletes it.
- **ANSI/VT escape sequences are removed whole** — CSI, OSC and the
  two-character escapes — and matched *before* the control-character pass,
  because removing only the `ESC` would leave `[31m` behind as literal text.
- **Lone surrogates are dropped**; paired ones, including every emoji, are
  untouched (`\p{Cs}` with the `u` flag matches only the unpaired).
- **Whitespace runs collapse to one space** and the ends are trimmed.
- **The length cap is applied last**, at `APPROVAL_REASON_LIMIT = 500`
  characters with a trailing ellipsis, so a string of escape sequences cannot
  spend the budget. An empty result becomes `undefined` — a record with no field
  says more than one with an empty field.

It runs in the engine, once, in `approvalRecordOf` — the single place the
port's two answer shapes (a bare verdict string, or `{ verdict, reason }`) meet.
It runs **again** in `packages/proxy/src/trip-result.ts` before the text reaches
a model, because `buildTripResult` is a public entry point that takes any
`Decision` a host hands it, and an escape sequence on its way into a model's
context is not a place to trust an upstream invariant. The function is
idempotent, so running it twice costs nothing.

### Why attribution matters in the refusal text

ADR-009 decided that a denial's reason **does** reach the agent, and that it is
attributed rather than stated bare:

```
A human denied this call. Reason given: we do not delete production data
```

The refusal text is a product surface whose job is to leave the agent able to
correct itself, and "a human denied this call, reason: we do not allow calls
that delete prod data" is measurably more useful than the sentence without the
reason. But what lands in the model's context is free-form prose written by a
person at a terminal — or by a remote endpoint. **Stated bare it reads as
another instruction in the tool result; introduced with "A human denied this
call. Reason given: …" it reads as a report of what a person said, which is what
it is.** That framing is the mitigation, and it is the reason the line exists in
that exact shape (`humanDenialLine`, snapshot-tested).

Two guards around it:

- **Denials only.** An approved call is forwarded and has no refusal text. A
  timeout is nobody's statement — attributing one to a human who never answered
  would be the one kind of lie this text must not tell. The guard is on the
  verdict rather than the trip code, so a gateway answering `denied` is always
  quoted whichever code the engine settled on.
- **The webhook channel is an injection surface, and the risk is priced.** A
  reason written by a compromised webhook does reach the model's context. But
  whoever controls the approval webhook can already **approve** arbitrary calls,
  which is far heavier. The marginal risk is in the channel, not in the text.

The same sanitised reason is recorded in the `approval_resolved` diagnostic, in
the decision, in the trip report, and in `agentfuse report` output — and is
**not** exported in telemetry ([§7](#what-telemetry-exports-and-what-it-deliberately-does-not)).

---

## 9. The `x-mcp-header` consideration

The MCP `2026-07-28` revision adds a JSON Schema extension keyword,
`x-mcp-header`, that a server may put on a property of a tool's input schema. A
conforming Streamable HTTP client then mirrors that argument's value into an
outgoing HTTP header when it calls the tool. The installed SDK
(`@modelcontextprotocol/server` and `…/client` 2.0.0) validates such
declarations: the property must be statically reachable through a chain of
`properties` keys, its type must be `string`, `integer` or `boolean`, the header
name must be a valid RFC 9110 token, and names must be case-insensitively
unique. A tool whose declaration fails that scan is excluded by conforming
clients.

**Why this is not a bypass of AgentFuse's own decision.** The value's source is
a tool *argument*. Arguments are what `tools/call` carries and what AgentFuse
gates on: the policy guard matches the rule glob and decides the action, and the
normalizer fingerprints and embeds the arguments exactly as it does any other.
There is no path by which a header-mirrored value reaches a server without the
argument that produced it having passed the gate first — so within AgentFuse's
own scope there is nothing to bypass.

**What this page does not claim.** AgentFuse has no code that recognises
`x-mcp-header` by name: it does not scan input schemas for the keyword, does not
report on it, and has no test exercising the mechanism. Nor does it need one
today — in `wrap` mode the downstream transport is stdio and the upstream is a
spawned child over stdio, so AgentFuse makes no outgoing HTTP request on which a
header could be mirrored, and `serve` forwards nothing (ADR-008). The mechanism
becomes live for AgentFuse only with the P1 HTTP gateway.

**And the header itself is out of scope regardless.** Which hosts a call reaches
and what leaves the machine in a header are host and egress concerns, and those
are McpGuard's job. This page says so rather than implying coverage AgentFuse
does not have.

---

## 10. What is not claimed

Collected in one place so it is not spread across nine sections:

- **No third-party security review, penetration test or fuzzing campaign.**
  v0.1.0 is prepared and unpublished.
- **Not a sandbox for the wrapped server.** It inherits AgentFuse's full
  environment and runs as the same user ([§2](#the-wrapped-server-is-inside-the-boundary-not-outside-it)).
- **The socket's protection is filesystem permissions, nothing more.** Same-user
  processes can connect; frames are not authenticated.
- **The bottom rung of HTTP session resolution is best-effort**, and a wrong
  session breaks enforcement in both directions —
  [Sessions and Identity](Sessions-and-Identity) is the page for that.
- **Trip reports are not tamper-evident.**
- **Budget figures ending in `_estimated` are lower bounds**, not invoices; the
  proxy cannot see the model's own tokens (ADR-007). [Budgets](Budgets).
- **Loop detection is measured at 87.0% recall at 0.0% false positives**, against
  a design target of ≥90%, which v0.1.0 deliberately does not meet.
  [Benchmarks](Benchmarks) and [Limitations](Limitations).
- **`serve` is not a guarded gateway.** It resolves session identity and
  forwards nothing.

---

## 11. Reporting a vulnerability

**There is no `SECURITY.md` in the repository yet** — not at the root, not under
`.github/`, not under `docs/` — so there is no published disclosure policy, no
named contact and no stated response window. That is a gap, not a decision.

Until one exists, report through the repository's issue tracker:

**https://github.com/Tunedness/AgentFuse/issues**

For anything you believe is genuinely exploitable, prefer GitHub's private
vulnerability reporting on that repository over a public issue if it is enabled,
and otherwise open an issue that describes the *shape* of the problem — the file
and the boundary — without a working exploit, and ask for a private channel.

When you report, the things that make a fix fast are: the affected package
(`@tunedness/agentfuse-core`, `@tunedness/agentfuse-proxy`, `@tunedness/agentfuse`, `@tunedness/agentfuse-embeddings-local`),
the mode (`wrap` or `serve`, `warn` or `enforce`), the relevant part of the
policy file with secrets removed, and the diagnostic lines from stderr.

See [Contributing](Contributing) for the verification gate every change has to
pass, and [Roadmap](Roadmap) for what is deliberately absent from this release.

---

## See also

- [Approvals](Approvals) — the operator-facing guide to the socket, the webhook and `--reset`
- [Sessions and Identity](Sessions-and-Identity) — how a session is decided, and what a wrong answer costs
- [Telemetry](Telemetry) — the four event types and their full attribute tables
- [Trip-Reports](Trip-Reports) — reading a report, and what the agent is told
- [Configuration](Configuration) — every key of `fusepolicy.yaml`, including `report.redact_args` and the `approvals` block
- [Installation](Installation) — the optional semantic tier, and every environment variable
- [Limitations](Limitations) — what detection misses and where the design is at its edge
- [Design-Decisions](Design-Decisions) — ADR-004, ADR-008 and ADR-009 in full
- [Architecture](Architecture) — the package boundaries that tests enforce
- [README](https://github.com/Tunedness/AgentFuse/blob/main/README.md) — the quickstart and feature tour
