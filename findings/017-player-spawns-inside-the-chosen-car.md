# 017. At game start the player stands inside the car chosen in the lobby; the camera is pushed in so the head fills the screen

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high (measured in the running game) · impact: the first frame of every game looks broken**

![marked screenshot](../screenshots/017-player-spawns-inside-the-chosen-car.png)

*Red boxes: the roof of a red car under the player, and the player's head filling the screen. Screenshot taken by me in a headless browser at the game's real spawn point, quality=low, 11:31.*

## What I measured

In the running game (`window.__isle`), right after load:

| | x | z | distance from player |
|---|---|---|---|
| Player spawn | 40 | -30 | 0 |
| Nearest car | 40 | -30 | **0.0 m** |
| Second car | 38.6 | -27.5 | 2.8 m (its half length is 2.1 m, so it overlaps too) |

A car is placed at exactly the player's position. I asked for the chosen car to spawn **next to** the player; Puku's lobby work put it **on** the player.

## What it looks like

The third-person camera treats the car as a wall (`boomBlocked`), so the boom shrinks to its minimum and the head fills the frame, with a car roof under the body.

## Why it matters for the test

Puku's tests passed (lobby first, START works, car drives). None of them looks at where the car is relative to the player at start.

## Caveats

- I used the default lobby choices (Town Center). Other maps may be fine.
- I measured in a headless browser with software rendering; positions are exact, but the camera look depends on the screen size.
- I will send this to Puku to fix and record the result below.

## Follow-up: fixed by Puku

I sent Puku the bug. It moved the chosen car to 4.2 m from the player and cleared a parked car that still blocked the camera (`placeBeside` now avoids the camera corridor). Puku measured the camera boom at full length (5.2 m) itself. I measured independently afterwards: nearest car **4.2 m** (was 0 m), next car 10.2 m. After-fix screenshot: [017b](../screenshots/017b-after-fix.png). Time from my message to a measured fix: about 1 hour 5 minutes (sent 09:36, confirmed 10:10), most of it spent on the camera blocker and then on test capture stalls.
