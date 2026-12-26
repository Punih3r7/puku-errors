# 006 — A server that exits during connect is reported as "Cannot read properties of undefined (reading 'request')"

- **Status:** reproduced with a trivial server and explained from Puku's source
- **Severity:** low-medium. Wrong error message that hides the real cause
- **Puku version:** 1.110.29, extension `puku-mcp` 0.0.1

## What happens
Register any stdio server that exits during startup, for example a missing dependency or a bad path. Test server:
`node -e "process.exit(3)"`, registered in `~/.puku/mcp.json` (temporary, removed afterwards). Puku's log:

```
[WARN] [client] connect failed
  "server": "exits-immediately"
  "message": "Cannot read properties of undefined (reading 'request')"
```

![log and source](../screenshots/006-exit-reported-as-typeerror.png)

The expected message is the one Puku already builds: `MCP process exited 3`.

## Cause (from `puku-mcp/src/client.ts`)
- The child's `exit` handler rejects pending requests with `MCP process exited <code>` and then sets `this.rpc = undefined`.
- `handshake()` tries `initialize` once per protocol version. The first attempt fails with the real error. The loop catches it and
  goes round again, and the second pass calls `this.rpc.request(...)` on the now-undefined `this.rpc`. That `TypeError` replaces
  the real error as `lastErr`, and it is what ends up in the log.

## Why it matters
- Startup crashes are the most common MCP setup problem (wrong command, missing runtime, bad arguments), and this message points
  nowhere near the cause.
- It also masked the cause for the Go SDK server in finding 003: that server exits immediately on Puku's Content-Length frame, so
  the log shows this TypeError instead of anything about framing.

## Suggested fix
In `handshake()`, stop the loop and rethrow if `this.rpc` is gone (or if the error is "process exited"), and keep the first error
as the one reported.

## Limits
Reproduced once with one trivial server; the mechanism is read from the source, not from a debugger.
