# CLI

The complete command reference. Eight commands: `wrap`, `serve`, `init`,
`validate`, `report`, `approve`, `deny`, `models install`.

Every flag and every line of output on this page was taken from the built CLI,
not paraphrased. The examples write `agentfuse`; v0.1.0 is not published to npm
yet, so today that is `node packages/cli/dist/main.js` — see
[Installation](Installation).

For the policy file those commands read, see [Configuration](Configuration).

---

## Two things to know before running `wrap` in anger

**stdout carries JSON-RPC frames and nothing else.** In `wrap` mode this
process's stdout *is* the agent's JSON-RPC stream. The only writer is the SDK's
stdio transport. No command writes a diagnostic there, no shared module reaches
for `console.log`, and a test spawns the built binary as a real process and
asserts on raw bytes. One stray line and the client reports a parse error from a
server that was working a moment ago.

**Two stderr streams share one file descriptor, and you can tell them apart.**
The wrapped server's stderr passes through **byte-for-byte** — the child is
spawned with `stderr: 'inherit'`, so those bytes never enter the AgentFuse
process at all, which is the only implementation that cannot mangle a partial
line or a non-UTF-8 byte. AgentFuse's own diagnostics go to stderr with an
`[agentfuse]` prefix and a JSON payload, so they are both greppable and visually
distinguishable. They are rate-limited (20 lines per second by default) so a
breaker tripping in a tight loop cannot bury the server's output.

