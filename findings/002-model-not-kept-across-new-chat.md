# 002 — New chat starts on a different model than the previous chat

- **Status:** observed once, may be by design
- **Severity:** cosmetic / measurement risk
- **Puku version:** 1.110.29 (agent-style chat UI)

## What was seen
- Existing chat: model selector showed **Opus 4.8 Auto**.
- Clicking "New Chat" in the same workspace: selector showed **Puku-ai 2.8 Auto**.

## Why it matters
Anyone comparing models, or expecting Opus for everything, can silently run tasks on the default model.
For this project every logged result must record the model actually used, so the watchdog's status page should show it.

## To reproduce
1. Open a chat, switch the model to Opus 4.8 Auto, send a message.
2. Click New Chat and read the model selector.

## Notes
The default may be intentional. Not yet checked whether a setting changes it.
