# 020. In Puku's Days Gone screenshots the pistol is a giant block covering a quarter of the screen, the help text is printed over the fuel bar, and the bike clips through a bench

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high (three glitches visible in three of Puku's own screenshots: `combat.png`, `night.png`, `bike.png`) · impact: the first thing a player sees looks broken**

![marked screenshot](../screenshots/020-combat-giant-pistol-block-hud-overlap.png)

*Marked by me on Puku's own `combat.png` (12:15). Red boxes: a huge grey and black block at the lower right (the pistol's first-person model, about a quarter of the screen); the line "WASD move, Shift sprint, ..." printed on top of the FUEL bar; and the motorcycle with a bench and two logs cutting through it.*

## Seen in

- `combat.png` and `night.png`: the same huge slab in the lower right.
- `bike.png`, `freaker-horde.png`, `combat.png`, `night.png`: the help line overlaps the FUEL bar, and the bike sits inside the bench and logs.

## Not verified

- I did not play the game, so I do not know if the pistol block also fills the screen on a real graphics card or only in the headless capture. It is in Puku's own screenshots.
- I do not know the exact cause. It may be the gun model scaled for the old game. I did not read that code.

## Why it matters for the test

Puku's final report says combat works ("a shot drops a freaker 190 to 164 hp") and that it looked at the captures. It did not list a giant pistol, the overlapping text, or the bike clipping.

## Caveats

- One set of captures, all at the same spot (57, 23, -24).
- I will send this to Puku to fix and record the result below.
