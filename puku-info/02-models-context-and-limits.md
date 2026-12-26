# 2. Models, context window and limits

## Two kinds of limit
1. **Per chat: the context window.** How much text the model can look at in one conversation. Measured in tokens (a token is
   roughly three-quarters of a word).
2. **Per account: quotas.** How many requests and tokens your plan lets you use in a time window.

## Models
- Settings → Models lists four models: **Puku-ai 2.8, Puku-ai 2.7, Opus 4.8 and DeepSeek-Flash**. The picker showed `Opus 4.8 Auto` and `Puku-ai 2.8 Auto`. [observed] That page only toggles which models appear in the picker; it shows no context windows.
- The editor asks the server which models your account may use. On a signed-in paid account the log said 4 allowed models and 3
  usage buckets; signed out, 0 and 0. [observed] `[puku subscription] Loaded plan=... models=4 buckets=3`
- Each model carries its own limits from the server (`capabilities.limits`: max prompt tokens, max output tokens, context window).
  If the server leaves them out, the editor falls back to **8,192 prompt tokens and 4,096 output tokens**. [source]
- I could **not** see the limits the server sends for Opus 4.8 or Puku-ai 2.8. The numbers below are the editor's own constants.

## The context window numbers in the editor
From `contextLimits.ts` inside the editor. [source] The code comment calls the 300K one the "catalog fast model" setting.

| Constant | Value | Plain meaning (meaning is [inferred] from the name and use) |
|---|---|---|
| Context window | **300,000 tokens** | The size the editor plans for |
| Reserved for summary | 20,000 | Room kept free to write a summary of the chat |
| Effective window | 280,000 | 300,000 minus the summary reserve |
| Auto-compact buffer | 40,000 | Safety margin before compaction |
| **Auto-compact starts at** | **240,000** | 280,000 minus 40,000: older conversation is summarised |
| Warning at 70% | 210,000 | The editor warns that the chat is getting full |
| Error level at 95% | 285,000 | Treated as an error level |
| Max prompt (90%) | 270,000 | Upper bound for what is sent |
| **Max output per reply** | **20,000** | One answer cannot be longer than this |
| Mid-loop trim | prompt over 90,000 tokens **or** more than 15 tool rounds | Trims the chat inside a long agent loop |
| Tool results budget | 300,000 characters in total | Cap on all tool output kept in a chat |

![context budget](diagrams/png/02-context-window-budget.png)

Diagram source: [02-context-window-budget.mmd](diagrams/02-context-window-budget.mmd)

## What happens as a chat grows [source for the constants and the manager names, [inferred] for the exact flow]
1. **Mid-loop trim.** In a long agent run, once the prompt passes about 90,000 tokens or 15 tool rounds, old content is trimmed.
2. **Micro-compact.** Old tool results are shortened after a 30-minute gap, keeping the 5 most recent.
3. **Warning** at about 210,000 tokens.
4. **Auto-compact** at about 240,000: the older conversation is summarised. After it, up to 5 files are restored, at most 5,000
   tokens each and 20,000 in total.
5. If compaction fails 3 times in a row, the editor stops trying.

I read the constants and a few places where they are used. I did not trace the whole compaction code.

## Quotas (usage per account)
The editor reads `GET /puku/v1/subscription` and shows four kinds of usage. [source]

| Quota | What it counts |
|---|---|
| `chat` | Agent and chat requests and tokens |
| `fim` | Inline completions ("fill in the middle") |
| `nes` | Next edit suggestions |
| `embedding` | Embedding requests (search indexing) |

Each can carry three windows: **five-hour, weekly and monthly**, with a limit, a used count and a reset time. There is also one
**bucket per chat model**. The editor checks `isQuotaExceeded` per resource. [source]

![quota model](diagrams/png/03-quota-model.png)

Diagram source: [03-quota-model.mmd](diagrams/03-quota-model.mmd)

The real limits come from the server and are not stored in the editor. The numbers for one plan, read from the Settings screen, are in [document 7](07-usage-and-plan.md).

## Practical notes from a long unattended run
- Each queued prompt was started in a **new chat**, so no conversation ever grew toward the compaction limits. [observed]
- A new chat may start on the default model (`Puku-ai 2.8 Auto` in my first test), so check the picker before an important run.
- I did not find per-call model, token or cost lines in the logs I searched, so I could not reconstruct usage from them.
