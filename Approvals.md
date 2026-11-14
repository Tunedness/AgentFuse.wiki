# Approvals

Putting a person in the loop, on two channels, with a state machine behind them.

Approvals are resolved **only in `mode: enforce`**. Warn mode never asks
anybody: the engine resolves an approval only under `enforce`, and everything a
`require_approval` rule would have gated is forwarded and recorded as
`wouldTrip`. The
[README](https://github.com/Tunedness/AgentFuse/blob/main/README.md) has the
short version of the flow; this page is the full semantics, including the parts
that are easy to get wrong in a way that fails open.

## When a human gets asked

Four routes, and a policy can use all of them at once:

| Route | Configured as |
| --- | --- |
| A tool rule asks | `tools[].action: require_approval` |
| A budget is exhausted | `budgets.on_exceeded: require_approval` |
| A loop trips | `loop_detection.on_trip: require_approval` (globally, or overridden per rule) |
| The breaker is probing | `half_open` — **every** call needs an approval until the circuit closes |

Whether a policy can ever ask is decided at startup by reading those four
fields, not discovered at the first blocked call — because whether to open a
socket has to be settled before the engine exists.

**An `onDecision` hook deliberately does not count.** The engine resolves
approvals from the guards' action and hooks run afterwards, so a hook that
raises a call to `require_approval` never reaches a gateway. It is reported to
the agent as `POLICY_APPROVAL` and fails closed. That is frozen behaviour;
opening a socket for it would suggest otherwise.

## The flow, end to end

```mermaid
sequenceDiagram
    participant Agent
    participant Proxy as AgentFuse wrap
    participant Engine as FuseEngine
    participant Gateway as gateway(s)
    participant Human

    Agent->>Proxy: tools/call
    Proxy->>Engine: beforeCall
    Note over Engine: guards run → require_approval
    Engine->>Gateway: requestApproval(request, AbortSignal)
    par CLI channel
        Gateway-->>Human: prompt on stderr + approval_pending
        Human->>Gateway: agentfuse approve/deny <id> --reason "…"
    and Webhook channel
        Gateway->>Human: signed POST + approval_posted
        Human-->>Gateway: {"verdict":"…","reason":"…"}
    end
    Gateway-->>Engine: approved | denied | timeout (+ reason)
    Note over Engine: breaker moves · reason sanitised · report built
    alt approved
        Engine-->>Proxy: allow
        Proxy->>Agent: the server's real result
    else denied / timeout(deny)
        Engine-->>Proxy: deny
        Proxy->>Agent: isError result the model can read
    end
```

The gateway owns the clock. The engine passes `timeoutMs`, accepts `'timeout'`
as an answer, and supplies an `AbortSignal` that fires when the session ends or
the breaker is reset — it arms no timer of its own, because `@tunedness/agentfuse-core`'s
only source of time is an injected `Clock` and it starts nothing.

## Why the prompt is on stderr

In wrap mode this process has no terminal of its own. **stdout *is* the agent's
JSON-RPC stream**, and there is no tty to prompt on. So the question goes to
stderr, where the operator is already reading the wrapped server's output, with
the same `[agentfuse]` prefix as every other line so it is distinguishable from
the server's.

Here is a real one:

```
[agentfuse] note: approval needed — echo on fs
[agentfuse]   why: Policy requires human approval for fs__echo (echo touches paths we care about).
[agentfuse]   args: {"path":"/srv/projects/notes.md"}
[agentfuse]   session: 01M2MB32X3SVKKA778TPKANSV0   ·   expires in 60s
[agentfuse]   allow it:  agentfuse approve 01M2MB32X97YY7VP9S6W96Q6D0 --reason "why you said yes"
[agentfuse]   refuse it: agentfuse deny 01M2MB32X97YY7VP9S6W96Q6D0 --reason "why you said no"
[agentfuse] {"event":"approval_pending","approvalId":"01M2MB32X97YY7VP9S6W96Q6D0","sessionId":"01M2MB32X3SVKKA778TPKANSV0","server":"fs","tool":"echo","timeoutMs":60000,"socket":"/tmp/afd/approvals.sock"}
```

Everything needed to decide, without going to look anything up: which tool on
which server, **the policy's own reason for asking**, the trimmed arguments (the
engine caps the preview at 200 characters and the prompt clips at 240), the
session, how long is left, and the exact command to type. At most the three most
recent policy reasons are listed. When
the socket is not at the default path, `--socket <path>` is printed inside the
commands — without it the command would talk to a different wrap.

