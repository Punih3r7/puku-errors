# 004 — Error profile of one agent over a ~3-hour unattended build

- **Status:** summary of the agent's own log; entries not individually audited or reproduced
- **Puku version:** 1.110.29 (agent-style chat UI)
- **Model:** Opus 4.8 Auto (prompt 1 ran on Puku-ai 2.8 Auto before the switch)
- **Task:** build a Raft simulator, UI, MCP server, attackers and experiment runner from a queue of 20 prompts
- **Source:** `docs/bug-log.md` in Punih3r7/raft (rows 2 to 22), written by the agent as instructed by the project's `puku.md`

## Tally of the 21 self-reported entries (my categorisation)

| Category | Rows | Count | Notes |
|---|---|---|---|
| Wrong test expectations or setups (the agent's own tests) | 2, 4, 5, 6, 7, 9, 12, 18 | 8 | Engine code was right; the test was wrong. One was a false-alarm test, one used an assertion Node does not have. |
| First-compile type or import errors | 13, 21, 22 | 3 | Wrong import path, type predicate, widened literal. |
| Bugs in the agent's own safety checker | 8, 10 | 2 | One looked up a node by array position instead of id and missed every violation; one produced false positives on a healthy run. Found by tests and a hunt script, not by the agent noticing. |
| Wrong assumptions about the environment or APIs | 16, 17, 19 | 3 | Assumed Node 24 strips TypeScript at runtime; directory import in `node --test`; mutated a deep copy returned by an accessor. |
| Inaccurate or overstated claims | 14, 20 | 2 | UI copy described an interaction that did not exist; a run was called "small" and quoted a duration before timing it (it took 12 minutes). |
| Design gaps | 11, 15 | 2 | One planted bug was never triggered by random chaos (0 of 500 seeds); a button was disabled in the one state where it would exercise the failure path. |
| Editor tool failure | 3 | 1 | See finding 003. |

## What stood out
- Nearly all problems were the model's mistakes, caught by tests, not by the editor's tools failing. Only one row is an editor-tool failure.
- Two rows (8, 10) are bugs in the component meant to detect errors. A checker that silently misses everything looks the same as a healthy system, so an independent check (planted bugs plus a hunt) mattered.
- The agent reported its own mistakes plainly in chat and in the log, but row 20 shows it can still state a number it did not measure.
- No permission prompts appeared during `npm install`, tests, edits or the Vite build.

## Limits of this finding
- Self-reported, one agent, one project, one model, about 3 hours.
- The category assignment is mine and rounded; a row could fit two categories.
- Entries are not independently reproduced.

## Chart

![error profile](../screenshots/004-error-profile.png)

Bars are my tally of the agent's own bug-log rows; the categories are my judgement, not Puku's.
