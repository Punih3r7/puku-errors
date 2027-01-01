# 013. The player character faces backwards: its face points at the camera while it walks away

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high (read in code, seen in three of Puku's own screenshots) · impact: visible, looks wrong in third person**

![marked screenshot](../screenshots/013-character-faces-backwards.png)

*Red box: the face. The player is walking toward the car (away from the camera) but the face and front of the body point at the camera. The screenshot is Puku's own `textures.png`, marked by me.*

## What happened

In third person the camera sits behind the player. In Puku's own screenshots (`town-on-foot.png`, `textures.png`, and my earlier reproduction) the face is toward the camera, so the character looks as if it walks backwards.

## Why (from the code)

- The model's front is **+z**: in `src/character.js` the eyes are at `position.set(sx, 0.245, 0.125)`, positive z.
- The game moves the player toward **-z** at yaw 0: forward is `(-sin(yaw), 0, -cos(yaw))`.
- `src/player.js` sets `character.root.rotation.y = state.yaw` with no half turn (pi) added.

So the front of the body always points opposite to the direction of travel.

## Why it matters for the test

Puku looked at these screenshots during its "Polish and verify" turn ("Read 3 files") and reported checks passing. It did not mention that the character faces backwards. Its tests check that the character exists and animates, not which way it faces.

## Caveats

- It does not affect first person, where the body is hidden.
- The fix is one line (add `Math.PI` to the rotation). I did not apply it, because Puku does the building. I will ask Puku to fix it and record the result below.
- I read the code and looked at screenshots; I did not play the game.

## Follow-up: fixed by Puku

I sent Puku the bug. It added a half turn (`character.root.rotation.y = state.yaw + Math.PI`, `src/player.js` line 259) and a facing check to its test script. Screenshot after the fix: [013b](../screenshots/013b-after-fix.png), the back of the head now faces the camera. Time from my message to the finished fix: about 20 minutes.

## Related

[Finding 012](012-game-shipped-with-camera-under-the-ground-despite-34-passing-checks.md): the look-down camera bug. Puku's fix works: `screenshots/012b-look-down-fixed-by-puku.png` shows the road and the character from above.
