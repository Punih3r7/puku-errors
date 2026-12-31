# 9. Video runs: requests, tokens and time

What twelve video jobs cost in Puku Editor, and which of them used a skill.

**Source and evidence level**
- The numbers below were pasted into this repo's working notes as a usage table from the Puku side. I did **not** read them from Puku's own database myself, so treat them as **[reported]**, not **[observed]**.
- I did check the arithmetic. The rows add up to the stated totals: **1,001 requests** and **133,173,752 input tokens**. I added the sums by model and the per-request averages.
- The wall-time total was not in the pasted table. I added it: 1,234 minutes (about 20.6 hours).
- The pasted note under the table was cut off mid-sentence. The skill wording below was completed from the table's own "Puku skill" column.

## The table

| # | Video | Made with | Puku skill | Model | Requests | Input tokens | Wall time |
|---|---|---|---|---|---:|---:|---:|
| 1 | raft-chaos-arena-demo.mp4 | `.verify/video/record.mjs` | none | deepseek-flash | 335 | 41,814,344 | 154 min |
| 2 | arena explainer + vertical | explainroo CLI | none | deepseek-flash | 93 | 15,682,841 | 53 min |
| 3 | Girl Who Lit the Dawn | explainroo CLI | none | opus-4.8 | 150 | 16,124,084 | 64 min |
| 4 | Lamplighter of Low Tide | explainroo CLI | none | opus-4.8 | 52 | 8,868,386 | 142 min |
| 5 | Cartographer of Small Things | explainroo CLI | none | opus-4.8 | 39 | 3,742,726 | 160 min |
| 6 | arena-shooter-gameplay.mp4 | `.verify/gameplay/record.mjs` | none | opus-4.8 | 21 | 2,236,983 | 51 min |
| 7 | three story vertical cuts | explainroo CLI | none | opus-4.8 | 38 | 5,569,271 | 38 min |
| 8 | gameplay explainer v1 | explainroo CLI | `video-use` (read only) | opus-4.8 | 66 | 11,320,939 | 59 min |
| 9 | gameplay explainer v2 (original) | explainroo CLI | none | opus-4.8 | 40 | 2,569,853 | 25 min |
| 10 | v2 watermark removal | explainroo CLI, patched renderer | none | opus-4.8 | 167 | 25,244,325 | 488 min |
| | **Total** | | | | **1,001** | **133,173,752** | **1,234 min** |

Rows 2 and 7 each cover more than one video, which is why ten rows make twelve videos.

## Totals by model (my calculation)

| Model | Runs | Requests | Input tokens | Wall time |
|---|---:|---:|---:|---:|
| deepseek-flash | 2 | 428 | 57,497,185 | 207 min |
| opus-4.8 | 8 | 573 | 75,676,567 | 1,027 min |

## Is the time the editor's or the skill's?

**The editor's.** Nothing in this table is skill time.

- **Wall time** is the real clock time from the start to the end of each Puku chat run. It is not a measure of any one component.
- **It includes everything in that run:** the model thinking and writing, tools running (recording, rendering, converting video), waiting for approval or input, and time when nothing was happening.
- **Caveat found later:** Puku's log shows its attempt to read `video-use/SKILL.md` was **refused** ("outside the active workspace") on 2026-12-29 21:36. If that is the run labelled "video-use (read only)", the skill text never reached the model. See [finding 009](../findings/009-skill-files-blocked-by-the-workspace-boundary.md).
- **A skill adds almost nothing.** A Puku skill is a packaged set of instructions the agent loads and reads (see [document 3](03-tools-skills-and-extensions.md)). It does not run by itself or on its own clock. Reading one costs a request or two and a few thousand tokens.
- **Here no skill did any work.** Nine of the ten rows say `none`. Row 8 says `video-use (read only)`: the skill file was read, and its helper was run once against a video that was already finished. It did not make the video.
- **So the 1,234 minutes are the agent and its tools.** The videos were made by scripts (`record.mjs`) and the explainroo CLI, driven by the model.

## What the numbers show

- **Input tokens are not the window.** The 133 million is the sum across all requests, because each request sends the conversation again. The average is about **133,000 tokens per request**, and the per-run averages range from 64,000 to 171,000. That fits inside the 300,000 window ([document 2](02-models-context-and-limits.md)).
- **Requests per run vary widely:** 21 for the shortest run, 335 for the longest.
- **Time per request varies too, from 0.4 to 4.1 minutes.** Compare "Girl Who Lit the Dawn" (150 requests in 64 minutes, 0.4 min each) with "Cartographer of Small Things" (39 requests in 160 minutes, 4.1 min each). That difference suggests the long runs spent their time on something slower than the model, such as rendering, retries or waiting. **I can't tell which from this table**, because it has no per-step timings.
- **The longest run was the watermark removal:** 488 minutes (about 8 hours) and 167 requests, which is 40% of all the time in the table.
- **Request counts against the plan:** the Opus total here is 573 requests. The plan allowance is 10,000 per week and 20,000 per month for Opus ([document 7](07-usage-and-plan.md)), so this is a small share of it. I haven't compared dates, so I can't say which week these fall in.

## Not known

- **What counts as one request** is still undocumented (see [document 7](07-usage-and-plan.md)).
- **Where the wall time went inside each run.** The table has no breakdown into model time and tool time.
- **Cost in money.** The plan is subscription-based and none of these numbers has a price.
- **Output tokens** were not reported, so only input is compared.
- **Quality of the videos.** This is a cost table, not a review of the results.
- **Whether the figures match Puku's own records.** They are as pasted, and I haven't cross-checked them.