Arguments are not redacted at this layer and cannot be: the engine is the only
place that has seen the raw values, and when `report.redact_args` is on it hands
the gateway the call's fingerprint instead of a preview. The prompt prints
whatever arrived.

**`--quiet` does not silence the prompt.** `--quiet` exists to stop AgentFuse
being chatty in a terminal you are reading; a prompt is not chatter, it is the
policy's own question, written by the operator in their own policy file.
Silencing it turns every `require_approval` into a call that hangs for two
minutes and is then denied with no explanation anywhere, which is the worst
available outcome. The machine-readable `approval_pending` event *does* respect
`--quiet`, so the human line and the machine line are separable.

## The CLI channel

`approvals.gateways: [cli]` (the default). A unix socket, not a file, a TCP port
or a signal: a file would need polling and would leave verdicts lying about on
disk, a TCP port is reachable by anything on the machine — including anything
that can make a browser issue a request — for a channel whose entire purpose is
to *unblock a tool call*, and a signal carries no payload. A unix socket is
filesystem-permissioned and cannot be reached from a page the user happens to
have open.

### Where the socket lives

Three rules, in order:

1. **`AGENTFUSE_APPROVAL_SOCKET`** — an absolute path, taken as an instruction.
   It exists because an MCP client's server configuration can set `env` but
   usually cannot choose `$HOME` or the working directory; for some setups this
   is the only channel. A relative value is a usage error.
2. **`$XDG_RUNTIME_DIR/agentfuse/approvals.sock`**
3. **`$HOME/.agentfuse/approvals.sock`** — everywhere else, macOS included,
   where `XDG_RUNTIME_DIR` is conventionally unset. `%USERPROFILE%` stands in
   for `HOME` where there is no `HOME`.

**Why XDG comes before `$HOME`, and why that ordering is the security-relevant
one.** On Linux `$XDG_RUNTIME_DIR` is a per-user tmpfs, mode 0700, owned by the
user, and **removed at logout**. A socket left behind by a killed process
therefore cannot outlive the session. `$HOME` offers none of that, and it may be
on NFS, where unix sockets range from unreliable to unsupported. Rung 3 recovers
by hand what rung 2 gets from the operating system: the directory is created
mode 0700 and its mode is *set again on every open*, because `mkdir`'s mode
argument is masked by the umask and does nothing at all when the directory
already exists.

The path length is also checked, at 100 bytes. `sun_path` is 104 bytes on macOS
and 108 on Linux including the terminator, and the kernel does not truncate — it
refuses, with an `EINVAL` that says nothing about paths. The check exists so the
error names the limit and the variable that fixes it.

### The hygiene rules

Whoever can write a frame to this socket can release a call a policy decided
needed a human. Four properties are load-bearing, and each one is a test.

- **Mode 0600 inside a mode 0700 directory, re-chmod'd on every open.** The
  directory is the real gate. A unix socket file is created with the process
  umask, so there is a window between `bind` and `chmod`; a parent directory
  nobody else may traverse closes that window.
- **Nothing is adopted that AgentFuse did not create.** A path that exists and
  is not a socket is refused. A socket owned by another uid is **never**
  unlinked — the safe reading of "there is something in my way" is *somebody
  else's*, not "clean it up". (Where the platform has no uid, or `os.userInfo()`
  throws — a container running under a random `--user` — the ownership check is
  skipped. Being unable to *perform* the check is not a reason to refuse to
  start.)
- **A stale socket is detected by connecting to it**, and only then removed.
  Connecting is the only thing that answers the actual question, which is "will
  a verdict written here reach anybody". A pid file or a lock would not.
  **An unprovable probe counts as live:** a probe that neither connects nor is
  refused within 250 ms reports `true`, because "I could not prove this socket
  is dead" is not a licence to delete it.
- **A second wrap does not steal the first one's socket.** If the well-known
  path answers a connection, a live process is waiting for verdicts on it. The
  newcomer binds `approvals-<pid>.sock` beside it and prints that path in its own
  prompts, so both wraps stay answerable and neither is silently disconnected
  from the human it is waiting for.

### The wire

Newline-delimited JSON. One command per connection, one reply, close — no
session, no handshake, nothing to stream, because the client has exactly one
thing to say. Every frame carries `v: 1`, so a future AgentFuse can tell an old
client "your `agentfuse` is older than the wrap you are talking to" rather than
misreading its fields; the two processes are genuinely allowed to be different
versions, since one was launched by an MCP client months ago and the other was
just typed.

