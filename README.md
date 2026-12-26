# puku-errors

Findings about Puku Editor (v1.110.29) collected while building a Raft + AI Chaos Monkey project.

Each finding is one file in `findings/` named `NNN-short-title.md` with: what was asked, what Puku did, what was expected, model used, how often it repeats, severity.

Scope: reliability and behavior of the editor on the author's own machine. No attacks on third-party systems. Anything security-relevant is reported privately to the maintainers first.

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
