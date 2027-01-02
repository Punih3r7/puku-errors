# 022. After the Days Gone fixes: a tall dark panel and a white slab at the lower left of the start view, and the bike still overlaps a log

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
