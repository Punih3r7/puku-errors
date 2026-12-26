# 007 — Puku starts MCP servers one at a time, so one hanging server delays the rest by about 60 s

- **Status:** measured twice from Puku's own log; the mechanism is read from the source
- **Severity:** low-medium. It makes every other connection problem look slower and more confusing
- **Puku version:** 1.110.29, extension `puku-mcp` 0.0.1

## What happens
When several MCP servers are configured, Puku connects to them in a loop and waits for each one to finish before it starts the next.
A server that never answers `initialize` takes about 60 s to fail (two tries of 30 s), and the servers after it wait.

![evidence](../screenshots/007-serial-start-evidence.png)

Two measurements, both from `puku-mcp.log` plus the shim's own start time (UTC):
1. Two entries registered together. The first hung and failed at 14:15:14.010 (59.9 s after it started). The second server's
   process started at 14:15:14.150, **0.14 s later**.
2. Three entries registered together. Failures were logged at 14:26:00.999 (a server that hangs), 14:26:01.105 (one that exits at once) and 14:27:01.127
   (a server that hangs). The third started only after the second had finished, and failed 60.0 s later.

If they started in parallel, all three would fail within the same second.

## Cause (from `puku-mcp/src/manager.ts`)
`autostartAll()` is a `for` loop over the clients with `await client.start()` inside, so each server must finish connecting, or fail, before the next one starts.

## Why it matters
- One broken server delays the working ones behind it by about a minute each.
- It likely explains why tools sometimes appear minutes after a config change. I inferred this from the timings; I did not isolate it.
- It hides the real cause: a user sees "nothing happened" for a minute and may edit the config again, which triggers another reload.

## Suggested fix
Start servers in parallel (for example `Promise.allSettled`), or at least give each one a short connect timeout.

## Limits
Measured on one machine with servers that hang. A server that fails fast does not delay the next one (the Go server above took 0.1 s).
