# 009. Puku cannot read its own skill files, so "use the review skill" never loads the skill

**Puku Editor 1.110.29 · Opus 4.8 · confidence: high that it happens, medium on whether it is a bug or a design choice**

![proof](../screenshots/009-skill-read-denied.png)

## What I asked

Same task each time: "Review commit 62c3baf in this repository", read-only. Three ways of asking for the `review` skill (installed at `~/.puku/skills-puku/review/SKILL.md`):

| Arm | How the skill was asked for | Runs |
|---|---|---|
| A | in words: "using the review skill" | 3 |
| B | control: "Do not use any skill" | 3 |
| C | typed `/review` and picked it from the box's `/` menu | 3 |

## What Puku did

**Arm A (words): the skill never loaded, 3 of 3.** About 8 seconds after sending, the agent called its `read` tool on `/home/punisher/.puku/skills-puku/review/SKILL.md`. Puku's log shows every one refused:

```
[ERROR] [tool] end FAIL (1ms)
  "kind": "read",
  "error": "permission_denied",
  "message": "Path \"/home/punisher/.puku/skills-puku/review/SKILL.md\" is outside the active workspace
              (/home/punisher/testing/Poridhi/project). Use a path inside this project"
```

The failed calls are in the log at 2026-12-31 16:03:36, 22:54:39 and 23:00:52 (local time shown in `renderer.log`), matching the start of the three runs. Puku's stored chat record for each run also has a tool entry "Read SKILL.md" with status `failed`. After the refusal the agent searched for `**/review/SKILL.md` and `.puku/**` inside the project, found nothing it could use, and then reviewed the commit anyway by reading the project files.

**Arm C (the `/` menu): it works.** The slash route puts the skill into the request itself. The stored record of the chat has `"promptPrefix":"/review"` and a `modeInstructionsJson` field holding the full text of the skill ("# Review this diff ..."), plus an attachment named `SKILL.md`. There was **no** refused read in any of the three runs (no matching log line after the first C run at 2027-01-01 02:42).

**Same problem, earlier, with another skill.** The log also shows `/home/punisher/.puku/skills/video-use/SKILL.md` refused with the same text at 2026-12-29 21:36:42. In the earlier video usage table, one run is labelled "video-use (read only)". If that run is this one, the skill file was never actually read ([document 9](../puku-info/09-video-runs-usage.md) now carries this caveat).

## What I expected

The agent tried to load the skill with its `read` tool, so that tool should be allowed to read the skill files Puku itself installed, or the skill text should be handed to the agent some other way, for every route.

## Why it matters

- **Silent failure.** The chat shows no error. The agent answers anyway, so the user believes the skill was used.
- **Plain-language skill requests do nothing.** "Use the review skill" looks like the normal way to ask, and it doesn't work. Only the `/` menu works.
- **Any skill outside the project folder is affected**, such as `~/.puku/skills-puku/*` and `~/.puku/skills/*` (the folders on this machine).

## How often

- Arm A: 3 of 3 refused. Earlier video-use read: 1 of 1 refused (log). Arm C: 0 of 3 refused.
- It is not random. It is the workspace rule applied to a path outside the workspace.

## Timing, as a side result

Same task, Opus 4.8, Puku's own "Worked for" figure:

| Arm | Runs | Median |
|---|---|---:|
| B: no skill | 3m14s, 1m07s, 1m25s | 1m25s |
| A: skill asked in words (never loaded, so effectively no skill) | 2m31s, 2m10s, 2m32s | 2m31s |
| C: `/review` (loaded) | 1m37s, 0m59s, 2m00s | 1m37s |

Three runs each is too few to claim a speed difference, and the spread inside each arm is as large as the gaps. Detail in [puku-info/10](../puku-info/10-skill-vs-no-skill-test.md).

## What I did not check

- Whether the agent used the skill text in arm C (it was delivered, but I did not compare the answers against the skill's instructions).
- Whether the refusal is intentional sandboxing. If it is, the skill loader should not use the same tool.
- Other skills, other models, other Puku versions, or a project that lives inside `~/.puku`.
- Whether allowing the folder in a setting fixes it. I did not look for one.

## Suggested fix

Allow reads under Puku's own skill folders (or resolve skills inside the extension, not through the user-facing read tool), and when a skill cannot be loaded, say so in the chat.
