# 003 — apply_patch and multi_replace_string_in_file failed on stale context

- **Status:** first self-reported by the agent; now confirmed from Puku's own logs (exact text below). Cause (stale view vs agent mistake) still not isolated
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

## Update: the error text is in Puku's logs

The agent's report matches the log. At 15:59:06 UTC on 2026-12-24 `apply_patch` failed ("could not find context in file ...
No edit applied"), and six seconds later `multi_replace_string` failed ("applied 0 of 4. Preflight failed; no files changed").
Both messages say nothing was written, so the files were not corrupted.

![exact log text](../screenshots/003-apply-patch-error-text.png)

What the log does NOT show: whether the agent's view of the file was stale or it simply quoted the wrong lines. The same
failure shape recurred later (see finding 006 and `data/tool-failures.json`), 8 edit-tool failures in total.
Rendered from the real renderer log; home path replaced by ~.
