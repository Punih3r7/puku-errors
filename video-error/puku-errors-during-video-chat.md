# Errors Puku hit while working on the video (from its own chat log)

- **Date:** 2026-12-29
- **Chat:** the Puku chat working in `project/` (model: `deepseek-flash`, about 12,300 log events). It is the chat that built the Raft Chaos Arena videos.
- **Source:** `~/.config/Puku/puku-chat-progress.sqlite`, read-only, while the chat was running. Nothing in the editor or the project was touched.
- **Counts:** 142 tool calls, 5 tool errors, 16 shell commands that did not end in success, 3 automatic context summarisations.

## Summary

| # | What happened | Count | Kind |
|---|---|---:|---|
| P1 | `create_file` refused: a different file already exists | 4 | Puku tool error |
| P2 | Puku was blocked from writing outside the open project | 1 | Puku permission rule |
| P3 | Shell command denied by the permission policy (`kill`/`pkill` of its own server) | 1 | Puku permission rule |
| P4 | A 10-minute video render was aborted about 26 seconds before the end | 2 aborted | Puku shell tool |
| P5 | Shell calls that stayed in state `running` and never reported completion | 4 | Puku shell tool |
| P6 | The agent's own edits broke a script (syntax or "substring not found") | 4 | Agent mistake, repeated |
| P7 | Other failed commands (missing file, `timeout` kill, `ffmpeg` input) | 4 | Agent mistake / environment |
| P8 | Context summarised three times in one video job | 3 | Context limit |

## P1 - `create_file` refuses to replace an existing file (4 times)

```text
Error (file_exists): A different file already exists: .../project/.verify/video/record.mjs.
No write was performed. Read it and use an edit tool. Use overwrite: true only when ...
```

Same error for `scenes.js` and `script.md` (arena) and `script.md` (lantern). The tool does the safe thing, but the agent tried to create the same files again each time, so it did not know they already existed (a symptom of P8: after context was summarised it forgot what it had written).

## P2 - writes outside the open folder are blocked

```text
Error (permission_denied): Path "/home/punisher/.puku/skills/subclip-video-editor" is outside the
active workspace (.../project). Use a path inside this project. Do not retry this path through shell ...
```

The agent tried to install a "skill" into `~/.puku/skills`. This is the same rule I hit in the benchmark when writing `qwen-result.json` next to the repo. It is a sensible guard, but the message tells the agent not to retry through the shell, so work that legitimately needs a file outside the folder has to be moved by the user.

## P3 - the agent cannot stop the server it started

```text
outcome: denied
. To stop your own server, use await_shell with stop:true and the background terminal id returned to this run.
```

`kill <pid>; pkill -f "playwright_chromium..."` was denied. This matches the leftover demo web server (`http.server 8765`) still running after the work: the agent could not stop it with `kill`, and the process was started in a way that did not give it a terminal id to stop.

## P4 - a render was aborted just before it finished (2 aborted)

`npx --yes explainroo render videos/lantern ...` was aborted at `frames 5658/5900 (9.4 fps, about 26s left)`, and an earlier `record.mjs` run was aborted the same way. About 10 minutes of rendering was thrown away, and the command was started again. The log does not say who aborted it (stop button, a timeout, or a new prompt interrupting the run).

## P5 - shell calls stuck in `running` (4)

Four calls (`record.mjs`, `explainroo render` twice, and a `tool-results` read) never got a completion event and were later followed by a new command. Long jobs run in the background and nothing tells the agent or the user that one has finished or died; the agent has to poll with `await_shell`.

## P6 - the agent's own edits broke the recorder (4)

```text
SyntaxError: Unexpected token ']'      at checkSyntax (node:internal/main/check_syntax:84:5)
SyntaxError: Unexpected token '}'
ValueError: substring not found        (python heredoc patch, twice)
```

The agent patched `record.mjs` with `python3 - <<PY ... str.replace` scripts. When the search text was not found, or the replacement left unbalanced brackets, it failed. The earlier review notes the same pattern: a `str.replace` without a count once duplicated a block 39,606 times and destroyed the file, which Puku then had to rebuild. The built-in edit tools (`replace_string_in_file`) were used only 5 times against 18 `create_file` and many shell patches.

## P7 - other failures

| Command | Result |
|---|---|
| `ffmpeg -i bed.wav ...` in `/tmp/raft-video` | `Error opening input file bed.wav: No such file or directory` (and the shell still reported `exit=0` because of the trailing `echo`) |
| `ls /tmp/vu-probe.png` after `timeline_view.py` | exit 2, the image was never written |
| `timeout 300 npx tsx src/experiment.ts` | exit 143, killed by its own 300 s timeout |
| first `grep -n "name: 'outro'" ... record.mjs` | exit 1, pattern not found |

## P8 - context summarised 3 times

The chat shows `pukuSummarization ... summary_plus_truncation` three times in one video task (log positions 214461, 338650 and 345688). After each one the agent repeated work (P1) and lost track of ports and files it had started (P3).

## Also noted while reading the log

