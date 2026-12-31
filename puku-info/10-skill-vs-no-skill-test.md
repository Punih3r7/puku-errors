# 10. Test: does a skill change how long Puku takes?

A small, controlled timing test on Puku Editor 1.110.29, run on 2026-12-27. Six runs, same task, same model, with and without the `review` skill.

**Short answer:** no clear difference. With a skill the runs took 2m10s to 2m32s. Without a skill they took 1m7s to 3m14s. The spread inside each group is bigger than the gap between them, and there are only three runs per group.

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

## Did the skill really load? Unclear.

In Puku's stored chat records, all three skill runs contain a tool entry **"Read SKILL.md"** for `/home/punisher/.puku/skills-puku/review/SKILL.md`, created about 7 to 8 seconds after sending, each with the status **`failed`**. None of the three no-skill runs has such an entry.

- So Puku **tried** to load the skill every time.
- The record says the read **failed**. The reason is not stored in anything I could read, so I do not know why (it may be a read outside the workspace folder, but that is a guess).
- All three answers still came back as a full review, so the model reviewed the commit without the skill text. **That means arm A may not have been a true "with skill" run.**
- If that is right, the test compared two similar runs, and the small difference says nothing about what a skill costs. I did not confirm it either way.

## Also seen during the test

- **Each new chat starts on Puku-ai 2.8**, not on the model of the previous chat. I saw this in three new chats (the model picker shows "Puku-ai 2.8 Auto"). The model has to be changed by hand every time, or a test silently runs on the wrong model.
- **A new chat in the sidebar can fail to take typed text** if you type too soon after creating it. In my first attempt the text did not appear and nothing was sent. The runner I used checks that the text is in the box and retries.
- **A slow start can look like "not working".** One run needed a second press of send before it began. The runner presses send again if no work starts within 20 seconds. This may be what "Puku sometimes does not work well" looks like from outside; I only saw it in my automation, so I can't say whether a person typing would hit it.
- **One stray request:** an interrupted attempt of mine left a one-line chat ("Skill Test Session") that ran once on Puku-ai 2.8. It is not part of the six runs.

## Not measured

- **Requests per run:** not captured. The Plan & Usage page was not read for this test.
- **Quality of the reviews:** read, not scored. All six found the same main problem (the Findings section hides per-attacker results).
- **Other skills and other tasks:** one skill, one task, one commit.
- **More runs:** three per arm is too few. Ten per arm would be a fairer start.
- **Fixing the skill read:** to test a real "with skill" run, the skill file would need to load successfully, for example by invoking it through the `/` skill menu in the box or by checking why the read failed.