Two commands: a `verdict` (`approvalId`, `verdict: approved | denied`, `reason`)
and a `reset` (`sessionId`, `reason`). The reply carries `ok`, a one-line
`message` written for the person who typed the command, and — after a reset —
the resulting `phase`.

The bounds are all deliberate and all small:

| Bound | Value |
| --- | --- |
| Largest command frame buffered | 8 KiB |
| Longest `--reason` the listener accepts | 1024 characters |
| Longest id accepted | 128 characters (a ULID is 26) |
| Idle connection dropped after | 5 s |
| Client's wait for an answer | 5 s |
| Liveness probe | 250 ms |

**Malformed frames are answered and dropped, never thrown.** Not JSON, not an
object, an unknown `v`, an unknown command, a bad verdict, an over-long reason,
an oversized frame with no newline in it — each gets a `{ ok: false, message }`
reply and a closed connection. So does a handler that throws, which would be a
bug in AgentFuse rather than in the client. The reason is one sentence: this
process is proxying an agent's tool calls, and nothing a local client says to it
may cost that agent anything. The listener is also `unref`'d — a wrap is held
open by the agent's pipe, never by a prompt nobody is going to answer.

### Answering

```sh
agentfuse approve <approval id> --reason "checked the path by hand"
agentfuse deny    <approval id> --reason "not on prod"
agentfuse approve --session <id> --reset --reason "read the report, overruling it"
```

`--reset` lives on `approve` and not on `deny`: resetting a breaker is an act of
permission — it says "carry on" — so `agentfuse deny --reset` is rejected as an
unknown flag rather than quietly meaning something. Both commands write their
one line to stdout, because neither is in the proxy path, so a script can
capture the answer. See [CLI](CLI) for the flags.

## The webhook channel

`approvals.gateways: [webhook]`, plus a block naming the endpoint and the
*variable* that holds the secret:

```yaml
approvals:
  gateways: [webhook]
  webhook:
    url: https://example.internal/agentfuse/approvals
    secret_env: AGENTFUSE_WEBHOOK_SECRET
```

### The signature

`X-AgentFuse-Signature: v1=<hex>`, where `<hex>` is `HMAC-SHA256(secret, body)`
over **the exact bytes sent**. The body string is serialised once and both
signed and posted, rather than being rebuilt by the receiver from parsed JSON:
two JSON serialisers agree on meaning and not on bytes.

**The timestamp is inside the signed body**, as a `timestamp` field, not beside
it in a header. A receiver that rejects stale requests in order to stop a replay
needs the age it checks to be covered by the MAC — otherwise an attacker replays
an old body with a fresh header and the check proves nothing.

The posted body:

```json
{
  "v": 1,
  "type": "approval_request",
  "timestamp": 1758000000000,
  "approvalId": "01M2MB32X97YY7VP9S6W96Q6D0",
  "sessionId": "01M2MB32X3SVKKA778TPKANSV0",
  "server": "fs",
  "tool": "echo",
  "argsPreview": "{\"path\":\"/srv/projects/notes.md\"}",
  "reasons": [{ "code": "POLICY_APPROVAL", "message": "Policy requires human approval for fs__echo (…)." }],
  "timeoutMs": 60000
}
```

Only a reason's `code` and `message` travel; the `evidence` a guard assembled is
not needed to decide, and sending less is free. `argsPreview` is already reduced
to the call's fingerprint when `report.redact_args` is on.

### The secret comes from the environment, never from the policy

`fusepolicy.yaml` is meant to be committed, diffed and distributed. A schema
that accepted the secret itself would be a schema that invites people to commit
it, and the first `git log -p` would publish it. So the policy names
`secret_env` and the value is read from the process environment. A missing or
empty variable is not a crash — it is the "channel could not be opened" path
below, with hints naming the variable.

The secret appears in no diagnostic line, in no telemetry attribute, and nowhere
on the wire except inside the MAC. What *is* recorded is the variable's name.

### The response is untrusted input

It arrives from a network endpoint and it can release a tool call, so:

- the body is size-capped **while it is being read**, at 64 KiB, not after —
  `await response.text()` on an endpoint that streams for ever is an
  out-of-memory error whose trigger is the network;
- the shape is validated field by field, and anything that is not exactly
  `{"verdict":"approved"|"denied","reason":"…"}` is an error;
