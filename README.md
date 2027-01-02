# puku-errors

Findings about Puku Editor (v1.110.29) collected while building a Raft + AI Chaos Monkey project.

Each finding is one file in `findings/` named `NNN-short-title.md` with: what was asked, what Puku did, what was expected, model used, how often it repeats, severity.

Scope: reliability and behavior of the editor on the author's own machine. No attacks on third-party systems. Anything security-relevant is reported privately to the maintainers first.

**New: [puku-info/](puku-info/README.md)** — everything about Puku Editor 1.110.29 (parts, context window, limits, tools) and a plain-language guide to how MCP connects and why it fails, with 9 diagrams.

## Audit summary (cross-checked against logs, source and data)

![summary](screenshots/00-summary.png)

| # | Claim | How it was checked | Confidence |
|---|---|---|---|
| 001 | Edit tools failed on "stale context" | Exact text found in Puku's log (15:59:06 UTC); cause of the mismatch not isolated | High that it happened, unknown why |
| 002 | 21 agent mistakes, 1 editor failure | Tally of the agent's own bug log; categories are my judgement | Medium: self-reported |
| 003 | MCP client sends Content-Length frames, stdio server times out | Source read, 3 log timeouts, before/after repro, **seven servers (TypeScript, Python, C#, Go) fail to connect in Puku, and a controlled A/B with the exact bytes shows framing is the cause** | High |
| 004 | 19 tool failures, all safe refusals | Counted from Puku's logs, de-duplicated by call id, data file included | High (count); no failure rate possible |
| 005 | Harmless startup `[error]` noise | Counted from logs; cause of the 400 unknown | Medium: low impact |
| 006 | A server that exits during connect is reported as a TypeError | Reproduced with `node -e "process.exit(3)"`; mechanism read from `client.ts` | High (reproduced); low-medium impact |
| 007 | Servers start one at a time; a hanging one delays the rest by about 60 s | Two timed tests plus the `autostartAll` source | High (measured); fixed by Puku and verified by me |
| 008 | A missing command is reported as a 60 s timeout | One repro; mechanism inferred from the source | Medium-high |
| 009 | Asking for a skill in words never loads it: the read tool refuses the skill file as "outside the active workspace"; the `/` menu route works | Puku log (3 of 3 plus 1 earlier), stored chat records, 3+3+3 controlled runs | High (happens); medium on bug vs design |
| 010 | The red "reconnecting, Retry Send" banner stayed up 14+ minutes while the agent was editing; the queued message then sent itself | Two screenshots, file modification times, no "reconnect" line in the logs | High (happened); low on cause |
| 011 | A hung test command held the turn ~10 min; one failing check held it 1h37 until I interrupted | Process list (573 s), screenshots, file times | High (happened); agent behavior, not a crash |
| 012 | Third-person camera goes ~15 m under the ground when looking down; Puku's own 34-check playtest never tried it | Measured camera vs ground heights, 3 screenshots | High (measured); medium on cause of the miss |
| 013 | The player character faces backwards (face toward the camera while walking away) | Code lines + marked screenshot from Puku's own run | High (code and screenshots agree); fixed by Puku after my prompt |
| 014 | New car model only on parked/player cars; traffic cars still the old boxy model; a slab sticks out at the front | Code (`life.js` vs `vehicles.js`) + marked screenshot | High (code); look is a judgement; fixed by Puku after my prompt |
| 015 | "Couldn't reach the model" stopped a long build until a human pressed Try again; my own network was fine | Marked screenshot, ping and github check | High (happened); cause unknown |
| 016 | The plan counter stayed at "1/7" for the whole 1h45m build | 11 screenshots over 1h40m, marked screenshot | High (happened); low impact |
| 017 | At game start the player stands inside the chosen car (0 m apart); camera pushed in | Measured positions in the running game + marked screenshot | High (measured); fixed by Puku after my prompt |
| 018 | After a network error the "reconnecting" banner blocked sending for ~4 min; the send button and Retry did nothing, Enter worked | 3 screenshots, timestamps | High (happened); cause unknown |
| 019 | New lobby shows raw `<span ...>` HTML text on the bike colour buttons | Puku's own screenshot (marked) + the code line | High (screenshot and code agree); fixed by Puku (names now shown twice) |
| 020 | In Puku's Days Gone screenshots the pistol is a giant block (~25% of screen), help text overlaps the fuel bar, the bike clips through a bench | Three of Puku's own screenshots, marked | High (visible); not played; mostly fixed by Puku, bike-log overlap remains |
| 021 | `freaker-horde.png` shows no horde (same view as `bike.png`) | Puku's screenshot vs its report, marked | High (screenshot); fixed and verified by me (40 chasing) |
| 022 | At start three freakers are already chasing from 4 m (look like a dark panel and white slab next to the camera); bike still overlaps a log | Running-game measurement (HUD hidden) + marked screenshots | High (measured); fixed by Puku and verified by me |

None of these is a confirmed security vulnerability. (One open question, whether Puku asks before launching commands from a project's `.puku/mcp.json`, is in [puku-info/05](puku-info/05-limitations-and-gotchas.md), row 8.) 003 is the only one with a plausible product-level defect. It is now confirmed on the official SDK server and is ready to report privately to the maintainers.

## Index


| # | Finding | Evidence |
|---|---|---|
| 001 | Edit tools fail on stale context | log text + screenshot |
| 002 | Agent error profile over a 3-hour build | chart |
| 003 | MCP client sends Content-Length frames | log, repro, screenshots |
| 004 | Census of all 19 tool failures | [data/tool-failures.json](data/tool-failures.json), chart |
| 005 | Startup and background error noise | log lines |
| 006 | Server exit reported as a TypeError | repro, source, screenshot |
| 007 | MCP servers start one at a time (60 s head-of-line delay) | timestamps, source, screenshot |
| 008 | Missing command reported as a 60 s timeout | repro, screenshot |
| 009 | Skill files blocked by the workspace boundary; "use the X skill" never loads | log, stored records, 9 timed runs, screenshot |
| 010 | "Puku is reconnecting" banner stays up 14+ minutes while the agent works | 2 screenshots, file times, log search |
| 011 | Agent waited 10 min on a hung command and spent 1h37 on one failing check | process list, screenshots, timeline |
| 012 | Game camera goes under the ground when looking down; own tests missed it | measured heights, screenshots |
| 013 | Player character faces backwards in third person | code, marked screenshot |
| 014 | Two car models on one street (traffic cars not updated) | code, marked screenshot |
| 015 | "Couldn't reach the model" stopped the build; needed a manual Try again | marked screenshot, my network check |
| 016 | Plan counter stuck at 1/7 for a 1h45m build | 11 checks, marked screenshot |
| 017 | Player spawns inside the chosen car | measured positions, marked screenshot |
| 018 | "Reconnecting" banner blocks sending for minutes after a network error | screenshots, timeline |
| 019 | Lobby colour buttons show raw HTML | marked screenshot, code |
| 020 | Giant pistol block, HUD text over fuel bar, bike clipping | marked screenshot |
| 021 | Horde screenshot shows no horde | marked screenshot vs report |
| 022 | Freakers already chasing 4 m from the spawn; bike-log overlap | measured positions, marked screenshots |

Raw data lives in `data/`, images in `screenshots/`. Images that are renderings of captured text, not window captures, say so in the finding.
