# 4. How MCP connects in Puku, and why it connects or fails

Written in plain words. Every claim has a tag: **[source]** read in the code, **[observed]** seen in a log or test,
**[inferred]** my reading. Code files are in `/opt/puku-editor/resources/app/extensions/puku-mcp/src/`.

## 4.1 What MCP is
The model cannot do much on its own. **MCP (Model Context Protocol)** is a standard way to plug extra abilities into an AI editor.
An **MCP server** is a small program that offers **tools** ("read this folder", "search these docs", "kill a node in my cluster").
The editor is the **client**: it connects to the server, asks "what tools do you have?", and lets the model call them.

## 4.2 Two kinds of server
| Kind | How Puku reaches it | Looks like in the config | Example |
|---|---|---|---|
| **stdio ("started by a command")** | Puku starts the program itself and talks through its input and output pipes | `"command": "node", "args": ["server.js"]` | `server-filesystem`, most community servers started with `npx` |
| **URL ("remote")** | Puku sends HTTP requests to a web address | `"url": "https://..."` | hosted servers; a server inside a desktop app that listens on a local port |

The framing bug in [finding 003](../findings/003-mcp-client-sends-content-length-frames-to-stdio-servers.md) affects **stdio only**.
Puku's HTTP path is separate code (`connectHttp`) and I did not test it.
If a product (for example Figma) offers a URL server, it uses the URL path. I did not test any such product.

## 4.3 Where you tell Puku about a server [source]
Two JSON files, both with a `mcpServers` object:
- the workspace file `.puku/mcp.json` in your project, and
- the user file `~/.puku/mcp.json`.

```json
{ "mcpServers": { "my-server": { "command": "node", "args": ["server.js"], "cwd": "." } } }
```
If the same name is in both, the **workspace entry wins**. Puku watches both files. Any change waits 200 ms, then Puku reloads.

## 4.4 What Puku does, step by step [source]
![config to connection](diagrams/png/04-mcp-config-to-connection.png)

Diagram source: [04-mcp-config-to-connection.mmd](diagrams/04-mcp-config-to-connection.mmd)

1. **Load** the definitions from the two files.
2. **Reload** does three things: stop servers that were removed, restart servers whose command, arguments, URL, headers or `env`
   changed, and create clients for new ones.
3. **Autostart** goes through the servers **one at a time** and starts each one that is `stopped` or `error`.
4. A **URL server with no `Authorization` header** is not started. It is set to `needsAuth` ("Needs authentication") and skipped.
   [source] and one test: a URL entry produced no log line in 5 minutes [observed]
5. **Start a stdio server:** spawn the command, then do the handshake. **Start a URL server:** send an HTTP POST, then the handshake.

## 4.5 The handshake [source], measured on the wire [observed]
![handshake](diagrams/png/05-mcp-handshake-sequence.png)

Diagram source: [05-mcp-handshake-sequence.mmd](diagrams/05-mcp-handshake-sequence.mmd)

1. Puku sends `initialize` ("hello, I speak protocol 2025-03-26").
2. If the server answers, Puku sends `notifications/initialized`, then asks `tools/list` and `resources/list`. The server is now
   **connected**.
3. If there is **no answer within 30 seconds**, Puku tries `initialize` again with the older protocol `2024-11-05`, and waits another 30 seconds.
4. If that also fails, Puku logs `connect failed ... MCP RPC timeout: initialize`. That is why the failure appears about **60 seconds** after the start
   (measured: 59.9 s).

The two `initialize` messages were captured byte for byte.

## 4.6 The states a server can be in [source, simplified by me]
![states](diagrams/png/06-mcp-status-states.png)

Diagram source: [06-mcp-status-states.mmd](diagrams/06-mcp-status-states.mmd)

| State | Meaning |
|---|---|
| `disabled` | Turned off |
| `initializing` | Known, not started yet |
| `connecting` | Starting or in the handshake |
| `connected` | Handshake done, tools listed |
| `needsAuth` | A URL server that needs a sign-in or a valid token |
| `error` | The connection failed. The message is in the log |
| `stopped` | Stopped, or the process exited |

The arrows in the diagram are my summary of the code, not a copy of it.

## 4.7 Why a server connects
Everything below must be true:
1. The config file is valid JSON and has the right shape.
2. The command exists and starts (or the URL is reachable and has credentials).
3. The server **reads messages the way Puku writes them**. Today that means it must accept the `Content-Length: N\r\n\r\n{json}` style
   (or the server has a shim that converts it).
4. It answers `initialize` within 30 seconds.
5. It then answers `tools/list`.

