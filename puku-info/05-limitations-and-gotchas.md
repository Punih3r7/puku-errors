# 5. Limitations and gotchas

Each row says how sure I am. **Verified** means I reproduced it or measured it. **Source** means I read the code but did not run
that path. Findings are in [../findings](../README.md).

## MCP
| # | Gotcha | Evidence | More |
|---|---|---|---|
| 1 | Puku writes every stdio message as `Content-Length: N\r\n\r\n{json}` with no newline, so spec-following servers never answer `initialize` | **Verified**: 7 servers in 4 languages, captured bytes, controlled A/B | [finding 003](../findings/003-mcp-client-sends-content-length-frames-to-stdio-servers.md) |
| 2 | A server that exits while connecting shows `Cannot read properties of undefined (reading 'request')` | **Verified** | [finding 006](../findings/006-server-exit-during-handshake-reported-as-typeerror.md) |
| 3 | Servers start **one at a time**, so one that hangs delays every server after it by about 60 s | **Verified** (timestamps) | [finding 007](../findings/007-mcp-servers-start-one-at-a-time.md) |
| 4 | A command that does not exist is reported as a 60 s timeout, not "command not found" | **Verified** | [finding 008](../findings/008-missing-command-reported-as-timeout.md) |
| 5 | A URL server with no `Authorization` header is **not tried**. It is marked "Needs authentication" with no network call and no log line | **Verified** with one test entry (no log line in 5 minutes) and **Source** (`autostartAll`) | [doc 4](04-mcp-how-it-connects.md) |
| 6 | A failed server is not retried on a timer. It is tried again only on the next reload (a change to an MCP config file) or a manual Start | **Source** (`autostartAll` restarts `stopped` and `error` servers) | [doc 4](04-mcp-how-it-connects.md) |
| 7 | Successful connections are not logged, only failures. The code logs "connected" and "reload" lines only when verbose mode is on (`PUKU_MCP_VERBOSE=1`) | No success line seen in the log (**observed**); the verbose switch is **source** only, I did not restart Puku to try it | [doc 6](06-where-things-live.md) |
| 8 | Servers from `.puku/mcp.json` and `~/.puku/mcp.json` were started with no approval step that I saw | **Observed**, and consistent with Settings → Agents → Execution and Approvals showing **Run Mode: Run Everything** with an empty command allowlist (I do not know if that is the default or was chosen). I found no approval logic in `puku-mcp/src`, and I did not check whether Run Mode also covers MCP server launches. **Not a confirmed vulnerability.** Worth checking before opening an untrusted repository | [doc 3](03-tools-skills-and-extensions.md) |

## Logs
| # | Gotcha | Evidence |
|---|---|---|
| 9 | Tool-failure messages are cut at about 160 characters, which hides the reason | **Verified** ([finding 004](../findings/004-tool-failure-census-from-puku-logs.md)) |
| 10 | Each tool failure is written twice or more, and successes are not logged, so no failure rate can be computed | **Verified** |
| 11 | Harmless `[error]` lines at startup (`PukuLoginRequired`, a tunnel config line, a 400 with no Authorization header) | **Verified** ([finding 005](../findings/005-startup-and-background-errors-in-the-log.md)) |

## Context and models
| # | Gotcha | Evidence |
|---|---|---|
| 12 | If the server omits a model's limits the editor falls back to 8,192 prompt and 4,096 output tokens | **Source** |
| 13 | The 300,000 window and the thresholds are the editor's constants; the server may use different limits per model | **Source** |
| 14 | A new chat may start on the default model, not the one you picked last | **Observed** once |

| 12a | Two components define compaction thresholds: 210,000 tokens in the stored chat stats, 240,000 in the extension's constants | **Observed** and **source** | [doc 2](02-models-context-and-limits.md) |
| 12b | Only two of the four models have a measured context window (300,000 for Opus 4.8 and Puku-ai 2.8). Puku-ai 2.7 and DeepSeek-Flash are unknown | **Observed** | [doc 8](08-model-comparison.md) |
| 12c | Usage is counted in requests per model and window; what counts as one request is not documented in the UI | **Observed** | [doc 7](07-usage-and-plan.md) |

## Agent behaviour (the model, not the editor)
| # | Gotcha | Evidence |
|---|---|---|
| 15 | Most errors in a 3-hour build were the model's: wrong tests, wrong assumptions, an overstated claim. Only 1 of 21 was an editor tool failure | [finding 002](../findings/002-agent-error-profile-over-a-3-hour-unattended-build.md) (self-reported) |
| 16 | An unattended run needs a supervisor: Puku stops when it asks you something, and a fresh chat is needed for each queued job | **Observed** |
| 17 | A skill asked for in words ("use the review skill") is not loaded: the read tool refuses the skill file as outside the workspace, and the chat shows no error. The `/` menu route works | **Observed** ([finding 009](../findings/009-skill-files-blocked-by-the-workspace-boundary.md)) |
| 18 | A new chat's model is not reliable: most new chats showed Puku-ai 2.8, one showed the previous chat's Opus 4.8 | **Observed** (4 chats) |

## What I did not test
Rust and Java MCP servers, URL-based (HTTP) MCP servers that need OAuth, other operating systems, other Puku versions, plan
limits (they come from the server and I could not see them), and hooks.
