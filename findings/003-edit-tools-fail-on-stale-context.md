# 003 — apply_patch and multi_replace_string_in_file failed on stale context

- **Status:** self-reported by the agent in the project's bug log, not independently reproduced
- **Severity:** annoying (cost an extra retry, ~3k tokens by the agent's own estimate)
- **Puku version:** 1.110.29 (agent-style chat UI)
- **Model:** Opus 4.8 Auto
- **Stage:** engine-edit (implementing the Raft election state machine)

## What was reported
While writing a source file it had just created, the agent's first edit with `apply_patch` failed, and a second attempt with
`multi_replace_string_in_file` failed as well. Both failed on "stale context" in the file it had just written. It then re-read the
affected lines and used single exact replacements, which worked.

## Why it matters
- Edit tools are the part of an AI editor that can corrupt a user's code, so their failure modes are worth measuring.
- Two consecutive failures on a file created moments earlier suggests the tools may work from a stale view of the file
  (or that line content changed between the agent's read and the edit).
- Unattended runs rely on edits landing first time.

## To reproduce / confirm
1. Ask the agent to create a new file and immediately make several edits to it in the same turn.
2. Watch the tool trace for the failing call and its error message.
3. Compare the file content the tool saw with the content on disk.

## Notes
- Source: `docs/bug-log.md`, row 3 of the `Puku Editor` project log (Punih3r7/raft).
- The exact error text was not captured. The next run should copy it from the tool trace.
- Same session also logged test-writing mistakes by the agent (wrong expectations in its own tests); those are model errors, not editor bugs, and are not listed here.