`--quiet` silences AgentFuse's own lines. It does **not** silence the wrapped
server, and it does **not** silence the approval prompt — see
[`approve` / `deny`](#approve--deny).

---

## `agentfuse` — top level

```
$ agentfuse --help
agentfuse — put a fuse in front of your agent's tools.

Usage: agentfuse <command> [options]

  wrap -- <cmd>    Run an MCP server behind the breaker.
  serve            Bind an HTTP endpoint and resolve session identity.
  init             Write a starter fusepolicy.yaml.
  validate         Check a policy file and print what it resolves to.
  report           Read the trip reports written when a circuit broke.
  approve <id>     Let through a call a policy stopped for a human.
  deny <id>        Refuse one.
  models install   Download the local embedding model.

  --version, -v    Print the versions of the packages that shipped together.
  --help, -h       This text. `agentfuse <command> --help` for one command.

A policy is found at --policy, then AGENTFUSE_POLICY, then fusepolicy.yaml
searched upwards from the working directory. It starts in `mode: warn`:
AgentFuse observes and writes reports until you decide its trips are the
ones you want.
```

- `agentfuse --help` / `-h` → exit `0`
- `agentfuse --version` / `-v` → exit `0`. Prints one line,
  `agentfuse <v> (core <v>, proxy <v>)`: the workspace versions its packages
  independently, so the CLI reports the three that actually shipped together
  rather than a single number.
- **`agentfuse` with no arguments prints the usage and exits `2`.** Not a
  failure, but not a success either — a shell script that runs the bare command
  and ignores the exit code should not think it did something.
- An unknown command exits `2` and lists the eight.

A misspelled flag is an error with a suggestion, not a silently ignored token.
The distance is Damerau rather than Levenshtein, specifically so the most common
way to mistype a flag gets an answer:

```
$ agentfuse wrap --quite
agentfuse: unknown flag --quite
  Did you mean --quiet?
  Run `agentfuse --help` to see what this command accepts.
```

---

## `wrap`

Runs one stdio MCP server behind the breaker. **This is the guarded mode** — the
only one in v0.1.0 that actually decides whether calls happen.

```
$ agentfuse wrap --help
Usage: agentfuse wrap [options] -- <command> [args...]

Runs one stdio MCP server behind the breaker. The agent talks to AgentFuse,
AgentFuse talks to the server, and every tools/call gets a decision first.
This is the exact mode: one child process is one session, so the budgets
mean precisely what they say.

  --name, -n <alias>      What to call the wrapped server. Part of every
                          fingerprint; guessed from the command otherwise.
  --policy, -p <path>     The policy file. Searched for otherwise.
  --mode, -m <mode>       warn or enforce, overriding the policy.
  --hook <path>           An ES module exporting onDecision.
  --relay <list>          Client capabilities to declare to the server:
                          sampling, elicitation, roots, or none.
  --request-timeout <ms>  Per-request timeout for forwarded calls.
  --quiet, -q             Silence AgentFuse's own stderr output.

Everything after -- is the server's own command line, untouched:

  agentfuse wrap -- npx -y @modelcontextprotocol/server-filesystem /srv
  agentfuse wrap --mode enforce -- node ./build/server.js --verbose

stdout is the JSON-RPC stream and carries nothing else. The server's stderr
passes through untouched; AgentFuse's own lines are prefixed [agentfuse].
```

### Flags

| Flag | Alias | Value | Default |
| --- | --- | --- | --- |
| `--name` | `-n` | server alias | guessed from the command line |
| `--policy` | `-p` | path | the search order below |
| `--mode` | `-m` | `warn` \| `enforce` | the policy's own `mode` |
| `--hook` | — | path to an ES module | none |
| `--relay` | — | comma-separated list, or `none` | all three are declared |
| `--request-timeout` | — | positive integer, milliseconds | the SDK's own default (60 s) |
| `--quiet` | `-q` | boolean | off |

**The `--` is required**, and everything after it is the server's own command
line verbatim, including its flags. The parser declares its flags per command
rather than guessing, so `--policy --quiet` cannot be misread, and an unknown
flag before the `--` is an error rather than something swallowed and passed on.
`agentfuse wrap` with nothing after the `--` exits `2` — and if you typed
positional arguments instead of using `--`, the hint says so by name.

**`--name`** is part of every fingerprint: `read_file` on two different servers
is not the same work, and `tools` rules match against `"<server>__<tool>"`. When
it is absent the alias is guessed from the command, deferring past a known runner
(`node`, `npx`, `bun`, `bunx`, `deno`, `python`, `python3`, `uv`, `uvx`, `tsx`)
to its first non-flag argument — so `npx -y @modelcontextprotocol/server-github`
guesses `server-github`, not `npx`. It is still a guess; the resolved name is
reported in the startup diagnostic, and `--name` is how to be sure.

**`--mode`** overrides the file without editing it, and is validated against the
same list the schema uses. A typo is an error, never a flag that looked like it
worked and did nothing:

```
$ agentfuse wrap --mode warm -- node server.js
agentfuse: --mode must be one of warn, enforce, not warm
  `warn` observes and reports; `enforce` breaks the circuit.
  Omit the flag to use the mode in the policy file.
```

**`--hook`** loads an ES module exporting `onDecision` — a `default` export if it
is a function, otherwise a named `onDecision`; anything else is a startup error
naming both spellings, because a hook silently not running is
indistinguishable from a policy that allows everything. The module is imported by
absolute file URL, so a relative path resolves against the directory you typed it
in. The hook receives the decision, a frozen view of the call and a view of the
session, and may raise or lower the action and append reasons. **It cannot change
the arguments** — the engine reads only those two fields. Rewriting an agent's
requests is McpGuard's job. A hook that throws is caught, recorded on the
`policy_decision` event as `hookError`, and treated as a no-op.

**`--relay`** declares which client capabilities the proxy offers the wrapped
server: `sampling`, `elicitation`, `roots` (comma-separated), or `none`. It
exists because the proxy has to answer the downstream `initialize` with the
upstream's capabilities, which means the upstream connection is established
before the real client has said what it supports. Omitting the flag declares all
three, which is what almost every client supports; `--relay none` is for an
operator who knows their client has none and wants the server to stop attempting
pushes nobody can serve.

```
$ agentfuse wrap --relay nonsense -- node server.js
agentfuse: --relay does not know the capability nonsense
  Accepted: sampling, elicitation, roots, or none.
  Several are comma-separated: --relay sampling,roots
  Omit the flag to declare all three, which is what almost every client supports.
```

**`--request-timeout`** raises the per-request timeout for forwarded calls. Every
forwarded request is already sent with `resetTimeoutOnProgress`, but a tool that
genuinely takes ten minutes and reports no progress would be killed by the SDK's
60-second default — and AgentFuse would look like the thing that broke it. Must
be a positive whole number of milliseconds.

### Exit codes

`wrap` ends in exactly four ways:

| Trigger | How it is seen | Exit |
| --- | --- | --- |
| the agent goes away | `stdin` emits `end` or `close` | `0` |
| `SIGINT` / `SIGTERM` | the signal is forwarded to the child, then we stop | `0` |
| the wrapped server dies | the upstream connection closes | `70` |
| the child never started | a spawn error before any connection | `70` |

The third row matters: when the child dies the downstream connection stays open,
so without it the wrap would linger and answer every `tools/call` with an error —
an MCP client would see a working server that always fails instead of a dead one
it could restart.

Signals are forwarded **by name** rather than by closing the pipe, so a server
that handles `SIGINT` specially — flushing, releasing a lock — gets the signal
the operator sent.

The wrapped server's own exit status is **not** propagated. The SDK discards it
and the proxy does not expose the child process, so the honest options were the
table above or a read of a private field that would break silently on an SDK
upgrade.

Before the wrap starts at all, `2` (bad flag, missing `--`, a `--policy` path
that does not exist), `3` (the policy does not validate) and `4` (a configured
capability is not installed) are all possible.

### Examples

```sh
# Warn mode, watching a filesystem server.
agentfuse wrap --name filesystem -- \
  npx -y @modelcontextprotocol/server-filesystem /srv/projects

# Enforce, with an explicit policy and a ten-minute per-request ceiling.
agentfuse wrap \
  --name reports \
  --policy /srv/app/fusepolicy.yaml \
  --mode enforce \
  --request-timeout 600000 \
  -- node /srv/app/report-server.js --verbose

# A client that supports none of the server-initiated capabilities.
agentfuse wrap --name db --relay none -- ./mcp-postgres
```

In an MCP client's server configuration, `agentfuse wrap` takes the place of the
server's own command.
[`examples/claude-desktop.json`](https://github.com/Tunedness/AgentFuse/blob/main/examples/claude-desktop.json)
is a working three-entry configuration, checked against the real argument parser
by a test — a `--mode warm` typo in a file people paste from is a support burden
nobody can see.

---

## `serve`

```
$ agentfuse serve --help
Usage: agentfuse serve [options] -- <command> [args...]

Binds an HTTP endpoint and resolves session identity for every request it
receives, following the ladder AgentFuse meters budgets against: the
traceparent in _meta, then the tunedness.session-id baggage member, then
Mcp-Session-Id on a legacy-era request, then a best-effort hash of the
caller and its address bounded by session.idle_timeout.

  --port <n>        Port to bind. Default 8765; 0 asks the OS for one.
  --host <addr>     Address to bind. Default 127.0.0.1, i.e. loopback only.
  --path <route>    Route for the MCP endpoint. Default /mcp.
  --name, -n <n>    What to call the server this endpoint will guard.
  --policy, -p <p>  The policy file. Searched for otherwise.
  --mode, -m <m>    warn or enforce, overriding the policy.
  --hook <path>     An ES module exporting onDecision.
  --quiet, -q       Silence AgentFuse's own stderr output.

WHAT THIS BUILD DOES NOT DO: it does not forward tool calls. Guarding
traffic needs one upstream connection per downstream connection, and over
HTTP that means a connection pool keyed by the resolved session — which is
the P1 gateway and has its own design to settle. Multiplexing callers onto
one upstream instead would break sampling, elicitation and roots, quietly.
So every MCP method here is answered with a JSON-RPC error naming the
session it resolved and pointing at `agentfuse wrap`, which is the guarded
path and is exact: one child process is one session.

What it is good for today: proving the endpoint is reachable through your
proxy or load balancer, and seeing which session key your agent's requests
resolve to before you depend on it. GET /healthz reports the policy in
force. The command line is already the one the gateway will take.
```

**`serve` in v0.1.0 is not a guarded gateway.** It binds a real HTTP endpoint,
loads the policy exactly as `wrap` does, resolves session identity for every
request and reports which rung answered, and serves `GET /healthz`. It does not
forward tool calls: every MCP method is answered with a JSON-RPC error that names
the session it resolved and points at `agentfuse wrap`. That is stated in
`--help`, in the startup line, and in every single response, so nobody deploys it
and believes they are covered. See [Design Decisions](Design-Decisions) for why,
and [Limitations](Limitations) for what else is out of scope.

### Flags

| Flag | Alias | Value | Default |
| --- | --- | --- | --- |
| `--port` | — | integer `0`–`65535` | `8765` (`0` asks the OS for a free one) |
| `--host` | — | address | `127.0.0.1` — loopback only |
| `--path` | — | route | `/mcp` |
| `--name` | `-n` | server alias | guessed from the command line |
| `--policy` | `-p` | path | the search order below |
| `--mode` | `-m` | `warn` \| `enforce` | the policy's own `mode` |
| `--hook` | — | path to an ES module | none |
| `--quiet` | `-q` | boolean | off |

**Watch the short flags.** `-h` is `--help`, never `--host`. `-p` is `--policy`,
never `--port`. `--host` and `--port` have no short forms at all, deliberately.

`--host` defaults to loopback rather than `0.0.0.0`: an endpoint that meters
somebody's agent budget is not a thing to expose to the network by default.

`serve` also requires a bare `--` followed by the command of the server it will
guard — the command line is already the one the future gateway will take, so a
configuration written today keeps working. Omitting it exits `2` with a hint that
says all three things: the example, why the command line is there, and that this
build does not forward.

### Exit codes

`0` when a signal stops it. Startup failures use the shared table: `2` for a bad
flag or a missing `--`, `3` for an invalid policy, `4` for a missing configured
capability.

### Example

```sh
agentfuse serve --port 0 --path /mcp --name filesystem -- \
  npx -y @modelcontextprotocol/server-filesystem /srv/projects
```

`--port 0` is the useful form for checking reachability: the OS picks a free
port and the startup diagnostic prints the URL it actually bound.

---

## `init`

```
$ agentfuse init --help
Usage: agentfuse init [--policy <path>] [--force]

Writes a starter policy file (default: ./fusepolicy.yaml).

  --policy <path>  Where to write it.
  --force, -f      Overwrite an existing file.

The starter file defaults to `mode: warn`: AgentFuse observes and writes
reports until you decide its trips are the ones you want.
```

| Flag | Alias | Value | Default |
| --- | --- | --- | --- |
| `--policy` | `-p` | path to write | `./fusepolicy.yaml` |
| `--force` | `-f` | boolean | off |

(`-p` is accepted as an alias for `--policy` here, though the help text does not
list it.)

Refuses to overwrite an existing file without `--force`, and says both ways out:

```
$ agentfuse init
agentfuse: /srv/app/fusepolicy.yaml already exists
  Pass --force to overwrite it, or --policy <path> to write somewhere else.
  Run `agentfuse validate` to check the file that is already there.
```

Parent directories are created as needed. A relative `--policy` resolves against
the working directory.

The file it writes is treated as a product surface rather than a scaffold: it
spells out every default with a comment explaining it, starts in `mode: warn`
with the reason stated on the line, carries the `# yaml-language-server:
$schema=` line first so an editor validates it as you type, and puts the
`_estimated` caveat next to `max_usd_estimated`. A test parses the output and
checks it against the *published JSON Schema*, so a starter file an editor would
underline in red cannot ship.

Exit `0` on success, `2` when the file exists without `--force`, `70` when the
write itself fails.

---

## `validate`

```
$ agentfuse validate --help
Usage: agentfuse validate [<path>] [--policy <path>] [--mode warn|enforce] [--json]

Validates a policy file and prints the resolved settings.

  <path>           The file to check. Same as --policy.
  --policy <path>  The file to check. Falls back to AGENTFUSE_POLICY,
                   then a search upwards from the working directory.
  --mode <mode>    Check as if run with this mode (warn|enforce).
  --json           Machine-readable output.

Exit codes: 0 valid, 3 invalid.
```

| Flag | Alias | Value | Default |
| --- | --- | --- | --- |
| *(positional)* | — | path | same as `--policy` |
| `--policy` | `-p` | path | the search order below |
| `--mode` | — | `warn` \| `enforce` | the policy's own `mode` |
| `--json` | — | boolean | off |

`--mode` has **no** short alias here, unlike `wrap` and `serve`.

It does two jobs. **Say what is wrong, precisely** — every Zod issue is mapped
back to a line and column and the offending key is named, so the output is a list
of editor-jumpable locations. **Say what is right** — a policy that validates
still has to be read back: the durations were written as `30m` and are
milliseconds inside, the defaults you left out are now filled in, and `mode` may
have been overridden on the command line.

```
$ agentfuse validate ./fusepolicy.yaml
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
  ...
  tool rules       5 (first match wins)
    tools[0]   fs__read_*               allow  idempotent
    ...
  reports          /srv/app/.agentfuse/reports  (arguments redacted)
```

The `policy sha256` line is the same value every trip report carries, so a report
can be traced back to the exact document that produced it. `found via` names the
rung of the search that answered, so a surprising choice is visible rather than
mysterious. The `reports` line is the resolved absolute directory.

`--json` prints a document with `valid`, `path`, `origin`, `sha256`, `mode`,
`reportDir`, the rule count, the semantic request (`wanted`, `providers`,
`models`) and the fully defaulted `policy` itself, with every duration in
milliseconds.

Exit `0` valid, `3` invalid, `2` when the named file does not exist or no policy
can be found at all.

---

## `report`

```
$ agentfuse report --help
Usage: agentfuse report [last | list | <trip id>] [--dir <path>] [--json]

Reads the trip reports AgentFuse wrote when a circuit broke.

  last             Render the most recent report. The default.
  list             List what is on disk, newest first.
  <trip id>        Render one report, by trip id or filename.

  --dir <path>     Where the reports are. Defaults to the policy's report.dir.
  --policy <path>  The policy to read report.dir from.
  --limit, -n <n>  How many rows `list` shows. Default 20.
  --json           Print the stored JSON instead of the rendered report.
```

| Flag | Alias | Value | Default |
| --- | --- | --- | --- |
| `--dir` | — | path | the policy's `report.dir` |
| `--policy` | `-p` | path | the search order below |
| `--limit` | `-n` | positive integer | `20` (`list` only) |
| `--json` | — | boolean | off |

Subcommands: `last` (the default), `list`, or a trip id / filename.

**`--dir` skips the policy entirely.** Without it, `report` loads a policy just
to read `report.dir` out of it — so `--dir` is the way to read reports on a
machine that has no policy file. A relative `--dir` resolves against the working
directory (unlike `report.dir` inside a policy, which resolves against the policy
file).

The rendered text comes from the same renderer the proxy uses when a circuit
trips live, so a report read back afterwards reads exactly like the one you saw
in the terminal. `--json` hands over the stored document with nothing wrapped
around it — no `[agentfuse]` marker line, nothing on stdout but the report — so
`agentfuse report last --json > incident.json` and
`agentfuse report last > incident.txt` both produce clean files.

`list` reads each row it shows so the trigger code is visible, and a file that
will not read is listed as `UNREADABLE` rather than failing the whole listing.
The directory is yours; it may hold a truncated write or a report from a newer
AgentFuse, and refusing to show the other nine hundred because of one is the
wrong trade for a command somebody is running during an incident.

### Exit codes

```
$ agentfuse report last --dir ./nowhere
agentfuse: no trip reports yet
  Looked in /srv/app/nowhere.
  Nothing has tripped the breaker, or the policy in force writes its reports somewhere else — `agentfuse validate` prints the directory it would use.
```

`last` and `<trip id>` exit `2` when there is nothing to show. **`list` exits
`0`** on an empty directory and prints one line saying so — an empty list is a
successful answer to "what is on disk", where "render the last one" has no answer
at all.

`--limit` that is not a positive integer exits `2`.

### Examples

```sh
agentfuse report list                       # newest first
agentfuse report list -n 100
agentfuse report last                       # rendered, as the proxy printed it
agentfuse report last --json > incident.json
agentfuse report 01J8Z... --dir /var/log/agentfuse
```

---

## `approve` / `deny`

```
$ agentfuse approve --help
Usage: agentfuse approve <approval id> --reason <why>
       agentfuse approve --session <id> --reset --reason <why>

Answers a call a policy stopped for a human. The wrap that is waiting
prints the approval id, and the exact command to run, on its stderr.

  <approval id>         The id from the pending prompt.
  --reason, -r <why>    Required. Recorded in the wrap's log, in the trip
                        report, and in `agentfuse report` output — the
                        report is an audit artefact, and "why was this
                        call allowed" is what an audit asks.
  --session, -s <id>    With --reset: the session whose breaker to close.
  --reset               Close a broken circuit by hand, without answering
                        a specific call.
  --socket <path>       The wrap's approval socket. Only needed when the
                        prompt printed one, which happens when a second
                        wrap is running and took a fallback path.

The socket is found at AGENTFUSE_APPROVAL_SOCKET, then
$XDG_RUNTIME_DIR/agentfuse/approvals.sock, then ~/.agentfuse/approvals.sock.

An approval that nobody answers within approvals.timeout (default 120s) is
denied, and the agent is told so. Setting approvals.on_timeout: allow
forwards it instead — that makes AgentFuse fail OPEN and is not recommended.
```

```
$ agentfuse deny --help
Usage: agentfuse deny <approval id> --reason <why>

Refuses a call a policy stopped for a human. The agent is told a person
said no, and told not to retry it or look for another tool to do it with.

  <approval id>         The id from the pending prompt.
  --reason, -r <why>    Required. Recorded in the wrap's log, in the trip
                        report, and — for a denial — in the refusal the
                        agent reads, attributed to you: "A human denied
                        this call. Reason given: ...". Write it for both
                        audiences.
  --socket <path>       The wrap's approval socket, when the prompt named one.

In a half-open circuit a refusal also re-opens the breaker: a person saying
no is at least as strong a signal as the rule tripping again.
```

| Flag | Alias | `approve` | `deny` |
| --- | --- | --- | --- |
| `--reason` | `-r` | **required** | **required** |
| `--session` | `-s` | yes, with `--reset` | — |
| `--reset` | — | yes | — |
| `--socket` | — | yes | yes |

`deny` has no `--session` and no `--reset`: re-opening a breaker by hand is not a
thing, and a denial in `half_open` already re-opens it.

**The prompt is on stderr, and `--quiet` does not silence it.** `--quiet` exists
to stop AgentFuse being chatty in a terminal you are reading. A prompt is not
chatter: it is the policy's own question, and silencing it turns every
`require_approval` into a two-minute hang followed by a denial nobody can
explain. The machine-readable `approval_pending` diagnostic *does* respect
`--quiet`, so the human line and the machine line are separable.

The prompt carries the server and tool, the policy's own `note` as the reason for
asking, the trimmed arguments, the approval id, and the exact command to answer
it — including `--socket <path>` when the wrap is not on the default path.

**`--reason` is required on both.** It goes into the wrap's log, into the
decision record, into the trip report, and into `agentfuse report` output — the
report is an audit artefact, and "why was this call allowed" is what an audit
asks. **For denials only** it also reaches the refusal text the agent reads,
attributed: `A human denied this call. Reason given: …`. An approved call is
forwarded and has no refusal text to put one in, and a timeout is nobody's
statement — attributing one to a human who never answered is the one lie this
text must not tell.

The text is sanitised wherever it came from: ANSI sequences, C0/C1 control
characters including newlines, and lone surrogates are stripped, whitespace is
collapsed, and the result is capped at 500 characters. It travels from a terminal
through a socket or an HTTP body into a JSON file and is rendered in somebody
else's terminal — and on the webhook channel the author is not even the operator
but a remote endpoint.

**`approve --session <id> --reset`** closes the breaker all the way to `closed`,
not to `half_open`. The two other routes into `half_open` are a standing policy
instruction and a cooldown expiring; in both, nobody looked. A `--reset` typed by
hand means a person read the trip report and overruled it, and waking them again
for the next three calls adds friction, not information. Budget counters are
**not** reset, and if the loop is genuinely still running the deterministic rules
trip again within three calls — so a mistaken `--reset` costs three calls, not
unlimited licence.

### Where the socket lives

Three rungs, each one tested:

1. `AGENTFUSE_APPROVAL_SOCKET` — an absolute path, taken as an instruction. Same
   reason as `AGENTFUSE_POLICY`: an MCP client's configuration can set `env` but
   usually not `$HOME` or the working directory.
2. `$XDG_RUNTIME_DIR/agentfuse/approvals.sock` — the **correct** place on Linux
   and the reason this rung exists: that directory is a user-owned tmpfs, mode
   0700, deleted when the session ends, so a socket left by a killed process
   cannot outlive the session. `$HOME` gives none of that and may be NFS, where
   unix sockets range from unreliable to unsupported.
3. `$HOME/.agentfuse/approvals.sock` — everywhere else, macOS included, where
   `XDG_RUNTIME_DIR` is conventionally unset. The directory is created 0700 **and
   has its mode re-set on every open**, which is what recovers by hand the
   guarantee rung 2 gets from the OS for free.

The socket is 0600 inside a 0700 directory. The directory is the real gate: a
unix socket file is created with the process umask, so there is a window between
`bind` and `chmod`, and a parent directory nobody can traverse closes it.

The path length is checked against 100 bytes, because `sun_path` is 104 bytes on
macOS and 108 on Linux and the kernel **rejects** rather than truncates — the
resulting `EINVAL` mentions no path at all.

AgentFuse never adopts anything it did not create: a non-socket path, or a socket
owned by another user, is never unlinked. A stale socket — one left by a dead
process — is detected by *connecting* to it and then removed, because that is the
ordinary post-crash state and making you run `rm` would be the wrong answer. A
probe that can neither connect nor be refused counts as **live**: "I could not
prove it is dead" is not a licence to delete.

**A second wrap does not steal the first one's socket.** If the known path
answers, there is a live process waiting for verdicts there; the newcomer binds
`approvals-<pid>.sock` and prints that path in its own prompts. Both wraps stay
answerable.

If no `--reason` is given, or the id is missing, exit `2`.

---

## `models install`

```
$ agentfuse models install --help
Usage: agentfuse models install [--model <id>] [--policy <path>]

Downloads the local embedding model the semantic loop detector uses.

  --model <id>     Which model. Defaults to the policy's
                   loop_detection.semantic.model, or Xenova/all-MiniLM-L6-v2.
  --policy <path>  The policy to read that from.

Requires @tunedness/agentfuse-embeddings-local, which AgentFuse deliberately does not
depend on — it carries ~301 MB of ONNX runtime binaries. Install it first:

  npm install @tunedness/agentfuse-embeddings-local

The deterministic loop rules — exact repeats, error repeats, short cycles —
need none of this and work on a plain install.
```

| Flag | Alias | Value | Default |
| --- | --- | --- | --- |
| `--model` | — | model id | the policy's `loop_detection.semantic.model`, else `Xenova/all-MiniLM-L6-v2` |
| `--policy` | `-p` | path | the search order below |

`install` is the only subcommand. **`agentfuse models` with no subcommand prints
this help and exits `2`**; `--help` prints it and exits `0`. Any other
subcommand exits `2`.

A missing or broken policy is **not** a reason to refuse the download: you may be
installing the model *before* writing a policy, which is the order `agentfuse
init`'s own output suggests. That fallback to `Xenova/all-MiniLM-L6-v2` is the
one place in the CLI that keeps a second copy of a schema default, deliberately.

It is also a **repair tool**. Verification is a precondition of loading rather
than a side effect of downloading, so a cache corrupted later is caught by the
same check and only the bad file is re-fetched. Each of the model's files is
checked against a pinned sha256 before it is moved into place, and a model id
that is not in the pinned table is refused outright — "we have no digest, so skip
verification" is not a gate.

Exit `0` on success, `4` when `@tunedness/agentfuse-embeddings-local` is absent or does not
export `installModel`, `70` when the download itself fails:

```
agentfuse: installing Xenova/all-MiniLM-L6-v2 failed
  <the underlying failure>
  AGENTFUSE_OFFLINE=1 disables downloads entirely; unset it to allow this one.
```

---

## Exit codes

One table, shared by every command.

| Code | Meaning |
| --- | --- |
| `0` | success |
| `2` | usage — a bad flag, a missing file, a typo, a required argument absent |
| `3` | a policy file that does not validate |
| `4` | a configured capability is not installed |
| `70` | the wrapped server, or the run itself, failed |

**There is no `1`.** Every failure the CLI reports on purpose is one of the four
above; anything escaping with a stack trace is a bug in AgentFuse, and then the
internals are exactly what matters.

A `CliError` prints as a message plus its hints and no stack trace — a stack
tells you about AgentFuse's internals when what you need is the key you
misspelled or the package you have not installed:

```
agentfuse: <what went wrong>
  <what to do about it>
  <and the other way out>
```

Where the codes come from in practice:

- **`2`** — an unknown flag, a value flag with no value, a missing `--` before a
  server command, an invalid `--mode` or `--relay`, a `--policy` path that does
  not exist, no policy found anywhere, `report last` with no reports, `init` onto
  an existing file without `--force`, `agentfuse` or `agentfuse models` with no
  subcommand, an unknown command.
- **`3`** — only ever a policy that loads but does not validate: bad YAML, an
  unrecognised key, a value out of range, an unresolvable anchor, an empty file,
  a top-level list instead of a mapping.
- **`4`** — `loop_detection.semantic.provider: local` under `mode: enforce` with
  `@tunedness/agentfuse-embeddings-local` absent (or installed without the expected
  exports), `provider: openai` under `enforce` at all, and `models install`
  without the companion package. Under `mode: warn` all of those are warnings
  and the run continues on the deterministic rules.
- **`70`** — the wrapped server died or never spawned, a model download failed,
  `init` could not write its file.

---

## Environment variables

| Variable | Read by | What it does |
| --- | --- | --- |
| `AGENTFUSE_POLICY` | the CLI | Names the policy file. Rung 2 of the search below. A path that does not exist is a hard error, never a fall-through. |
| `AGENTFUSE_APPROVAL_SOCKET` | the CLI | Absolute path for the approval socket. Rung 1 of the three above. |
| `XDG_RUNTIME_DIR` | the CLI | Rung 2 of the socket path: `$XDG_RUNTIME_DIR/agentfuse/approvals.sock`. |
| `HOME` | the CLI | Rung 3 of the socket path: `$HOME/.agentfuse/approvals.sock`. With neither this nor `XDG_RUNTIME_DIR` set to an absolute path, the CLI gateway cannot be opened and says so. |
| `AGENTFUSE_CACHE_DIR` | `@tunedness/agentfuse-embeddings-local` | Where the model cache lives. First choice — it exists for containers and CI, where the home directory is often not the thing that survives between runs. |
| `XDG_CACHE_HOME` | `@tunedness/agentfuse-embeddings-local` | Second choice for the cache, before `~/.cache`. |
| `AGENTFUSE_OFFLINE` | `@tunedness/agentfuse-embeddings-local` | `1` forbids every download — as a wall, before any socket is opened, with a message naming both the variable and the path it wanted. |
| `ONNXRUNTIME_NODE_INSTALL` | npm, **at install time** | `skip` avoids `onnxruntime-node`'s postinstall fetch. On linux/x64 that postinstall downloads a large CUDA runtime from nuget.org that AgentFuse never loads — the session is pinned to `executionProviders: ['cpu']`. This repository's CI sets it workflow-wide. |

One more variable exists for the test suite rather than for operators:
`AGENTFUSE_TEST_DOWNLOAD=1` enables the single test that opens a socket to the
internet.

---

## Where the policy comes from

Four rungs, tried in order. Each explicit rung is a **hard stop**: if it names a
file that does not exist, that is an error and it never falls through to the
next.

1. **`--policy <path>`** — an explicit instruction. Relative paths resolve
   against the working directory.
2. **`AGENTFUSE_POLICY`** — same strictness.
3. **`fusepolicy.yaml`, `fusepolicy.yml`, `.agentfuse/fusepolicy.yaml`,
   `.agentfuse/fusepolicy.yml`** — tried in that order in each directory,
   searched **upwards** from the working directory to the filesystem root, first
   hit wins.
4. **Nothing found** — an error naming the directory it started from, with
   `agentfuse init` and `--policy` as the two ways out.

Silently using a different policy than the one you named is the worst possible
outcome for a tool whose job is enforcing limits, which is why rungs 1 and 2
never degrade into rung 3.

**Why there are two explicit rungs rather than one.** An MCP client's server
configuration lets you set `args` and `env`, but the working directory is usually
not yours to choose — it is often `/`. So the upward search cannot be relied on
there, and an environment variable is sometimes the only channel there is. Use
`--policy` with an absolute path, or `AGENTFUSE_POLICY` in the entry's `env`.

The search goes upwards for the same reason `tsconfig.json` and `.editorconfig`
do: a repository's policy should apply to an agent launched in any of its
subdirectories. It does not stop at a `.git` boundary, so a personal default can
live in your home directory — and because the resolved absolute path is always
printed in the `policy_loaded` diagnostic and by `agentfuse validate`, a
surprising pick is visible rather than mysterious.

`.yaml` is tried before `.yml` because the documentation, `init` and the JSON
Schema association all say `.yaml`; `.yml` is accepted so somebody who typed the
other one is not told their file does not exist.

**Relative paths inside the policy resolve against the policy file**, not against
the process working directory. `report.dir: .agentfuse/reports` means "next to
the policy that asked for it". See [Configuration](Configuration).

---

## See also

- [Configuration](Configuration) — every key of `fusepolicy.yaml`
- [Recipes](Recipes) — policies for specific situations
- [Approvals](Approvals) · [Trip Reports](Trip-Reports) · [Telemetry](Telemetry)
- [Troubleshooting](Troubleshooting) — what to do when one of these codes shows up
- [Installation](Installation) — how to run the CLI before v0.1.0 is on npm
