# Antigravity prompt — SAFFRA: replace drawn visuals with real images and icons

Open the folder `D:\Projects\saffra-perfume` in Antigravity, then paste everything below the line.

---

You are working on `D:\Projects\saffra-perfume\index.html`, a single-page, scroll-animated website for **SAFFRA**, a fictional Indian luxury perfume brand (demo concept by MadTech Solutions). It uses GSAP 3.12.5 + ScrollTrigger (pinned, scrubbed sections) and a real-time Three.js 0.160 glass perfume bottle (fixed full-screen canvas `#gl`) that travels between sections.

**Goal:** replace every hand-drawn SVG illustration and icon with real, high-quality photography and a consistent icon set, so the site looks like a premium production website. Keep the layout, copy, colours and every animation working exactly as now.

## Brand
- Colours: cream `#f6eedf`, saffron `#e9a73b` / `#f4c868`, aubergine `#2a1228`, ink `#22121f`, muted `#6d5868`.
- Fonts: Bodoni Moda (headings), Manrope (body). Do not change them.
- Mood: warm, golden-hour, Indian luxury: saffron, mogra (jasmine), Mysore sandalwood, brass, silk, dark wood. No cold blue tones and no generic stock "spa" look.

## Where images come from
1. Generate them with your image generation, photo-real product and ingredient photography in the mood above, **or**
2. Download free-licence photos from Unsplash or Pexels.

Rules either way:
- Save every file locally in `assets/img/` (photos) and `assets/icons/` (icons). **No hotlinking.**
- Convert photos to **WebP**, max 1600px on the long side (cut-outs max 900px), under 250 KB each where possible.
- Ingredient cut-outs must be **transparent PNG or WebP** with clean edges (no white boxes).
- Create `assets/CREDITS.md` listing each file and its source (photographer + link, or "AI-generated").
- Never use a real perfume brand's bottle, logo or packaging. No people's faces that could look like a real celebrity.

## Section-by-section changes

1. **Hero (`header.hero`)**: keep the 3D bottle exactly as it is. Behind it, replace the flat radial `.glow` with a soft, out-of-focus **warm golden-hour photo** (silk drape or brass tray with saffron threads), heavily blurred and at about 35% opacity so the bottle and headline stay readable. Must still look good on mobile.

2. **Ingredient marquee (`.marquee`)**: before each ingredient name, add a small real-photo **circular thumbnail** (40px) of that ingredient (saffron, mogra, sandalwood, tuberose, vetiver, amber, white musk, green cardamom). Keep the infinite scroll animation.

3. **Three notes (`#notes`)**: replace the three inline SVGs (`.ing.s` saffron threads, `.ing.j` jasmine, `.ing.w` sandalwood sticks) with **transparent cut-out photos**: a pinch of red saffron threads, a small cluster of white mogra flowers, and two or three sandalwood sticks or chips. Keep the same classes so the GSAP fly-in animation still works. Add a soft drop shadow. In each `.tag` card, add a 56px round photo of that ingredient to the left of the text.

4. **Collection (`#shop`)**: keep the 3D-rendered bottle images (they come from the 3D model). Give each card's `.art` background a subtle real **texture photo** behind the bottle, tinted to its colour: Kesar Gold gets saffron or silk, Mogra Nights gets jasmine petals, Mysore Wood gets polished wood grain. The texture is set on `.art` as a background; the bottle image stays on top and must stay fully visible.

5. **Scent finder (`#finder`)**: add a small line icon inside each answer button (evening = moon, weddings = sparkles or garland, every day = sun, warm = flame, fresh and floral = flower, calm = leaf, strong = waves, soft = feather, between = circle-half). Use **Lucide** icons downloaded as SVG into `assets/icons/`, 18px, `currentColor`, so they turn white when the button is selected.

6. **Boxed by hand (`#boxed`)**: keep the 3D cap and box animation. In each of the three `.steps` items, replace the number dot with a 64px rounded **real photo**: pouring perfume from a glass beaker; a brass cap and glass bottle on a workbench; a rigid gift box with a ribbon. Keep the step highlight behaviour (`li.on`).

7. **The ritual (`#ritual`)**: replace each panel's inline SVG with a **real photo** filling the top half of the panel (rounded corners, `object-fit: cover`): spraying perfume on a wrist; a hand not rubbing wrists together (or simply wrists with a perfume bottle); moisturiser texture beside a bottle; a bottle stored in a closed box or drawer. Keep the horizontal pinned scroll working on desktop and the swipe scroller on mobile.

8. **Atelier (`#atelier`)**: give each of the three `.fact` cards a full-bleed real photo background with a dark gradient overlay so the white counter text stays readable: saffron crocus field, mogra flowers being picked in a basket, a copper distillation still (deg-bhapka) or rows of amber glass bottles. Keep the animated counters.

9. **FAQ (`#faq`)**: add a matching Lucide icon at the left of each question (clock, shield-check, package-open, truck). Keep the plus/rotate toggle.

10. **Final CTA (`.cta`)**: add a wide, warm photo behind the section (perfume bottle silhouette on silk, or saffron close-up) with a saffron-coloured overlay so the dark text keeps strong contrast.

11. **Footer**: leave the text "SAFFRA is a demo concept designed and built by MadTech Solutions" exactly as is.

## Do not break
- Do **not** touch the Three.js module script, `#gl` canvas, poses, cap/box logic or the `data-state` attributes on sections.
- Do **not** change the GSAP ScrollTrigger timelines or the pinned sections' structure; only swap content inside them.
- Keep all `alt` text meaningful (describe the photo); decorative backgrounds get `alt=""` or are CSS backgrounds.
- Every new `<img>` below the hero gets `loading="lazy"` and explicit `width`/`height` to avoid layout shift.
- Keep `prefers-reduced-motion` support.

## When you are done
1. Serve the folder locally (e.g. `npx serve .`) and check desktop (1440×900) and mobile (390×844): every section, the 3D bottle, the quiz colour change, the cap and box animation, and the horizontal ritual scroll.
2. Make sure there are no console errors and the total page weight of images is under 3 MB.
3. List every file you added, and anything you could not find a good image for.
