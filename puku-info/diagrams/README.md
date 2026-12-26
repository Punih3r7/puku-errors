# Diagrams

Nine diagrams. Each is a PNG you can use anywhere, plus the Mermaid source (`.mmd`). GitHub also renders `.mmd` text pasted into
a ```` ```mermaid ```` block, so the diagrams are easy to edit.

| # | Diagram | Shows | Used in | Files |
|---|---|---|---|---|
| 1 | Puku architecture | Window, extension host, the six Puku extensions, server, MCP servers | [Doc 1](../01-what-is-puku-editor.md) | [png](png/01-puku-architecture.png) · [source](01-puku-architecture.mmd) |
| 2 | Context window budget | 300,000 tokens, reserves, warning, auto-compact and trim points | [Doc 2](../02-models-context-and-limits.md) | [png](png/02-context-window-budget.png) · [source](02-context-window-budget.mmd) |
| 3 | Quota model | Plan, quotas, three windows, one bucket per model | [Doc 2](../02-models-context-and-limits.md) | [png](png/03-quota-model.png) · [source](03-quota-model.mmd) |
| 4 | MCP config to connection | Config files, reload, one-at-a-time autostart, command or URL | [Doc 4](../04-mcp-how-it-connects.md) | [png](png/04-mcp-config-to-connection.png) · [source](04-mcp-config-to-connection.mmd) |
| 5 | MCP handshake | `initialize`, two protocol tries, `tools/list`, the timeout | [Doc 4](../04-mcp-how-it-connects.md) | [png](png/05-mcp-handshake-sequence.png) · [source](05-mcp-handshake-sequence.mmd) |
| 6 | MCP states | disabled, connecting, connected, needsAuth, error, stopped | [Doc 4](../04-mcp-how-it-connects.md) | [png](png/06-mcp-status-states.png) · [source](06-mcp-status-states.mmd) |
| 7 | Why a server failed | Decision tree from the log message to the likely cause | [Doc 4](../04-mcp-how-it-connects.md) | [png](png/07-mcp-why-it-failed.png) · [source](07-mcp-why-it-failed.mmd) |
| 8 | Serial start-up | Measured timeline: servers start one after another | [Doc 4](../04-mcp-how-it-connects.md), [finding 007](../../findings/007-mcp-servers-start-one-at-a-time.md) | [png](png/08-mcp-serial-startup.png) · [source](08-mcp-serial-startup.mmd) |
| 9 | The framing problem | Puku's Content-Length message against a server waiting for a newline | [Doc 4](../04-mcp-how-it-connects.md), [finding 003](../../findings/003-mcp-client-sends-content-length-frames-to-stdio-servers.md) | [png](png/09-framing-bug-sequence.png) · [source](09-framing-bug-sequence.mmd) |

## Preview
![1](png/01-puku-architecture.png)
![2](png/02-context-window-budget.png)
![3](png/03-quota-model.png)
![4](png/04-mcp-config-to-connection.png)
![5](png/05-mcp-handshake-sequence.png)
![6](png/06-mcp-status-states.png)
![7](png/07-mcp-why-it-failed.png)
![8](png/08-mcp-serial-startup.png)
![9](png/09-framing-bug-sequence.png)

## Re-making them
`npm install mermaid@10.9.3`, then load `mermaid.min.js` in a page containing `<pre class="mermaid">…</pre>` and screenshot it with a headless browser.
Facts in the diagrams are checked against the code and logs in [documents 1 to 6](../README.md). The state diagram is my summary of the code.
