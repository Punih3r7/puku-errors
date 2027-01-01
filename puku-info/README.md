# Puku Editor: what it is, how it works, where it limits you

Notes on **Puku Editor 1.110.29** (commit `6dbf3ef`, built 2026-12-22), written while using it for a three-day build.
Everything here comes from the editor installed on one Linux machine: its files, its logs and tests I ran.

## How to read the evidence tags
| Tag | Meaning |
|---|---|
| **[source]** | Read in the editor's own code under `/opt/puku-editor/resources/app` |
| **[observed]** | Seen in logs, the UI or a test I ran on this machine |
| **[inferred]** | My reading of the code or the behaviour. It could be wrong |

Anything I could not find says so. Numbers can change in another version, so check the version first.

## Contents
| # | Document | Read it if you want to know |
|---|---|---|
| 1 | [What Puku Editor is](01-what-is-puku-editor.md) | the parts: window, extensions, server |
| 2 | [Models, context window and limits](02-models-context-and-limits.md) | token limits, what happens as a chat grows, usage quotas |
| 3 | [Tools, skills and extensions](03-tools-skills-and-extensions.md) | what the agent can do |
| 4 | [**How MCP connects, and why it connects or fails**](04-mcp-how-it-connects.md) | MCP in simple words, with diagrams |
| 5 | [Limitations and gotchas](05-limitations-and-gotchas.md) | everything that bit me, with evidence level |
| 6 | [Where things live](06-where-things-live.md) | install folder, logs, config files |
| 7 | [**Usage and plan limits**](07-usage-and-plan.md) | the limits per model and what this build used |
| 8 | [**Model comparison**](08-model-comparison.md) | the four models side by side, with what is and is not known |
| 9 | [**Video runs: requests, tokens, time**](09-video-runs-usage.md) | what twelve video jobs cost, and whether the time is the editor's or a skill's |
| 10 | [**Skill vs no skill: timing test**](10-skill-vs-no-skill-test.md) | six timed runs, and whether the skill file really loaded |
| 11 | [**A GTA-style game built by Puku**](11-game-build-report.md) | what the DeepSeek-Flash build produced, how long it took, and what went wrong |
| D | [**Diagrams**](diagrams/README.md) | all diagrams in one place, each with a link to where it is used |

The bugs behind the gotchas are written up in [../findings](../README.md).
