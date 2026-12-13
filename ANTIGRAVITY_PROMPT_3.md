# SAFFRA: round 3, last image fixes

Project: D:\Projects\saffra-perfume. Good work on round 2: the bottle shots are on-brand now.
Five images still need replacing, plus one small credits addition. Keep the exact filenames.

ALREADY FIXED, DO NOT TOUCH: cut-saffron.webp (it's a clean cut-out now), and ritual-spray.webp / ritual-wrists.webp (they were swapped on purpose so each picture matches its caption).

## Replace these
| File | Problem now | What it must show |
|---|---|---|
| tex-mysore.webp | A grey sawdust machine. It looks industrial and ugly behind the Mysore Wood bottle | A warm, close-up macro of sandalwood grain with a few curled shavings, golden-brown tones, soft light, no objects, no text |
| tex-kesar.webp | The tin has someone else's printed text on it | Saffron threads scattered on hammered brass, warm light, no containers with text, landscape 16:9 |
| cut-mogra.webp | It is an oval photo with leaves behind it, not a cut-out | A real cut-out of a small mogra (Jasminum sambac) sprig: 3–5 white flowers, a couple of leaves, a transparent background with an alpha channel, lit the same as cut-sandalwood.webp, about 900x900 |
| ing-cardamom.webp | It shows the cardamom plant's leaves, which read as random greenery in a 40px circle | A close-up of green cardamom pods filling the frame, 400x300 |
| ing-mogra.webp | The flower is tiny inside a green bush, invisible at 56px | White mogra flowers filling the frame, close-up, 400x400 |

AI-generated is fine for all five. No text or brand names in any image.

## Add photo credits to the page (required by the licences)
Several Wikimedia images are CC BY / CC BY-SA, and those licences require visible attribution on the site, not just a .md file.
1. Create `credits.html` in the same folder. Make it a simple page in the site's colours and fonts that lists each image with its source link, author and licence (from CREDITS.md), plus the Lucide icons licence.
2. In the footer of index.html, add a small "Photo credits" link to credits.html next to the existing text. Keep "demo concept by MadTech Solutions" exactly as it is.
This is the only code change allowed.

## Rules
- WebP, quality around 80. Cut-outs keep their alpha channel.
- Update CREDITS.md for every file you replace.
- Don't touch any JavaScript, the 3D bottle, GSAP, or any other image.

## Before saying done
Open the page at 1440x900 and 390x844 and check:
- the Mysore Wood card has a warm wood background
- the "Three notes" section shows three floating ingredients with no boxes, ovals or circles
- the ingredient strip thumbnails are readable at their small size
- the "Photo credits" link opens credits.html
- no console errors

Then list the changes.