- `fetch_webpage` was called 4 times with an empty `query` field in the log, so the log does not show which URLs were fetched.
- The render step runs `npx --yes explainroo ...`, which downloads and runs an npm package without pinning a version or asking. This is a supply-chain risk and belongs with the vulnerability review in `vulnerability-review.md`.

## Not covered

I only read events up to the moment I looked; the chat was still running. Counts for tool errors come from the log's `isError` flag and shell `outcome`/`exitCode`, so errors the agent hid inside `echo exit=0` or `| tail` are undercounted (P7 shows one).

## Update 2026-12-29 08:38 (check every 10 minutes)

Log positions 351,787 to 362,822 (about 11,000 new events; the chat was still working, last event 2 s earlier).

| What | Detail |
|---|---|
| New P1 case (now 5 in total) | `create_file` refused again for `project/games/arena-shooter/test/smoke.mjs`: "A different file already exists ... Read it and use an edit tool." The agent keeps trying to create files it already wrote. |
| New P5 case (now 5 in total) | A render started with `npx --yes explainroo render ...` stayed in state `running` with no completion event. |
| New work area | The chat moved on to a new folder, `project/games/arena-shooter/`. It is not covered by the first vulnerability review, so I will scan it when the chat finishes. |
| Context summaries | none new in this window |

## Update 2026-12-29 08:58

Log positions 367,782 to 372,613. The last chat event was 187 s before the check, so the editor was close to idle.

| What | Detail |
|---|---|
| New error type, **P9** | `apply_patch` failed with `Error (invalid_arguments): Incomplete patch. The last received line was "       }`,". No files changed. Send a smaller complete hunk ending with *** End Patch on its own line, or use replace_string_in...` |

**P9 - truncated patch.** The patch the model sent was cut off in the middle of a line, so the tool rejected the whole patch and changed nothing (the safe outcome). Large patches are the likely cause: the model's output was cut before it finished, and the agent has to notice the error and resend a smaller hunk. Together with P1 and P6 it shows the agent's file-editing step is its weakest part in this job.

## Update 10:46 (20-minute check)

Puku is working again. New events since the last check:

- **P10 read_file refused (oversize image):** "Render a smaller project PNG or JPEG (up to 2 MiB) and read that preview." The agent tried to read an image over the 2 MiB limit.
- **P11 read_file outside workspace:** `/tmp/tide@26.jpg` was blocked (permission_denied). Same class as P2: the agent writes previews to /tmp and then cannot read them back.
- **P12 shell call stuck `running`:** `npx --yes explainroo render ...` (also the unpinned-package risk V7).
- **P8 again:** the context was summarised once more.

Security re-scan: no new secrets, no eval/innerHTML. V6 is still open (.verify/ and the mp4s are untracked and not gitignored).

## Update 11:26 (20-minute check)

- **P11 again:** `read_file` on `/tmp/gp.png` was blocked as outside the workspace (permission_denied). The agent keeps writing screenshots to /tmp and then cannot read them.
- **P5/P12 again:** `node .verify/gameplay/record.mjs 150` was left stuck in `running` (no exit code).

The editor has been idle for about 7 minutes. No new vulnerabilities: no source files changed, no secrets. V6 is still open.

## Update 11:46 (20-minute check)

- **P13 broken output video:** `ffprobe` on `docs/arena-shooter-gameplay.mp4` failed with "Invalid data found when processing input" (exit 1). The file is unreadable, probably because the `record.mjs` run (the one stuck in `running` at 11:26, see P5/P12) never finalised it. The agent was checking whether `record.mjs` was still alive when this happened.

The editor is active again (idle 104 s). No new vulnerabilities: no source files changed, no secrets. V6 is still open.

## Update 15:26 (20-minute check)

Puku is working again after about 3 hours 20 minutes idle (the last event before this was at 12:06).

- **P14 reading output of a running command:** a tool call was refused with "The preceding command is still running. Wait for its completion before reading its output files." The agent tried to read the output files of `npx --yes explainroo render` before the render finished (same render that appears as P12).
- **P12 again:** the `explainroo render` shell call is `running` with no exit code.

No new vulnerabilities: no source files changed and no secrets. V6 is still open.

## Update 21:46 (20-minute check)

Puku is working again (last event 4 s before the check). Five new tool errors:

- **P11 again (4×):** `read_file` blocked as outside the workspace (permission_denied) on `/home/punisher/.puku/skills/video-use/SKILL.md`, `/tmp/xp/explainer-sheet.jpg`, `/tmp/xp/gameplay-sheet.jpg` and `/home/punisher/.npm/_npx/.../explainroo/docs/product-demos.md`. The agent keeps reading skill docs, npm packages and /tmp previews that the workspace sandbox does not allow.
- **P15 attachment too large:** `read_context_artifact` failed with "File exceeds the 16 MiB attachment read limit. Attach a smaller excerpt." The agent tried to attach a large file (probably a video or contact sheet) as context.

Note: the first P11 hit shows the chat uses a `video-use` skill from `~/.puku/skills`, so some of these videos may have been made with that skill.

No new vulnerabilities: no source files changed and no secrets. V6 is still open.
