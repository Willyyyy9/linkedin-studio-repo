# Visuals

## Styles

Sizes, unless the user prefers another:
- **Carousel**: portrait 4:5, 1080×1350 (fills more of a phone screen)
- **Single image and video**: horizontal 16:9, 1920×1080

Pick the style that fits the post:

| Style | Best for |
|---|---|
| Riso | bold explainers, tips, listicles |
| Editorial line-art (cobalt or emerald) | reflective, story-driven, career posts |
| Editorial line-art (cream and rust) | same, warmer look |
| Ligne claire comic | telling a concept as a short story |
| Isometric | architecture, data flow, how a system works |

### Riso
- Paper #F3EFE6; inks: riso blue #1F5FBF and yellow #FFD400 (overlaps multiply into green).
- Halftone dot patterns (SVG pattern of circles), slight ink misregistration (offset a blue copy by ~6-10px), ink-texture mask (feTurbulence alpha), paper grain.
- Headlines: Fraunces 900, tight tracking, in blue. Labels: IBM Plex Mono 600, uppercase, letter-spaced.

### Editorial line-art
- Hand-drawn single-line ink illustrations (stroke 2.5-3px, round caps) with a gentle wobble: SVG filter feTurbulence baseFrequency 0.01-0.012, numOctaves 1, feDisplacementMap scale 4-5.
- Headlines: Instrument Serif with italic accents in the accent color. Labels: JetBrains Mono 500, uppercase, letter-spaced, ~60% opacity. Annotations: Caveat (handwritten) in the accent color, with small hand-drawn arrows.
- Film grain overlay (feTurbulence 0.85, multiply, ~0.2 opacity). Rhythm: mostly light paper frames, one or two dark "night" frames, and one full color-field frame.
- Header/footer: "№ 0X — Section" top-left, a short series or topic label top-right, name bottom-left, "0X / total" bottom-right (use the real frame count).
- Cobalt: paper #ECEFF3, ink #121826, accent #2A55E5, night #0C1322.
- Emerald: paper #ECEEE7, ink #14201A, accent #17805A, night #0E1913.
- Cream and rust: paper #EEE9DF, ink #1C1B18, accent #C4512F, night #16150F, cream #EFE7D6.

### Ligne claire comic
- Cream page #FFFDF6; flat colors: sky #8FC7E8, yellow #FFD84A, red #E8573F, blue #2D5DA8, green #7ED39A; uniform black outlines (#141414, 5-6px).
- Panels with thick borders and gutters; yellow caption boxes (Space Grotesk 700, uppercase, black border); sound effects in Fraunces 900, yellow fill with thick black stroke ("RIIING!", "click.", "SNAP!"); speech balloons.
- Best as 3-4 panels telling the story beat by beat.

### Isometric
- Background gradient #F7F9FD → #EAF0FF. Blocks: blue #5B7BFF / dark #3549B8, white tops, side faces #C9D4F5 / #AEBDEB, dark outlines (#1B2140, 2.5px).
- Mint #52D6A4 = success, coral #FF7A70 = error/break, amber #F2B640 for signals.
- Objects on square platforms (servers, phones, towers, check badges) joined by pipes or dashed arcs. Isometric projection: screen_x = ox + (x − y)·cos30°, screen_y = oy + (x + y)·sin30° − z.
- Headlines: Space Grotesk 700, tight tracking; labels IBM Plex Mono 600 uppercase.

---

## Production recipe

1. Fonts: `npm i @fontsource/instrument-serif @fontsource/fraunces @fontsource/space-grotesk @fontsource/ibm-plex-mono @fontsource/jetbrains-mono @fontsource/caveat` and load them with @font-face from node_modules/@fontsource/<name>/files/*.woff2.
2. Build each frame as a self-contained HTML page with inline SVG at exactly the chosen size.
3. Render with Playwright, using an installed Chrome or Chromium if there is one; wait for `document.fonts.ready` before each screenshot.
4. **Look at every frame** before delivering: text overlap, lines crossing labels, orphan words, contrast. Fix and re-render.
5. Formats:
   - **Single image**: one PNG.
   - **Carousel (document post)**: 6-10 frames combined into one PDF (Pillow or img2pdf). Frame 1 = hook, last frame = takeaway + name.
   - **Short video (15-40s)**: animate the same frames (lines drawing in via stroke-dashoffset, word-by-word reveals, slow push-ins); encode H.264 with ffmpeg (-preset veryfast, -crf 18, 30 fps). Check a few still frames before a full render.
6. Keep text on visuals short; the post text carries the detail.
