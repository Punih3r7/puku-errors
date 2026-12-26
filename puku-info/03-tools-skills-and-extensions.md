# 3. Tools, skills and extensions

## What a "tool" is
The model cannot touch your files by itself. It asks the editor to run a **tool** (read a file, apply a patch, run a command)
and gets the result back. The editor decides whether to run it.

## The 43 built-in tools [source] (`languageModelTools` in the `puku-editor` extension)
| Group | Tools |
|---|---|
| Find and read | `puku_searchCodebase`, `puku_searchWorkspaceSymbols`, `puku_listCodeUsages`, `puku_findFiles`, `puku_findTextInFiles`, `puku_readFile`, `puku_listDirectory`, `puku_readProjectStructure`, `puku_getDocInfo`, `puku_getSearchResults` |
| Edit files | `puku_applyPatch`, `puku_insertEdit`, `puku_replaceString`, `puku_multiReplaceString`, `puku_editFiles`, `puku_createFile`, `puku_createDirectory` |
| Check the project | `puku_getErrors`, `puku_getChangedFiles`, `puku_testFailure`, `puku_findTestFiles`, `puku_getProjectSetupInfo` |
| Plan and ask | `puku_createPlan`, `puku_askQuestion`, `ask_question`, `puku_suggestPlanMode`, `Skill`, `Reflect` |
| Memory and settings | `puku_memory`, `puku_updateUserPreferences`, `puku_toolReplay` |
| Web and GitHub | `puku_fetchWebPage`, `puku_githubRepo`, `puku_openSimpleBrowser` |
| Workspace and editor | `puku_createNewWorkspace`, `puku_installExtension`, `puku_runVscodeCommand`, `puku_getVSCodeAPI` |
| Notebooks | `puku_createNewJupyterNotebook`, `puku_editNotebook`, `puku_runNotebookCell`, `puku_getNotebookSummary`, `puku_readNotebookCellOutput` |

Not in that list, because other extensions supply them:
- **Shell and file execution:** `puku-agent-exec` ("read, edit, shell, patch", routed by an orchestrator). The failures counted in
  [finding 004](../findings/004-tool-failure-census-from-puku-logs.md) come from this layer (`create_file`, `apply_patch`, `replace_string`, `multi_replace_string`).
- **Browser:** `puku-browser-automation`, a built-in MCP server for the Browser pane.
- **Your MCP servers:** see [document 4](04-mcp-how-it-connects.md).

## How edit tools behave when they fail [observed]
Across 19 failures in the logs, every one was a refusal that changed nothing: "No edit applied", "Preflight failed; no files
changed", "No write was performed", "outside the active workspace". `multi_replace_string` is all or nothing: one bad block cancels
all of them. Details in [finding 004](../findings/004-tool-failure-census-from-puku-logs.md).

## Approvals [observed]
Settings → **Agents** has an "Execution and Approvals" section: a **Run Mode** ("Choose how Agents run tools like command execution and file
writes") and a **Command Allowlist** ("Commands that are allowlisted will run automatically"). On this machine Run Mode showed **Run Everything** and the
allowlist was empty. That explains why a long unattended build never stopped for a permission prompt. The same page has a "New Messages" option
(Queue or another behaviour) for messages sent while the agent is working. I did not try the other Run Mode values.

## Skills [observed]
Skills are packaged instructions the agent can load. Installed in `~/.puku/skills-puku/`:
`browser`, `canvas`, `create-rule`, `create-skill`, `migrate-to-skills`, `onboard`, `review`, `split-to-prs`.
The `Skill` tool is how the agent loads one.

## Project rules [observed]
A file named `puku.md` in the project folder is read as agent instructions. In this build it told the agent to write tests first,
keep diffs small, report honestly and log problems in `docs/bug-log.md`. That log is the source of
[finding 002](../findings/002-agent-error-profile-over-a-3-hour-unattended-build.md).

## Not covered
Hooks (the settings exist, I did not study them), the plan mode UI, and the 126 settings one by one.
