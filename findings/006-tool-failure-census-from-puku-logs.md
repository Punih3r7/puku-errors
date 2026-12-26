# 006 — Census of every tool failure in Puku's logs: 19, all of them harmless refusals

- **Status:** measured from Puku's own logs on the author's machine (not self-reported by the agent)
- **Severity:** low. Worth knowing because the safe-failure behaviour is what makes unattended runs viable
- **Puku version:** 1.110.29. Models: Opus 4.8 Auto for most of the work; the log does not record the model per call
- **Data:** [`data/tool-failures.json`](../data/tool-failures.json) (19 rows, home path replaced by `~`)

## Method
`~/.config/Puku/logs/*/window1/` contains `[tool] end FAIL (Nms)` records from `puku-agent-exec`. The same failure is written
to several log files, so I de-duplicated by `toolCallId`: 19 unique failures between 2026-12-24 15:59 and 2026-12-25 22:48 UTC (a 31-hour window of wall-clock time; the agent was not working the whole time).

![census](../screenshots/006-tool-failure-census.png)

| Tool | Error code | Count |
|---|---|---|
| create_file | file_exists | 11 |
| apply_patch | invalid_arguments | 3 |
| multi_replace_string | invalid_arguments | 3 |
| replace_string | invalid_arguments | 1 |
| create_file | permission_denied | 1 |

## What the failures look like
- **file_exists (11):** the agent tried to create a file that was already there. The tool refused ("No write was performed. Read it
  and use an edit tool. Use overwrite: true ..."). Good guard. Most likely the agent did not check whether the file existed first, but the log does not show its reasoning.
- **invalid_arguments (8):** the edit's old text or context was not found, or matched more than once. Messages say "No edit
  applied" or "Preflight failed; no files changed". Multi-replace is all-or-nothing: one bad block cancels all four.
- **permission_denied (1):** the agent tried to write `/tmp/pw-smoke.mjs`, outside the workspace. Blocked, and the message told
  it not to retry through another route. This is the sandbox doing its job.

Failures took 2 to 80 ms; none was a timeout or crash.

## Things that are actually editor issues
1. **The log truncates the message at about 160 characters** while reporting `messageLen: 161`. For multi-replace, the cut
   lands before the reason ("oldString ..."), so the log alone cannot tell you why block 3 failed.
2. **Each failure is logged twice** (`end FAIL` and `error detail`) in the same file and again in a second log, which makes a
   raw `end FAIL` count 2x too high (38 lines for 19 real failures; 4 log lines per failure if the `error detail` lines are counted too).
3. **No success counter is logged at `info` level,** so a failure *rate* cannot be computed from the logs. Only the count.

## What I am not claiming
- Not a failure rate, since successes are not logged.
- Not proof the edit tools are buggy: most of these look like the model quoting text that was not in the file.
- Only my machine, one project, 19 events.
