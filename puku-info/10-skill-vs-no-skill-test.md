# 10. Test: does a skill change how long Puku takes?

A small, controlled timing test on Puku Editor 1.110.29, run on 2026-12-31 and 2027-01-01 (the machine's clock). Nine runs, same task, same model, three ways of asking.

**Short answer:** no reliable timing difference, but the test found a real problem. Asking for a skill **in words** ("use the review skill") **never loads it**, because Puku's read tool refuses the skill file as "outside the active workspace". Only the **`/` menu** route loads it. See [finding 009](../findings/009-skill-files-blocked-by-the-workspace-boundary.md).

| Arm | How the skill was asked for | Skill loaded? | Worked for (3 runs) | Median |
|---|---|---|---|---:|
| B | "Do not use any skill" | n/a | 3m14s, 1m07s, 1m25s | 1m25s |
| A | "using the review skill" (in words) | **No**, read refused 3 of 3 | 2m31s, 2m10s, 2m32s | 2m31s |
| C | typed `/review`, picked from the menu | **Yes**, text stored in the request | 1m37s, 0m59s, 2m00s | 1m37s |

Three runs per arm is too few, and the spread inside an arm (B: 67 to 194 s) is as big as the gaps between arms. I am not claiming that any arm is faster.

![proof](../screenshots/009-skill-read-denied.png)

The rest of this page is the first round (arms A and B) as it was first written, followed by what the follow-up found.

## The test

| | |
|---|---|
| Task | "Review commit 62c3baf in this repository", read-only, answer in chat |
| The commit | one file, `engine/src/experiment.ts`, +120/-4 |
| Model | Opus 4.8, effort Auto (picked by hand for each new chat) |
| Arm A | the prompt says "using the review skill" |
| Arm B | the prompt says "Do not use any skill" |
| Everything else | identical wording, new chat each time, same folder |
| Order | A1, B1, A2, B2, A3, B3 (alternating, so time of day affects both) |
| Timing | Puku's own "Worked for ..." line, cross-checked with my own clock (my figures are within 1 to 4 seconds of Puku's) |

## Results

| Run | Arm | Puku "Worked for" | My clock |
|---|---|---:|---:|
| A1 | review skill | 2m31s | 150 s |
| A2 | review skill | 2m10s | 128 s |
| A3 | review skill | 2m32s | 150 s |
| B1 | no skill | 3m14s | 193 s |
| B2 | no skill | 1m07s | 66 s |
| B3 | no skill | 1m25s | 81 s |

| Arm | Median | Mean | Range |
|---|---:|---:|---|
| A: review skill | 2m31s | 2m24s | 2m10s to 2m32s |
| B: no skill | 1m25s | 1m55s | 1m07s to 3m14s |

Raw data: [data/skill-vs-no-skill-timing.csv](data/skill-vs-no-skill-timing.csv). Screenshot of the end of four of the runs: [skill-test-worked-for.png](screenshots/skill-test-worked-for.png).

![worked for](screenshots/skill-test-worked-for.png)

## How to read it

- **The skill arm was steadier, not faster.** Its three runs are within 22 seconds of each other. The no-skill arm ranged from 67 seconds to 194 seconds.
- **The medians point the other way** (skill 2m31s, no skill 1m25s). With three runs each, I would not read that as "skills are slower". Run B1 alone (3m14s) is about as far from the other two B runs as the whole skill group is from them.
- **What was measured:** time from sending to the end of the answer. Not quality.

## Did the skill really load? (first-round reading, now answered below)

In Puku's stored chat records, all three skill runs contain a tool entry **"Read SKILL.md"** for `/home/punisher/.puku/skills-puku/review/SKILL.md`, created about 7 to 8 seconds after sending, each with the status **`failed`**. None of the three no-skill runs has such an entry.

- So Puku **tried** to load the skill every time.
- The record says the read **failed**. The reason was found in Puku's log afterwards: `permission_denied ... is outside the active workspace` (see the follow-up below).
- All three answers still came back as a full review, so the model reviewed the commit without the skill text. **That means arm A may not have been a true "with skill" run.**
- So arm A was effectively a second no-skill arm, and the small difference between A and B says nothing about what a skill costs.

## Also seen during the test

- **The model of a new chat is not reliable.** Most new chats I opened showed "Puku-ai 2.8 Auto", but one later chat showed Opus 4.8 (the previous chat's choice). So check the picker every time, or a test can silently run on the wrong model.
- **A new chat in the sidebar can fail to take typed text** if you type too soon after creating it. In my first attempt the text did not appear and nothing was sent. The runner I used checks that the text is in the box and retries.
- **A slow start can look like "not working".** One run needed a second press of send before it began. The runner presses send again if no work starts within 20 seconds. This may be what "Puku sometimes does not work well" looks like from outside; I only saw it in my automation, so I can't say whether a person typing would hit it.
- **One stray request:** an interrupted attempt of mine left a one-line chat ("Skill Test Session") that ran once on Puku-ai 2.8. It is not part of the six runs.

## Not measured

- **Requests per run:** not captured. The Plan & Usage page was not read for this test.
- **Quality of the reviews:** read, not scored. All six found the same main problem (the Findings section hides per-attacker results).
- **Other skills and other tasks:** one skill, one task, one commit.
- **More runs:** three per arm is too few. Ten per arm would be a fairer start.
- **Fixing the skill read:** to test a real "with skill" run, the skill file would need to load successfully, for example by invoking it through the `/` skill menu in the box or by checking why the read failed.

## Follow-up: why the read failed, and the `/` route

- **Cause (from Puku's log):** `"error": "permission_denied"`, message `Path "/home/punisher/.puku/skills-puku/review/SKILL.md" is outside the active workspace (/home/punisher/testing/Poridhi/project). Use a path inside this project`. Three refused calls on 2026-12-31 (16:03:36, 22:54:39, 23:00:52, local time in the log), one per arm-A run.
- **Same refusal for another skill:** `/home/punisher/.puku/skills/video-use/SKILL.md` at 2026-12-29 21:36:42.
- **After the refusal** the agent searched the project for the skill, found nothing it could use, and reviewed the commit anyway from the project files. Nothing in the chat says the skill failed to load.
- **The `/` route:** typing `/review` and choosing it from the menu stores the skill inside the request: `"promptPrefix":"/review"` plus a `modeInstructionsJson` field with the skill's text, and a `SKILL.md` attachment. No refused read happened in any of the three arm-C runs. See [the end of one run](screenshots/skill-slash-route-c2.png).
- **Arm C timing:** 1m37s, 0m59s (Puku showed 59s), 2m00s.

![slash route](screenshots/skill-slash-route-c2.png)

## Still not measured

- Whether the model followed the skill's instructions in arm C. The skill asks for Summary, Issues, Gaps and Verdict, and arm C answers had a Summary, Issues and a Verdict, but arms A and B also ended with a verdict, so the format alone does not prove it.
- Requests per run. The usage page was not read.
