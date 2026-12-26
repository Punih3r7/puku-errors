# 001 — "No active subscription" on one message, same message succeeds later

- **Status:** observed once, not reproduced, and **not corroborated by any log** (a search of `~/.config/Puku/logs` finds no "No active subscription" text). Treat as an unverified anecdote
- **Severity:** annoying (blocks work with no explanation of quota)
- **Puku version:** 1.110.29 (agent-style chat UI)
- **Model:** Opus 4.8 Auto (selected in that chat)

## What was seen
In one existing chat, the prompt "do you know abt muse ai ??" received the inline message
"No active subscription. Subscribe to a plan to continue chatting."
The identical prompt, sent again in the same chat, got a normal answer ("Worked for 8s").
The "Upgrade" button is visible in the sidebar the whole time.

## Why it matters
- A long unattended run could stall on this message with no retry.
- The UI gives no indication of remaining quota or when entitlement changes.

## To reproduce / confirm
Unknown trigger. Next step: watch for the message during the unattended run and record the time, model and prompt number.

## Notes
Observed through a screenshot of the chat history; the first failure itself was not watched live.