## 4.8 Why a server fails, and how to tell which
![why it failed](diagrams/png/07-mcp-why-it-failed.png)

Diagram source: [07-mcp-why-it-failed.mmd](diagrams/07-mcp-why-it-failed.mmd)

| What you see | Most likely cause | Evidence | Do this |
|---|---|---|---|
| `MCP RPC timeout: initialize` after about 60 s | The server runs but waits for a newline that never comes | **Observed** with 7 servers; [finding 003](../findings/003-mcp-client-sends-content-length-frames-to-stdio-servers.md) | Test the server by hand (4.10). Use a server or shim that accepts Content-Length |
| Same message, but the command is wrong or missing | Puku hides "command not found" behind a timeout | **Observed**; [finding 008](../findings/008-missing-command-reported-as-timeout.md) | Run the command in a terminal first |
| `Cannot read properties of undefined (reading 'request')` | The server **exited** while connecting | **Observed**; [finding 006](../findings/006-server-exit-during-handshake-reported-as-typeerror.md) | Run the command by hand and read its error |
| Nothing in the log, status "Needs authentication" | A URL server with no `Authorization` header is skipped | **Observed + source** | Add a header or sign in |
| `needs-auth` or a 401 | Missing or expired credentials | **Source** | Sign in or paste a new token |
| `MCP HTTP 4xx` or `5xx` | The URL answered with an error | **Source**, not tested | Open the URL outside Puku |
| Nothing at all, not even a failure | The file was not reloaded, or the server is queued behind one that is hanging (see 4.9) | **Observed** | Wait 60 s per hanging server; check the reload line (needs verbose mode) |

## 4.9 "Connected in the tries": retries and waiting
There are three kinds of repeat. They are easy to confuse.

1. **Inside one connect attempt:** `initialize` is sent for up to two protocol versions, 30 s each. [source, observed]
2. **After a failure:** there is **no timer** that tries again. A failed or stopped server is tried again when Puku **reloads** (you changed
   an MCP config file) or when you press Start. [source: `autostartAll` restarts servers in `stopped` and `error`]
3. **Order:** servers are started **one at a time**. A hanging server holds up every server after it by about 60 s. [observed]
   Measured: the second of two servers began 0.14 s after the first one failed.

![serial startup](diagrams/png/08-mcp-serial-startup.png)

Diagram source: [08-mcp-serial-startup.mmd](diagrams/08-mcp-serial-startup.mmd) · evidence: [finding 007](../findings/007-mcp-servers-start-one-at-a-time.md)

This explains something I saw early on: after adding a server, its tools sometimes appeared only **minutes** later. It was waiting
behind another server's 60-second timeouts, or for the next reload. That is my reading of the timings, **[inferred]**.

## 4.10 What happened in this project, as an example
| Step | What happened | Result |
|---|---|---|
| 1 | I wrote an MCP server that read one JSON message per line (what the MCP spec says) | Puku: `MCP RPC timeout: initialize`, three times |
| 2 | I read Puku's code: it writes `Content-Length` headers, no newline | Cause found |
| 3 | I made the server accept **both** styles and answer in the style it received | Puku connected and the 8 tools appeared |
| 4 | Later, a controlled test changed only the framing in front of an unmodified SDK server | Pass-through: timeout. Converted: handshake finished |

![the framing problem](diagrams/png/09-framing-bug-sequence.png)

Diagram source: [09-framing-bug-sequence.mmd](diagrams/09-framing-bug-sequence.mmd)

## 4.11 How to check your own server in two minutes
Send the server a newline message, then Puku's style, with stdin held open:
```bash
INIT='{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"t","version":"0"}}}'

# 1) the standard way: should print a result at once
( printf '%s\n' "$INIT"; sleep 3 ) | node server.js

# 2) the way Puku sends it: a server that follows the spec prints nothing
( printf 'Content-Length: %d\r\n\r\n%s' "${#INIT}" "$INIT"; sleep 3 ) | node server.js
```
If 1 answers and 2 does not, Puku will time out on that server today.
To see Puku's own view, read the newest `puku-mcp.log` ([document 6](06-where-things-live.md)). By default the log shows failures only. The code
prints more (reloads, starts, "connected") when the environment variable `PUKU_MCP_VERBOSE=1` is set before launching Puku. **[source, not tried]**

## 4.12 Not covered
URL servers that need OAuth through Puku's proxy (`proxyClient.ts`, `proxyOAuth.ts`), MCP resources and prompts beyond the two list calls, the
Marketplace catalog (`catalogMap.ts`), and what the UI shows for each state.
