# 008 — A command that does not exist is reported as a 60-second timeout, not "command not found"

- **Status:** reproduced once with a throwaway entry
- **Severity:** low-medium. A very common setup mistake gets a message that points at the wrong thing
- **Puku version:** 1.110.29, extension `puku-mcp` 0.0.1

## What happens
A stdio server whose `command` does not exist, here `definitely-not-a-real-command-xyz`, fails after about a minute with
`MCP RPC timeout: initialize`. There is no "command not found" or `spawn ... ENOENT` message in Puku's log.

![evidence](../screenshots/008-missing-command-evidence.png)

In the same test, a URL server (`http://127.0.0.1:9/mcp`, nothing listening, no `Authorization` header) produced **no log line at all**
in 5 minutes. The source explains it: a URL server without credentials is marked "Needs authentication" and never contacted.

## Why this is confusing
`MCP RPC timeout: initialize` is also the message for a real server that ignores Puku's message format
([finding 003](003-mcp-client-sends-content-length-frames-to-stdio-servers.md)). So the same text covers two unrelated problems, and you
only find which one by running the command by hand.

## Mechanism (inferred)
The child process's `error` event handler records the spawn error, but the handshake keeps sending `initialize` and waiting. Each
request then times out after 30 s. The final message comes from the timeout, not from the spawn error. I read this in `client.ts`; I did not debug it.

## Suggested fix
If the process emits an `error` or exits before the handshake finishes, stop and report that error (see also finding 006).

## Limits
One missing command on one machine. The 60 s figure matches two 30 s waits.
