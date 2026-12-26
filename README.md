# puku-errors

Findings about Puku Editor (v1.110.29) collected while building a Raft + AI Chaos Monkey project.

Each finding is one file in `findings/` named `NNN-short-title.md` with: what was asked, what Puku did, what was expected, model used, how often it repeats, severity.

Scope: reliability and behavior of the editor on the author's own machine. No attacks on third-party systems. Anything security-relevant is reported privately to the maintainers first.

## Audit summary (cross-checked against logs, source and data)

![summary](screenshots/00-summary.png)

| # | Claim | How it was checked | Confidence |
|---|---|---|---|
| 001 | One "No active subscription" then success | Only a chat screenshot seen earlier; **no log trace** | Low: anecdote |
| 002 | New Chat starts on Puku-ai 2.8, not Opus 4.8 | Observed once; consistent with the build log (prompt 1 ran on Puku-ai 2.8); may be by design | Medium |
| 003 | Edit tools failed on "stale context" | Exact text found in Puku's log (15:59:06 UTC); cause of the mismatch not isolated | High that it happened, unknown why |
| 004 | 21 agent mistakes, 1 editor failure | Tally of the agent's own bug log; categories are my judgement | Medium: self-reported |
| 005 | MCP client sends Content-Length frames, stdio server times out | Source read (`jsonrpc.ts` `encodeFrame`, `client.ts` write), log shows 3 timeouts, repro run before/after fix | High on our server; **not tested on a third-party server** |
| 006 | 19 tool failures, all safe refusals | Counted from Puku's logs, de-duplicated by call id, data file included | High (count); no failure rate possible |
| 007 | Harmless startup `[error]` noise | Counted from logs; cause of the 400 unknown | Medium: low impact |

None of these is a security vulnerability. 005 is the only one with a plausible product-level defect, and it needs a third-party server test before it is reported to the maintainers.

## Index

| # | Finding | Evidence |
|---|---|---|
| 001 | Subscription error, then success | self-observed |
| 002 | Model not kept across New Chat | self-observed |
| 003 | Edit tools fail on stale context | log text + screenshot |
| 004 | Agent error profile over a 3-hour build | chart |
| 005 | MCP client sends Content-Length frames | log, repro, screenshots |
| 006 | Census of all 19 tool failures | [data/tool-failures.json](data/tool-failures.json), chart |
| 007 | Startup and background error noise | log lines |

Raw data lives in `data/`, images in `screenshots/`. Images that are renderings of captured text, not window captures, say so in the finding.
