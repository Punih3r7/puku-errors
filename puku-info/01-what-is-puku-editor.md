# 1. What Puku Editor is

## In one paragraph
Puku Editor is a desktop code editor built on the VS Code code base, with an AI agent built in. You chat with the agent, and it
reads and edits files, runs commands and calls tools for you. The AI models run on Puku's servers, not on your computer.

## Facts
| Fact | Evidence |
|---|---|
| Name and version: `Puku Editor` 1.110.29, stable, commit `6dbf3ef725ca...`, built 2026-12-22 | [source] `product.json` |
| Command name `puku`, user data folder `.puku` | [source] `product.json` (`applicationName`, `dataFolderName`) |
| Built on VS Code: it ships the standard VS Code built-in extensions (git, typescript, python, ...) and VS Code style config files | [source] 74 folders in `extensions/`; `~/.puku/argv.json` |
| Two windows styles: the normal editor, and an "agents" window with chat, a repositories list and a Browser pane | [observed] UI; both bundles exist under `out/vs/workbench/` |
| The editor talks to Puku's server over HTTPS with a bearer token for your plan, models and usage | [source] `GET /puku/v1/subscription` in the workbench bundle |
| The model picker showed `Opus 4.8 Auto` and `Puku-ai 2.8 Auto` | [observed] UI |

## The Puku-specific extensions
Out of 74 bundled extensions, six are Puku's own:

| Extension | What it does (from its `package.json`) |
|---|---|
| `puku-editor` v1.110.29 | The main one. 43 language-model tools, 72 commands, 126 settings. Its description says "AI-powered code editor with GLM model support via Z.AI" |
| `puku-agent-exec` | "Agent hands: read, edit, shell, patch (orchestrator-routed tools)" |
| `puku-mcp` | The MCP host: starts and talks to MCP servers. See [document 4](04-mcp-how-it-connects.md) |
| `puku-browser-automation` | "Built-in Browser Tab MCP server". Its tools only call `puku.browserView.*` |
| `puku-retrieval` | "Agent eyes": fast grep with a ripgrep fallback. Semantic indexing is described as not included |
| `puku-remote-ssh` | Connect a Puku window to another machine over SSH |

## Picture
![architecture](diagrams/png/01-puku-architecture.png)

Diagram source: [01-puku-architecture.mmd](diagrams/01-puku-architecture.mmd)

## Not found
- How models are chosen on the server side, and which provider serves "Auto".
- The server's source (only the editor is installed here).
