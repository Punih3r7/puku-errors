# puku-errors

Findings about Puku Editor (v1.110.29) collected while building a Raft + AI Chaos Monkey project.

Each finding is one file in `findings/` named `NNN-short-title.md` with: what was asked, what Puku did, what was expected, model used, how often it repeats, severity.

Scope: reliability and behavior of the editor on the author's own machine. No attacks on third-party systems. Anything security-relevant is reported privately to the maintainers first.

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

None of these is a security vulnerability. 003 is the only one with a plausible product-level defect. It is now confirmed on the official SDK server and is ready to report privately to the maintainers.

## Index


| # | Finding | Evidence |
|---|---|---|
| 001 | Edit tools fail on stale context | log text + screenshot |
| 002 | Agent error profile over a 3-hour build | chart |
| 003 | MCP client sends Content-Length frames | log, repro, screenshots |
| 004 | Census of all 19 tool failures | [data/tool-failures.json](data/tool-failures.json), chart |
| 005 | Startup and background error noise | log lines |
| 006 | Server exit reported as a TypeError | repro, source, screenshot |

Raw data lives in `data/`, images in `screenshots/`. Images that are renderings of captured text, not window captures, say so in the finding.
