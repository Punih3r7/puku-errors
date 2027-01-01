# 011. The agent can wait 10 minutes on a hung command, and spend 1h40m on one failing check

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high that it happened; this is agent behavior rather than an editor crash · impact: hours of wall time**

![stuck](../screenshots/011-stuck-on-commands-and-tests.png)

## Two separate cases from the same build

### A. A hung test command (about 10 minutes)

The agent ran the game's test script (`node scripts/verify.mjs`, a headless Chromium playtest). The script hung. The chat showed "Waiting for command" at 16:58. I checked the processes: `node scripts/verify.mjs` had been running for **573 seconds** with a headless Chromium child. Shortly after that the agent wrote "The playtest is hanging ... Killing it and re-running cleanly", and continued. I did not intervene.

Cost: about 10 minutes of the turn (started about 16:48, cleared about 17:00).

### B. One failing check, 1 hour 40 minutes

During the request "add pedestrians, AI cars, street lights, a minimap" (sent 18:01), the agent got stuck on one failing gun check in its own test suite. From roughly 18:13 to 19:38 the source files did not change; only `scripts/verify.mjs` was edited (last at 18:56) and the agent kept writing messages such as "Works in isolation ... The suite must be hitting a different state" and "Let me compare the suite's state right before the shot ... by dumping more". The plan showed **step 2 of 6** the whole time, and it had already found one real cause (the new F key for entering cars clashed with the fly-mode check) and kept going.

At 19:38 I pressed **Stop** and sent: "Stop debugging the gun check ... mark it as a known issue and move on. Finish the pedestrians, AI cars, street lights, road markings, crosswalks and a minimap." The agent finished that work in about **12 minutes**.

## What I expected

A limit on how long a turn can chase one failing check, or a question to the user after a while ("this check has failed for 30 minutes, skip it?"). A timeout shorter than ten minutes for a command that has produced no output.

## Caveats

- Case B needed a human to interrupt. I cannot say whether the agent would have stopped on its own.
- The game itself was fine: the same gun worked when tested on its own, so the wasted time was in the test, not the game.
- The hung command might be the test script's fault rather than Puku's. What is Puku's is how long it waited before acting, and that nothing warned the user.

## Not checked

- Whether the waiting limit for commands is a setting.
- Whether other models (Opus 4.8) behave the same way. This build ran on DeepSeek-Flash.
