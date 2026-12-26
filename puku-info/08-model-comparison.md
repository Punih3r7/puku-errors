# 8. Comparing the four models

Puku Editor 1.110.29 offers four models. This compares what could be **checked**: limits, context window, tiers, capabilities and
the usage in this build. It does **not** compare answer quality. I did not run a benchmark. See "What this cannot tell you".

## Side by side
| | **Opus 4.8** | **Puku-ai 2.8** | **Puku-ai 2.7** | **DeepSeek-Flash** |
|---|---|---|---|---|
| Tier label in the code | **High** | Fast | Fast | Fast |
| Model id | `opus-4.8` | `puku-ai-2.8` | `puku-ai-2.7` | `deepseek-flash` |
| Order in the picker and Plan page | 3rd | 1st | 2nd | 4th |
| 5-hour limit (requests) | **2,500** | 1,250 | 1,250 | 1,250 |
| Weekly limit | **10,000** | 5,000 | 5,000 | 5,000 |
| Monthly limit | **20,000** | 10,000 | 10,000 | 10,000 |
| Context window, measured | **300,000** | **300,000** | not measured | not measured |
| Compaction budget in stats | 210,000 | 210,000 | not measured | not measured |
| Vision (images) | **Yes, forced on in code** | from the server catalog | from the server catalog | from the server catalog |
| Used in this build | **675 requests** (7% weekly) | 6 requests | 0 | 0 |
| Used for | almost all the work | a few early requests (6 in total) | nothing | nothing |

Sources: limits and usage from Settings → Plan & Usage ([document 7](07-usage-and-plan.md)); tiers, ids, order and the vision override from
`pukuModelRouting.ts` in the extension code; windows from the stored chat stats ([document 2](02-models-context-and-limits.md)).

![comparison](screenshots/model-comparison.png)

## What the table says
1. **Opus 4.8 is the only "High" model; the other three are labelled "Fast".** [source] The label is a tier, not a measurement.
2. **Opus gets double the request allowance of every other model in all three windows.** [observed] The allowance is a plan rule, so it does not mean the model is "twice as good".
3. **Puku-ai 2.8 and Opus 4.8 showed the same 300,000-token window,** so choosing Opus did not give a bigger memory in this version. [observed]
4. **Puku-ai 2.7 and DeepSeek-Flash have identical limits to Puku-ai 2.8.** They look like additional "Fast" options sharing the same allowance.
   Whether they share one pool is not clear; the page shows separate counters and each showed 0 used.
5. **Old ids are mapped to 2.8.** The ids `puku-ai` and `puku-ai-2.5` are treated as `puku-ai-2.8` in the code, so old chats and settings land on 2.8. [source]

## What the code says about the underlying models
- The server speaks an Anthropic-style messages API (`/v2/messages`, header `x-puku-model`). [source]
- A code comment calls the 300K setting the "catalog fast model" and another comment mentions GLM-4.6; the extension description says "GLM model support
  via Z.AI". [source] I could **not** confirm what "Puku-ai 2.8" or "Puku-ai 2.7" actually are underneath, and I have not stated it as fact.

## How the build used them
- One model did almost everything: **36 of the 36 problems** the agent logged were on Opus 4.8, so the bug log **cannot compare error rates across models**.
- The long build chat on Opus reached **181,307 tokens (60%) and was compacted twice**, and still finished its work.
- Cost in requests: 675 Opus requests for the whole build. That is below the monthly allowance of every model, but I cannot say how many requests
  the same build would take on a "Fast" model, because a weaker model may need more attempts. I did not test it.

## What this cannot tell you
- **Which model gives better answers.** No benchmark was run, and the logged problems are all on one model.
- **Speed, price per request or reasoning depth.** Not shown in the editor.
- **Windows for Puku-ai 2.7 and DeepSeek-Flash.** No stats record exists for them yet; use each once and read the stats again.
- **Whether the vision flag is right for the three non-Opus models.** It comes from the server.
- **Anything about the other plans.**

## How to compare them yourself, fairly
1. Pick one small task with a checkable result (a function plus tests that must pass).
2. Start a **new chat** per model, select the model in the picker, and paste the same prompt.
3. Record: tests passed on the first try, number of tool failures (`[tool] end FAIL` in the logs), requests used on the Plan & Usage page, and time.
4. Repeat 3 times per model, because one run is an anecdote.
