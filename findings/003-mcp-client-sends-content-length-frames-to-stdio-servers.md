# 003 — Puku's MCP client sends Content-Length frames; a newline-delimited stdio server times out on initialize

- **Status:** confirmed three ways: Puku's bundled source, a hand repro against our server, and an end-to-end run against the official MCP SDK server (section "Confirmed with the official SDK server")
- **Severity:** wrong-output / blocker for affected servers (the server never connects, tools never appear)
- **Puku version:** 1.110.29, extension `puku-mcp` 0.0.1

![summary card](../screenshots/003-share-card.png)

## What happened
A stdio MCP server registered in `.puku/mcp.json` failed to connect. Puku's MCP log shows, three times (03:00, 03:04 and 03:10 in the log's local time):

```
[WARN] [client] connect failed
  "server": "raft-chaos-arena"
  "message": "MCP RPC timeout: initialize"
```

The agent then correctly reported that the server's tools were not in its tool list.

## Cause found in the bundled source
`/opt/puku-editor/resources/app/extensions/puku-mcp/src/jsonrpc.ts`:

- `encodeFrame()` always writes `Content-Length: <n>\r\n\r\n` followed by the JSON body, with **no trailing newline**.
- `client.ts` (the spawn code) writes every message to the child's stdin through `encodeFrame`.
- `FrameReader` (reading from the server) accepts both Content-Length frames and newline-delimited JSON.

So Puku can read either style, but it only writes the language-server style.

A server that reads one JSON message per line (the framing I understand the MCP stdio transport to specify; please check against the current spec) never sees a newline after the body, so it never answers `initialize`.

## Reproduction (no editor needed)
Server: `node mcp/server.mjs` from the Punih3r7/raft project (a newline-delimited server).

```bash
B='{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"t","version":"0"}}}'

# A) newline-delimited: replies with the initialize result
printf '%s\n' "$B" | node mcp/server.mjs

# B) exactly what Puku's encodeFrame sends, stdin held open: no initialize reply,
#    only a -32700 parse error (id null) for the header line
( printf 'Content-Length: %d\r\n\r\n%s' "${#B}" "$B"; sleep 6 ) | node mcp/server.mjs
```

Result A: `{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05",...}}`
Result B: `{"jsonrpc":"2.0","id":null,"error":{"code":-32700,"message":"invalid JSON: ..."}}` and nothing else.

## Evidence (screenshots)

Puku's own log, unedited:

![puku-mcp log](../screenshots/003-puku-mcp-log.png)

Re-run on the pre-fix server (commit 3fb61d9 of Punih3r7/raft) with stdin held open. The only output in the first 5 s is the
parse error; the `initialize` result arrives only after stdin is closed, which a live editor never does, so the client's
timeout fires first. This timing check is new and is more precise than the repro above (which only showed the parse error).
The same request against the fixed server is answered immediately in the same framing.

![before and after](../screenshots/003-repro-before-after.png)

The agent's own report of the later session that ran through the fixed server (cropped to the chat panel):

![agent report](../screenshots/003-agent-reports-mcp-session-result.png)

The first two images are my rendering of captured text, not window screenshots; the third is a real window capture.

## The failure in four steps, each with its own proof
Plain-language version of what happens, with the evidence for every step:

![four-step proof](../screenshots/003-four-step-proof.png)

1. **The server waits for a line that ends with Enter.** The official SDK reads up to the first `\n` (`indexOf("\n")` in `shared/stdio.js`);
   the MCP spec says messages are delimited by newlines.
2. **Puku sends `Content-Length`, a blank line and the message, with no Enter.** Captured byte for byte by the shim; the message ends at `}}}`.
3. **The server never sees the Enter, so it waits.** Live test: the full JSON message without `\n` gets no reply in 4 s; sending only `\n`
   gets the reply at once. The missing newline is the only thing the server was waiting for.
4. **Puku gives up and logs `MCP RPC timeout: initialize`.** `request()` has a 30 s timeout and Puku tries `initialize` for two protocol
   versions, so the failure shows about 60 s after start (measured: 59.9 s).

## Why it matters
- Servers that follow newline-delimited stdio framing may be unable to connect from Puku, with only a timeout message in the log.
- The editor shows no clear error to the user; the symptom is that the tools silently do not appear.

## Confirmed with the official SDK server
To rule out a quirk of our own server, I wrote a minimal server with the official `@modelcontextprotocol/sdk` (v1.12.0, one
`ping` tool, no framing code of ours) and tested it two ways.

1. **Directly, stdin held open:** a newline-delimited `initialize` gets a result in 0.2 s. A Puku-style Content-Length frame
   gets no output at all, not even after stdin closes.
