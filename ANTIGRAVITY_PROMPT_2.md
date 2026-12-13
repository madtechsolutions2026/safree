# SAFFRA: round 2, image fixes only

Project: D:\Projects\saffra-perfume (index.html + assets/). Fix the images only. Do not refactor anything.

## 0. Get the bottle reference first
Open index.html in a browser and screenshot the 3D bottle in the hero, the collection cards and the "Boxed by hand" section. This is the SAFFRA bottle. Every product photo must show THIS bottle, not a generic one:
- short, chunky rounded-rectangle clear glass flacon with a thick glass base
- tall cylindrical brushed-gold cap
- deep plum/aubergine rectangular label with a thin gold border and "SAFFRA" in an elegant serif
- liquid colours: Kesar Gold amber #e39a22, Mogra Nights soft pink #e58e9c, Mysore Wood brown #8e5426
- mood: warm Indian luxury, brass and silk, soft window light, shallow depth of field. No people's faces, and no other brand names.

Use the screenshots as the image reference when generating.

## 1. Regenerate these, each one unique (no crops of another file)
Keep the exact filenames so no code changes are needed.

| File | What it must show |
|---|---|
| ritual-spray.webp | A hand spraying the SAFFRA bottle onto a wrist, with fine mist visible |
| ritual-wrists.webp | Two wrists held apart, clearly NOT rubbing, SAFFRA bottle beside them (must look different from ritual-spray) |
| ritual-layer.webp | A plain unbranded moisturiser jar next to the SAFFRA bottle on a wooden tray |
| ritual-store.webp | The SAFFRA bottle in an open plum velvet-lined box, in a cool, dim cupboard |
| step-pour.webp | Golden liquid being poured through a small brass funnel into the SAFFRA flacon in an atelier |
| step-cap.webp | A hand screwing the gold cap onto the SAFFRA bottle, close-up |
| step-gift.webp | A closed rigid aubergine gift box with "SAFFRA" in gold foil and a ribbon, no bottle visible |
| tex-kesar.webp | Saffron threads on hammered brass, a tight texture shot (must differ from hero-glow and ing-saffron) |
| tex-mogra.webp | Keep it if it is unique; otherwise make white jasmine petals on cream silk |
| tex-mysore.webp | REPLACE the old wood-samples chart with a warm close-up of sandalwood grain and shavings |
| ing-saffron.webp | A square-ish close-up of saffron threads, its own image |
| ing-mogra.webp | A close-up of a mogra jasmine cluster, its own image (not the basket photo) |

## 2. Cut-outs (transparent background, matching style)
cut-saffron.webp, cut-mogra.webp and cut-sandalwood.webp must ALL be real cut-outs with an alpha channel, on no background, lit the same way, about 900x900.
- cut-mogra is currently a basket photo. Replace it with a cut-out jasmine sprig.
- In index.html, remove `border-radius:50%` from `.ing.j` (it was only hiding the old photo's background). This is the only CSS change allowed.

## 3. Replace the Wikimedia images
The Wikimedia links in CREDITS.md for cut-saffron, ing-vetiver, ing-amber, ing-cardamom and tex-mysore do not resolve. Replace those files with generated images (same subject), or use only a source whose URL you actually opened and whose licence you can quote.

## 4. Specs
- WebP, quality around 80, max 1400px on the long edge (ingredient thumbnails 400px). Cut-outs keep their alpha channel.
- No two files may be identical or crops of each other. Check this with a hash or a visual diff before you finish.
- No watermarks, no text except the SAFFRA label and the gift-box foil.
- hero-glow.webp is no longer used by the page. Delete it.

## 5. Do NOT touch
- Any JavaScript, the Three.js bottle, GSAP timelines, pins and data-state.
- These fixes, which were just made: `.fact>span` (counter size), the plain gradient `.hero .glow` (do not put an image back in the hero), and the mist scroll fade (`#mist` transition + scroll listener).
- The footer "demo concept by MadTech Solutions".

## 6. Update CREDITS.md
For every file, give either "AI-generated (<tool/model name>)" or the real source URL + author + exact licence. Don't write "derived from" anymore.

## 7. Before saying done
Open the page on desktop (1440x900) and mobile (390x844), scroll every section, and confirm:
- no two visible images are the same
- every product photo shows the SAFFRA bottle (gold cap, plum label)
- the three floating ingredients in "Three notes" have no boxes or circles around them
- no console errors

Then list what you changed, file by file.
