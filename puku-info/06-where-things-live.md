# 6. Where things live

## Install (read-only) [observed]
| Path | What it holds |
|---|---|
| `/opt/puku-editor/` | The installed editor (`/opt/puku-editor/puku` is the program) |
| `/opt/puku-editor/resources/app/product.json` | Name, version, commit, data folder name |
| `/opt/puku-editor/resources/app/extensions/` | 74 bundled extensions; the Puku ones are `puku-editor`, `puku-agent-exec`, `puku-mcp`, `puku-browser-automation`, `puku-retrieval`, `puku-remote-ssh` |
| `.../extensions/puku-mcp/src/*.ts` | TypeScript source of the MCP host, readable |
| `.../extensions/puku-editor/dist/extension.js` | The main extension, one 22 MB bundle (contains `contextLimits.ts`) |
| `.../resources/app/out/vs/workbench/` | The workbench bundles (UI, subscription fetch) |

## Your data [observed]
| Path | What it holds |
|---|---|
| `~/.config/Puku/logs/<launch time>/` | One folder **per launch** |
| `.../window1/renderer.log` | UI-side log: auth, subscription, tool failures |
| `.../window1/puku-mcp.log` | MCP: connect failures (and more in verbose mode) |
| `.../window1/exthost/...` | One log per extension, including `puku-agent-exec` (every `[tool] end FAIL` line) |
| `~/.puku/argv.json` | Startup flags (VS Code style) |
| `~/.puku/skills-puku/` | Installed skills |
| `~/.puku/mcp.json` | Your user MCP servers (does not exist until you create it) |
| `<project>/.puku/mcp.json` | MCP servers for one project |
| `<project>/puku.md` | Instructions the agent reads for that project |

## Reading the logs
- A line looks like `[2026-12-26 14:15:14.010] [WARN] [client] connect failed`, followed by indented JSON.
- Times inside the brackets are **UTC**. The time at the start of the line is local time.
- The MCP logger redacts keys named like `token`, `secret`, `password`, `authorization`, `api key`, `cookie`, `headers` and `env`,
  and keeps only the host of a URL. [source]
- Before sharing a log, read it. It can contain file paths, your user name and your account's plan details.

## Useful one-liners
```bash
# newest MCP log
ls -td ~/.config/Puku/logs/*/ | head -1
tail -f "$(ls -td ~/.config/Puku/logs/*/ | head -1)window1/puku-mcp.log"

# every failed tool call in all logs
grep -rIh "\[tool\] end FAIL" ~/.config/Puku/logs | head
```

## Settings screens [observed]
Gear icon at the bottom left of the agents window. Pages: General, Appearance, **Plan & Usage**, **Agents** (run mode, allowlist), **Models**,
Source Control, Browser & Network, and a link to the Docs.
