# Steinzeit Flashcards

Flashcards for the 105 German words from my video about early human history:
the article (der / die / das), meaning, plural, and the original sentence from the video
with a link to that second of the video.

Live: https://norniczak.github.io/flashcards/

## Use it on your phone
Open the link above, then add it to your home screen:
- **iPhone (Safari):** Share button → *Add to Home Screen*
- **Android (Chrome):** ⋮ menu → *Add to Home screen* / *Install app*

It then opens like an app and also works offline.
Tap a card to flip it, swipe left/right for the next card.
"I know it" / "Practise again" marks are saved on the phone itself.

## Optional: update the words from the Google Sheet
1. In Google Sheets: *File → Share → Publish to web* → choose the tab `words` → *CSV* → *Publish*. Copy the link.
   Do the same for the tab `transcript`.
   (Note: this makes those two tabs readable by anyone who has the links.)
2. In `index.html`, paste the links into `CSV_WORDS_URL` and `CSV_TRANSCRIPT_URL` (near the top of the script).
3. An **Update from my sheet** button then appears on the page.

## Files
| File | What it is |
|---|---|
| `index.html` | the whole app (cards and data in one file) |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | name and icon for "Add to Home Screen" |
| `sw.js` | makes the app work offline |
| `.nojekyll` | tells GitHub Pages to serve the files as they are |