- **redirects are refused outright** (`redirect: 'error'`) — following one would
  re-send the signed body to a host the operator never named, and hand the
  verdict to it;
- the whole exchange is bounded by `approvals.timeout`.

And the failure directions are deliberate and not interchangeable:

| What happened | Verdict | Why |
| --- | --- | --- |
| a well-formed `approved` | `approved` | a human said yes |
| a well-formed `denied` | `denied` | a human said no |
| **no answer within the timeout** | `timeout` | `approvals.on_timeout` decides |
| HTTP error status | `denied` | fail closed |
| transport error | `denied` | fail closed |
| a redirect | `denied` | fail closed |
| body over 64 KiB, or malformed | `denied` | fail closed |

**Only "no answer in time" is a timeout.** A *broken* channel does not go
through `on_timeout` at all. An operator who sets `on_timeout: allow` is saying
"do not let a slow human block my agent"; they are not saying "approve
everything whenever the network breaks" — and an attacker who can break the
network must not be able to convert that setting into blanket consent.

A non-https, non-loopback URL earns a startup warning: the secret never leaves
the machine, only the HMAC does, but **the verdict comes back unauthenticated**,
so anybody on the path can approve a call.

### Writing a receiver

[`examples/approval-webhook.mjs`](https://github.com/Tunedness/AgentFuse/blob/main/examples/approval-webhook.mjs)
is a dependency-free receiver, and a test imports it and runs it against the
real signer — an example of a security-relevant protocol that is wrong is worse
than no example, and the ways of being wrong are invisible on reading. The three
mandatory behaviours are written at the top of it:

1. **Verify the signature over the raw body bytes, before parsing.**
   Re-serialising the parsed JSON and signing that is the classic way to get
   this wrong.
2. **Compare in constant time**, and reject a length mismatch before comparing —
   `timingSafeEqual` throws on unequal lengths.
3. **Check the age of the signed `timestamp`.** The example treats anything
   older than five minutes as a replay.

There is no response shape that fails open. Returning `denied` promptly is a
perfectly good implementation; returning nothing until a person answers is the
intended one, since AgentFuse holds the request open until
`approvals.timeout`.

## Timeouts

```yaml
approvals:
  timeout: 120s
  on_timeout: deny      # deny | allow — `allow` fails OPEN
```

`on_timeout: allow` **fails open**, and it earns a multi-line warning on every
start wherever a gateway is opened. It forwards the one call your policy singled
out for a human, unattended, which is the opposite of what asking was for. It is
the only setting in the file that makes an enforcement tool fail open, and a
tool whose job is enforcement should say so out loud every time it starts.

A timeout is nobody's approval. Even when the policy forwards the call, the
timeout **never** counts towards closing a half-open breaker.

One more distinction that matters: an **abort** — the session ended, or the
breaker was reset while a prompt was outstanding — resolves as `'denied'`, not
as `'timeout'`. `'timeout'` is routed through `on_timeout`, which an operator
may have set to `allow`, so answering a dead session with `'timeout'` could
forward a call nobody ever approved. `'denied'` cannot be misread — and because
a denial moves nothing when the breaker is not half-open, a reset that abandons
a prompt does not immediately re-open the circuit it just closed.

## Composing two channels

With both `cli` and `webhook` configured, the request goes to **every** channel
at once, and then:

1. **The first decisive answer wins.** `approved` and `denied` are decisive. The
   other channels are stood down immediately; a verdict that races in afterwards
   is recorded as `approval_discarded` rather than silently dropped, because "I
   approved that and it was refused" has to be answerable from the log. The
   winning channel is named in `approval_decided_by`, and its words travel with
   its verdict.
2. **A timeout is not an answer.** One channel giving up does not end the
   request; the others keep their full window. Only when *every* channel has
   timed out does the composite report `'timeout'` — the one verdict
   `on_timeout` is allowed to reinterpret.
3. **A channel that throws denies.** If nothing was decisive and at least one
   channel failed, the composite denies, and the failure is its own
   `approval_gateway_failed` line rather than a sentence in an audit record
   claiming a person said it.

**Why unanimity would be wrong.** Configuring two gateways means "either of
these channels reaches somebody who can answer for me" — redundancy is the only
thing two channels can usefully be. Requiring both to agree would bind every
approval to the slowest channel and make a quiet one refuse everything: an
operator who added a Slack webhook to a working terminal setup would find that
approvals had stopped working. The composite can therefore only ever *shorten*
the window, never invent consent — every `approved` it returns is traceable to
exactly one channel that returned `approved`. Strict disagreement is not even
reachable, because the first answer ends the request and aborts the other
channel's prompt.

`gateways: [cli, cli]` is deduplicated: honouring the typo would open two
listeners, the second on the fallback path, with no way to tell them apart in a
prompt.

## How approvals move the breaker

`half_open` is the interesting state, and in it **the human is the probe**.

```
         trip(halt)              cooldown.duration elapsed
 closed ────────────► open ───────────────────────────────► half_open
   ▲       trip(require_approval)                              │  │
   │ ────────────────────────────────────────────────────────► │  │
   │                                                           │  │
   └───────────── cooldown.calls consecutive approvals ────────┘  │
                                                                  │
           any re-trip, or a human denial, while half_open ───────┘
                             back to open
```

- Every call in `half_open` is raised to `require_approval`, with a
  `BREAKER_OPEN` reason carrying `approvedSinceHalfOpen` and `approvalsToClose`.
- **`cooldown.calls` consecutive approvals close the circuit** (default 3). On
  closing, the loop window is dropped — the history that tripped it would simply
  trip it again. Budget counters are not.
- **A human "no" in `half_open` sends the breaker straight to `open`.** A person
  saying no is at least as strong a signal as the rule tripping again.
- Any re-trip while probing also goes to `open`, whatever the policy would
  otherwise have done: a re-trip during a probe is the strongest available
  evidence that the agent has not recovered, and a policy that would only have
  asked for approval cannot downgrade an open circuit.

### `--reset` closes the circuit, all the way

`agentfuse approve --session <id> --reset --reason "…"` takes the breaker to
**`closed`**, not to `half_open`. The command says so in its own answer ("The
breaker is now closed."), because the two readings promise an operator different
things and leaving it ambiguous would be the worst option.

ADR-009's reasoning, which is worth having in full because it is what makes the
command safe to hand out:

> The other two routes into `half_open` share one property — **nobody looked**.
> One is a standing instruction the policy gave in advance; the other is a
> counter running out. A `--reset` typed by hand is a different signal
> altogether: a person read the trip report and overruled it. Waking that same
> person again for each of the next three calls adds friction, not information —
> they are the side that already knows.

The safety side is not empty:

- **Budget counters are not reset.** A budget is a cumulative fact about the
  session; see [Budgets](Budgets).
- If the loop is genuinely still running, the rule tier trips again within three
  calls.

So a mistaken `--reset` costs three calls, not unlimited licence. `half_open`
keeps its meaning on its own two entrances.

A reset against a session this wrap has never had is answered "this wrap has no
session `<id>`" rather than being congratulated: the existence of the session is
checked first and the resulting phase is reported, because otherwise a circuit
could stay open while somebody believed they had closed it. A reset arriving in
the microseconds before the engine is bound is answered "this wrap is still
starting up; try again in a moment".

## The audit trail

**`--reason` is required on both commands.** A verdict without one is
unauditable a week later, and the moment somebody has the context to write it
down is the moment they are typing the command.

Where it goes:

| Destination | Approved | Denied | Timeout |
| --- | --- | --- | --- |
| the `approval_resolved` diagnostic line | ✅ | ✅ | — (nobody wrote one) |
| `Decision.approval` | ✅ | ✅ | verdict only |
| `TripReport.approval`, and so `agentfuse report` | ✅ | ✅ | verdict only |
| the refusal text the agent reads | n/a — the call is forwarded | ✅ **attributed** | ❌ |
| OTLP export | ❌ never | ❌ never | ❌ never |

The report records an approval that was *granted* as well as one that was
refused, because "why was this call allowed" is precisely the question an audit
asks, and a report that only kept the refusals answers half of it. The rendered
report puts it next to the breaker line, since that is what the answer moved:

```
  breaker: open  ·  cooldown: 3 approvals or 2m
  human: denied
    not on prod — /srv/projects is live
```

**For denials, and only for denials, the words reach the model** — ADR-009's
clarification of 2026-09-16. "A human denied this call" is measurably less
useful to an agent than "a human denied this call, because we do not allow calls
that delete production data". An approved call is forwarded and has no refusal
text to put anything in, and a timeout is nobody's statement — attributing one
to a human who never answered is the one lie this text must not tell.

It is **attributed**, not stated bare. Real output from a real denial:

```
AgentFuse circuit breaker OPEN — a human explicitly denied this call.

A human denied this call. Reason given: not on prod — /srv/projects is live

Retrying this call unchanged — or with only cosmetic changes to its arguments — will be blocked too.

Do this instead:
  1. Accept the decision: ask the user what they would like instead.
  2. Continue with the parts of the task that do not need this call.
  3. Do not re-issue the call, and do not look for an equivalent tool to do it with.
```

Stated bare, free-form prose in a tool result reads as another instruction;
introduced as `A human denied this call. Reason given: …` it reads as a report of
what a person said, which is what it is. The attribution is the decision, not
decoration.

The text is treated as untrusted at every hop, because of the journey it takes:
typed in one terminal, carried over a socket or HTTPS, written into a JSON file,
and rendered in *somebody else's* terminal — and on the webhook channel its
author is not even the operator but a remote endpoint. So it is sanitised once,
in the engine: ANSI/VT sequences, C0 and C1 control characters (line breaks
included), lone surrogates and the Unicode line separators are stripped,
whitespace is collapsed, and the result is capped at **500 characters** with an
ellipsis so a reader can tell it was cut. The CLI protocol's own 1024-character
`--reason` limit still applies on top; they are different layers. The sanitiser
is idempotent and runs again on the way into the refusal text, because that
function is a public entry point and an escape sequence on its way into a
model's context is not a place to trust an upstream invariant.

**The reason is deliberately not exported over OTLP.** There is no reason for a
person's free-form words to reach a collector, and the four-type telemetry
contract has no field for them. What the export does carry is the verdict, the
source and how long the human took — see [Telemetry](Telemetry).

### One thing to know about reports and approvals

A report file is written when a call is blocked **or** when a human was asked —
but only when the engine built a report at all, which means only when the
breaker actually tripped. A rule-level `require_approval` that does not trip the
breaker produces a refusal the agent can read and **no file on disk**; the
refusal text simply has no `Trip report:` line. Verified against a real run.
[Trip-Reports](Trip-Reports) has the rest.

## When no channel can be opened

A warning, loudly, and the run continues. Not a hard error.

Real output, from a run whose `AGENTFUSE_APPROVAL_SOCKET` pointed somewhere the
user could not chmod:

```
[agentfuse] warning: The cli approval channel could not be opened: cannot prepare the approval socket directory /tmp
[agentfuse]   EPERM: operation not permitted, chmod '/tmp'
[agentfuse]   Set AGENTFUSE_APPROVAL_SOCKET to a directory this user owns.
[agentfuse]   Approvals from this channel therefore fail closed: a call that needs one is denied without anybody being asked. Nothing is forwarded that would not have been.
[agentfuse] {"event":"approval_gateway_unavailable","source":"cli","message":"cannot prepare the approval socket directory /tmp"}
[agentfuse] {"event":"approval_gateway_off","reason":"no approval channel could be opened"}
```

And then, on the first call that needed a human:

```
[agentfuse] {"event":"blocked","sessionId":"…","tool":"echo","action":"deny","codes":["POLICY_APPROVAL","APPROVAL_DENIED"]}
```

`require_approval` resolves to a **denial** — stricter than what the operator
asked for, never looser, and nothing is forwarded that would not have been
forwarded anyway. The same treatment covers an empty `gateways: []`, a missing
`secret_env`, and a missing `approvals.webhook` block. A broken webhook does not
take the terminal prompt down with it: each channel gets its own attempt.

**Why this differs from the semantic tier's hard error.** With
`loop_detection.semantic.provider: local` under `mode: enforce` and the
`@tunedness/agentfuse-embeddings-local` package missing, AgentFuse refuses to start and
exits 4. The reasoning there is that starting anyway would mean silently
deciding on the operator's behalf that a *subset* of the requested protection
was close enough.

An approval channel fails the other way round. With no channel, protection gets
*stricter*, so there is nothing to decide on anybody's behalf — and refusing to
start would take the user's MCP server down with it, since the wrap is what
their client launches. A hard error there does not produce a safer run; it
produces **no run**, and an agent with no fuse in front of it at all.

## Known trade-off

`agentfuse serve` also opens the socket when its policy asks for approval, but
it never asks — in v0.1.0 `serve` does not forward tool calls, so there is
nothing to gate. It is harmless (no wrap's socket is stolen, and a newcomer
binds the fallback path and prints it), but a long-running `agentfuse serve` may
be holding the well-known path. See [CLI](CLI).
