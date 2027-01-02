# 019. The new Days Gone lobby shows raw HTML text on the bike colour buttons

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high (seen in Puku's own screenshot, cause read in the code) · impact: the lobby looks broken on the row used to pick the bike colour**

![marked screenshot](../screenshots/019-lobby-colour-buttons-show-raw-html.png)

*Red box: the six bike colour buttons (Rust, Matte Black, Olive Drab, Bone White, Harbor Navy, Crimson). Instead of a name and a colour dot they show the text `<span class="pick-swatch" style="background:#8c4a2f"></span>Rust`, overlapping each other. The image is Puku's own `lobby.png`, recaptured at 12:08, marked by me.*

## Cause

In `src/main.js` the colour row passes a describe function that returns an **HTML string**:

```js
fillRow(rowColour, COLORS, 'colour', (item) => {
  const sw = `<span class="pick-swatch" style="background:#..."></span>`;
  return sw + item.name;
});
```

but `fillRow` puts the result into the button with `sub.textContent = describe(item)`. `textContent` shows markup as plain text, so the browser prints the tag. The real colour dot is added separately a few lines later, which is why a small dot also appears.

## Why it matters for the test

Puku looked at this screenshot during its own verification ("The lobby renders correctly with all the new picks") and did not notice the raw text. The screenshot check looks at whether the lobby appears, not at how it reads.

## Caveats

- Only this row is affected. The other rows (map, time, outfit, bike model, difficulty) render as text correctly.
- I did not play the lobby in a real browser, only looked at the screenshot and the code.
- I will send this to Puku to fix and record the result below.

## Follow-up: fixed by Puku (12:29)

Puku replaced the HTML string with a real swatch element. After-fix screenshot: [019b](../screenshots/019b-lobby-after-fix.png). The raw tags are gone. One small leftover: each colour name is shown **twice** on its button ("Rust Rust", "Matte Black Matte Black"). Time from my message to the fix: about 15 minutes (sent 12:17, lobby recaptured 12:29).
