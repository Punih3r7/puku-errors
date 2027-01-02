# 022. At the start of Days Gone three freakers are already chasing from 4 m away (they look like a dark panel and a white slab next to the camera); the bike still overlaps a log

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: medium (seen in my own capture of the running game; cause not read in the code) · impact: cosmetic, the first frame still looks unfinished**

![marked screenshot](../screenshots/022-after-fix-dark-panel-white-slab-bike-log.png)

*My capture of the running game right after start (`?quality=low`, headless, 11:00 overcast), marked by me.*

## What I see

1. **A tall dark panel** covers the whole lower-left column, from the objective text down past the health, stamina and fuel bars. It looks like the objective box has grown into a full-height dark rectangle.
2. **A large white slanted slab** right of that panel at the bottom. I do not know what it is (a barricade board, part of a car, or a model near the camera).
3. **The bike still overlaps a big log** at the right edge, even though Puku reported 0 collider hits at the bike spawn and 0 decay props within 1.5 m of the player start. The log may be placed after that check, or the check uses a smaller radius than the bike's length.

## Caveats

- One capture, one spot, Low quality. I did not play it, and I did not read the code that draws these.
- The first item may be a deliberate HUD background that got too tall. The second I cannot identify.
- I will send this to Puku and record the result below.

## Correction (13:10): what the dark panel and white slab really are

I first read them as a HUD box and a loose model. I then hid the whole HUD in the running game and looked again: [022b](../screenshots/022b-no-hud-it-is-a-freaker-at-spawn.png). The dark shape is a **freaker's black body and the white slab is its arm**, right next to the camera. I measured in the running game about 2.5 s after load (before doing anything): the three nearest freakers are **4.0, 4.5 and 4.5 m** from the player and their state is **chase**. So at the start of the game part of the horde is already on top of the player. The night capture (`c-night`) shows the same freaker beside two survivors at the left edge.

- Puku's spawn fix cleared decay props and colliders near the start, but nothing keeps the freakers away from the start.
- My first version of this finding blamed the HUD. That was wrong and I left the wrong wording out; the HUD fix Puku made (objective box height) was a separate, real change.
- Caveat: my capture runs a slow software renderer, so 2.5 s of real time may be a long time in game terms. But the horde is placed within a few metres of the spawn in any case (three of them within 4.5 m), and a chase state that early looks wrong for a "survivor camp" start.

## Follow-up: fixed by Puku (13:13), verified by me at 13:40

Puku agreed with the correction, measured its own spawn (nests about 25 m and the horde 14 m from the start), and changed it: the horde now starts 60 m or more from the spawn, freakers start asleep, there is a grace period after START (40 frames), and noise no longer wakes everyone globally. It also moved the bike clear of the fallen log (nearest collider edge 3.11 m).

What I measured in the running game afterwards (same method as before, HUD hidden, about 2.5 s after load): the three nearest freakers are now **58.6, 58.6 and 58.9 m** from the player, all in the **sleep** state (before: 4.0 to 4.5 m, chase). After I alerted the horde by script, 40 freakers chased and none were awake before that (`awake: 0` at start). After-fix screenshots: [start](../screenshots/022c-after-fix-start.png), [horde](../screenshots/022d-horde-after-fix.png), [night](../screenshots/022e-night-after-fix.png). Time from my correction to a verified fix: about 30 minutes.
