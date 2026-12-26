# 7. Usage and plan limits

Read from **Settings → Plan & Usage** in Puku Editor 1.110.29 on **2026-12-26**, one account on a paid plan called **Power**. I cropped the images
to the limits only. Plan prices and account details are not included.

## How to check yours
1. Click the gear icon at the bottom left.
2. Choose **Plan & Usage**. The refresh icon at the top right reloads the numbers from the server.
3. Click a model tab to see its own limits.

The numbers are not stored on your computer (I searched the Puku data folder), so the page needs the server.

## Limits per model, and what had been used
Limits reset on the same dates for every model: usage limits for this plan reset on **Jan 23**.

| Model | 5-hour window | Weekly window | Monthly window |
|---|---|---|---|
| **Opus 4.8** | 2,500 requests (0 used) | 10,000 requests (**675 used, 7%**) | 20,000 requests (**675 used, 3%**) |
| Puku-ai 2.8 | 1,250 (0 used) | 5,000 (6 used) | 10,000 (6 used) |
| Puku-ai 2.7 | 1,250 (0 used) | 5,000 (0 used) | 10,000 (0 used) |
| DeepSeek-Flash | 1,250 (0 used) | 5,000 (0 used) | 10,000 (0 used) |

![limits by model](screenshots/usage-limits-by-model-2026-12-26.png)

## What it says about this project
- The whole Raft build, including the redesign and the browser tests, used **675 Opus 4.8 requests**: about 7% of the weekly limit and 3% of the monthly limit.
  That counts every Opus request on the account in this period, so a few chats that were not part of the build are included.
- Almost nothing ran on Puku-ai 2.8 (6 requests), which fits the first prompt starting there before the switch to Opus.
- Opus has twice the allowance of the others in every window (2,500, 10,000 and 20,000).
- The 5-hour window showed 0 used with "2 hours 26 minutes left". Those windows are rolling, so a window can restart after a quiet hour or two.

![Opus 4.8](screenshots/usage-opus-4.8-2026-12-26.png)

## What I do not know
- **What counts as one request.** The page says "requests". One chat message that triggers several tool calls may count once or several times. I did not test it. Put
  another way: 675 requests is not 675 prompts. The build sent about 26 queued prompts plus follow-ups.
- **Token limits.** The code also tracks tokens per quota (see [document 2](02-models-context-and-limits.md)), but this page shows requests only.
- **What happens at 100%.** I did not reach a limit, so I cannot say whether Puku blocks, slows down or switches model.
- **Other plans.** I only saw one plan. The page offered a higher plan ("Max") but I did not record its limits.
- **Whether the context window differs by model.** The Models page shows no context windows.

## A rough budget (arithmetic from the table above, not a promise)
At about 675 Opus requests for a three-day build like this one, the 10,000-request weekly allowance would cover about 14 such builds a week,
and the 20,000 monthly one about 29. Another project could use far more or far fewer requests.