2. **In Puku:** registered in `~/.puku/mcp.json` (temporary file, removed afterwards). Puku's log then showed
   `[WARN] [client] connect failed` for that server with `MCP RPC timeout: initialize`, the same message as for our server.
   Puku picked up the file after a delay (it was not instant), which matches the delayed reload noted in the follow-up.

![official SDK server test](../screenshots/003-official-sdk-server-test.png)

The MCP specification (2024-11-05 and 2025-06-18, stdio transport) says: "Messages are delimited by newlines, and MUST NOT
contain embedded newlines." Puku's client has no framing option (`connectStdio` always uses `encodeFrame`), so any
spec-following stdio server should fail the same way. TypeScript and Python servers were tested (below); other languages were not.

## Tested on seven servers across four languages
Same two tests for each server: a direct call with both framings, then registering it in Puku and reading `puku-mcp.log`.

![seven servers](../screenshots/003-seven-servers-test.png)

- All seven answer a newline-delimited `initialize` in 0.0 to 1.2 s and none answers Puku's Content-Length frame.
- Six show `MCP RPC timeout: initialize` in Puku's log.
- **The Go server shows a different message** (`Cannot read properties of undefined (reading 'request')`). Its root cause is the same:
  the Go SDK exits at once on the first byte (`invalid character 'C' looking for beginning of value`). Puku then hides the
  real reason behind a second, separate defect, see finding 006.
- The first Python SDK install resolved to v2, where `FastMCP` was renamed, so I tested both Python 1.30.0 (`mcp<2`) and 2.4.1.
- The .NET runtime on this machine is 6.0; the C# server built and ran on it.
- Servers ran from throwaway folders; the temporary `~/.puku/mcp.json` was removed after each test.

## Strongest evidence: the exact bytes, and a controlled A/B in Puku
Two things were still indirect: the bytes Puku sends (I had only read the source), and whether framing is the *cause*
(earlier, my fix changed several things at once). A 20-line shim settles both. It sits between Puku and the same official
TypeScript SDK server, appends everything Puku writes to a file, and runs in one of two modes:

- **A, pass-through:** forwards the bytes unchanged.
- **B, converted:** turns each `Content-Length` frame into one newline-terminated JSON line, and changes nothing else.

Both were registered in Puku at the same time (temporary `~/.puku/mcp.json`, removed afterwards).

![controlled A/B test](../screenshots/003-controlled-ab-test.png)

Results:
1. **The wire format is confirmed byte for byte.** Puku writes `Content-Length: 157\r\n\r\n{"jsonrpc":"2.0","id":1,"method":"initialize",...}`
   with no newline after the body. It first offers `protocolVersion` 2025-03-26 and then sends a second `initialize` with
   2024-11-05, both framed the same way.
2. **A fails, B works.** Pass-through: `MCP RPC timeout: initialize` in Puku's log. Converted: no failure logged, and Puku went on
   to send `notifications/initialized`, `tools/list` and `resources/list`, which it only does after a valid `initialize` reply.
3. **Only the framing differed** between A and B (same server, same config shape, same time), so framing is the cause.

Caveats: Puku logs failures only, not successful connections, so "B connected" is inferred from the follow-up requests it sent,
not from a log line saying "connected". I did not open Puku's tool list for B.

## Suggested fix
Write each outgoing stdio message as one line of JSON ending in `\n`, as the spec requires. The reader side already accepts both
styles, so only `encodeFrame` and its use in `client.ts` need to change (or add a per-server option).

## Not yet checked
- Rust and Java servers (no Rust toolchain installed; Java skipped).
- Whether any real server works in Puku today (I found none that does).
- Whether Puku's Marketplace or proxy path (`proxyClient.ts`) behaves differently from the stdio path in `client.ts`.
- Whether a newer Puku version already changed this.

## Workaround
Make the server accept both framings and reply in the framing of each request. A fix is queued in the project (prompt 23).

Authored from Puku's source and log plus a manual reproduction on the author's own machine. If confirmed on a third-party server, report privately to the maintainers.

## Follow-up (same day)
After the server was changed to accept both framings and `.puku/mcp.json` gained a second entry, Puku's MCP host process
spawned both server entries, and the agent's tool list then contained the server's 8 tools. An AI-driven session through
those tools ran and its log was independently replayed on a fresh server with an identical final state.

This is consistent with the framing diagnosis, but it is not a controlled proof: the fix, an extra config entry and a
config-file touch all changed at once, and the agent reported that its first touch of `mcp.json` did not make Puku react
in that turn; the tools were only visible a few minutes later. Whether the reload is delayed, or only happens on the
next chat turn, was not isolated.
