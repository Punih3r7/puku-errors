# 012. Puku's game shipped with a third-person camera that goes under the ground; its own 34-check playtest did not catch it

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high that the code does this (measured), medium that it is the only way to see it · impact: the game looks broken when you look down**

![look-down](../screenshots/012-look-down-underground.png)

*Left to right: third person looking straight ahead (pitch 0), looking down (pitch -0.9), looking almost straight down (pitch -1.5). The two right-hand frames show the underside of the terrain instead of the road.*

## What happened

After Puku built the town game (see [puku-info/11](../puku-info/11-game-build-report.md)), I (the user of this project) reported: "when I move the mouse down it shows the lower panel instead of road". I reproduced it in a headless browser.

## Measured

`updateThirdPersonCamera()` in `src/player.js` sets the camera height to `anchor.y + tan(pitch) * boom`. Looking down makes `pitch` negative, so the camera goes **down** instead of up. Numbers from the running game (player standing on the street at ground height 21.4):

| Pitch | Camera height | Ground under the camera |
|---|---|---|
| 0 | 22.95 | 21.40 |
| -0.9 rad | 21.44 | 21.40 |
| -1.5 rad | **6.03** | 21.40 (so the camera is about 15 m underground) |

There is no check that keeps the camera above the terrain, so the view shows the underside of the ground.

## Why it matters for the test

Puku's own headless playtest (`scripts/verify.mjs`, 34 checks) reported everything passing. It only ever sets the pitch to -0.2, -0.05 and values aimed at targets, never a steep look-down in third person. The final report from Puku said what it had verified, and this was not in it. That is a gap in what the agent chose to test, not a lie: I did not see it claim to test the look-down.

## Follow-up

I gave Puku the bug as a prompt (orbit so that looking down raises the camera, never below the ground). Puku's fix is recorded once it finishes, in the game build report.

## Caveats

- The reproduction ran on a copy of the game where I restored the original camera function text, because Puku was already editing the live files when I measured. Other files in the copy were Puku's current ones.
- The screenshots are headless software rendering (swiftshader), so frame rate is low; the geometry numbers are exact.
- I reproduced it in third person only. First person was not affected in this test.
- Whether a better prompt at the start would have avoided it is not tested.
