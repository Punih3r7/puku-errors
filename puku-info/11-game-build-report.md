# 11. A GTA-style browser game, built by Puku Editor (DeepSeek-Flash): what it did and what went wrong

Built on 2027-01-01 in `~/testing/Poridhi/Game`, chat "Interactive Open World Game". Model: **DeepSeek-Flash Auto**. Three.js game with a low-poly town, run with Vite. I only sent prompts, watched, and interrupted once; Puku wrote all the code. The game is an original low-poly town, not a copy of any commercial game.

## What exists at the end

![town and driving](screenshots/game-town-and-driving.png)

![shooting and menu](screenshots/game-shooting-and-menu.png)

Seen in Puku's own screenshots (`Game/screenshots/`): a walkable town with buildings, a visible human character in third person, drivable cars (enter with F, speedometer, 57 km/h in one shot), pedestrians walking on the pavement, street lights and crosswalks, a minimap, a pistol with "ARMED" HUD, and a pause menu with a "Start with guns: On" setting. Puku reports 34 passing checks in its own test script. I looked at the screenshots; I have **not played the game myself**, so what I can say is limited to what those screenshots show.

## Timeline

| Request | Sent | Finished | Wall time |
|---|---|---|---|
| Add a town with buildings a human can walk | before 15:30 | about 15:56 | not measured from the start |
| Cars you can drive, and guns (G starts with guns) | queued at about 15:34, sent by Puku when the turn ended | about 16:07 to 16:26 | about 10 to 30 min |
| Visible human character, V toggles third person | 16:36 | by 17:23 | up to 47 min (includes a ten-minute hung command, [finding 011](../findings/011-agent-can-sit-for-minutes-on-a-hung-command-or-a-failing-test.md)) |
| Drivable cars like a real game | 17:23 | by 18:01 | up to 38 min |
| Pedestrians, AI cars, street lights, crosswalks, minimap | 18:01 | 19:51 | 1h50 (1h37 stuck on one failing check, interrupted by me at 19:38, finished 12 minutes after my steering prompt) |
| Polish, verify, screenshots, README | 19:51 | still capturing screenshots at 20:31 | 40+ min |

The prompts went in one after the other from a small script that waited until Puku was idle, because Puku does not take a queue of prompts. Total so far: **about 5 hours** from the first prompt to the screenshots, for a small town.

## Problems seen

| # | What | Where |
|---|---|---|
| 1 | A red "Puku is reconnecting. Retry Send when this session is ready." banner stayed up for at least 14 minutes while the agent worked | [finding 010](../findings/010-reconnecting-banner-stays-up-while-the-agent-works.md) |
| 2 | A test command hung for about 10 minutes before the agent killed it | [finding 011](../findings/011-agent-can-sit-for-minutes-on-a-hung-command-or-a-failing-test.md) |
| 3 | 1h37 spent on one failing check in the agent's own test suite, until a human interrupted | [finding 011](../findings/011-agent-can-sit-for-minutes-on-a-hung-command-or-a-failing-test.md) |
| 4 | Nine failed tool calls in this session's log (below) | table below |
| 5 | After a failed write the agent said "the town module on disk was a different build than the one from my previous turn" and adapted. I do not know why the file differed, so I have not claimed a cause | unexplained |
| 6 | The chat context was summarized during the human-character turn ("Chat context summarized" in the chat) | observed, no harm seen |

### Tool failures in this session (Puku's log, `renderer.log`)

| Tool | Error | Count | Message |
|---|---|---:|---|
| `apply_patch` | `invalid_arguments` | 4 | "could not find context in file" (2), "Incomplete patch" (1), "The patch context matches more than once" (1) |
| `replace_string` | `invalid_arguments` | 3 | "oldString matches more than once" / "oldString not found ... Re-read this file" |
| `create_file` | `file_exists` | 1 | "A different file already exists: .../src/town.js. No write was performed." |
| shell | `cancelled` | 1 | when I pressed Stop (mine) |

All are refusals that changed nothing, the same kind as the ones in [finding 004](../findings/004-tool-failure-census-from-puku-logs.md). The agent recovered from each by itself.

## What I did and did not check

- I checked: Puku's own screenshots, the file modification times, the running processes during the hang, and Puku's log for failed tool calls.
- I did not: play the game, run Puku's test script myself, read the game's source, measure the frame rate, or compare with another model.
- The "about 5 hours" is clock time, including the time I spent waiting, and is not a measure of the model's work.

## Round 2 (2027-01-02): look-down fix, lobby, realistic textures

Requested by the user: fix the camera going under the ground when looking down ([finding 012](../findings/012-game-shipped-with-camera-under-the-ground-despite-34-passing-checks.md)), add a lobby (map, time of day, character, vehicle, shooting options) and make the 3D look more real. Puku did all of it, with three prompts sent one after another (about 2 hours 40 minutes from the first prompt to the last checks).

Puku's own report: lobby appears first and START enters the game; the camera stays above the road when looking down (camera height 28.15 against ground 21.40); the car drives; shooting hits a target; no console errors; 43 of 43 checks in the full suite. It listed its own caveats: the three lobby "maps" are only different spawn points on the one island, and the first textured screenshot had asphalt that was far too bright.

Bugs I found while supervising: [013](../findings/013-player-character-faces-the-camera-while-walking-away.md) (character faces backwards; fixed by Puku) and [014](../findings/014-new-car-model-only-on-some-cars-and-a-slab-sticks-out.md) (two car models).

Screenshots (Puku's own, resized): `screenshots/game2-lobby.png`, `game2-look-down.png`, `game2-textures.png`, `game2-shooting.png`, `game2-driving.png`. I did not play the game myself.
