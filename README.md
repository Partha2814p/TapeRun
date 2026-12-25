# TapeRun

A free 3-lane endless-runner game built around **TapeOut** — pick one of
**15 TapeOut characters**, run through **9 themed zones**, jump, slide,
turn left and right at junctions, and collect **$BEM COINs**. It runs
in the browser on phone or desktop — no download, no sign-up, every
character free to select.

**Play it live:** https://taperun.netlify.app

## Features

- **15 free playable characters** — Blonskr (main), Ryan (second main),
  William, Benson, Pony, Joooooo, Chicken, Xerexx, Zexo, Rana, Prince,
  Rakib, Mosfikur, Xiaohe, and izero — each with their own sheet artwork,
  outfit, and colours, running full-body from behind.
- **9 themed zones** — Ancient Temple, TapeOut City, Neon Tunnel,
  Jungle Ruins, Sky Islands, Snow Track, Desert Temple, Neon City
  Nights, and Moon Base, with gradual, seamless transitions between them.
- **Temple Run / Subway Surfers gameplay** — 3 lanes, swipe or arrow
  keys to switch lanes, jump low obstacles, slide under gates, and
  left/right turns at junctions (watch for the TURN LEFT / TURN RIGHT
  prompt).
- **$BEM COINs** to collect along the track, rising speed, score and
  session best.
- **Background music** — looping synthwave track with an on-screen
  mute button, plus coin/jump sound effects.
- Smooth lane-switch glide, smooth turn animation, and a slide that
  eases in and out and clears the gates.

## How to play

- **Phone:** swipe left/right to change lane, swipe up to jump, swipe
  down to slide. At a junction, swipe in the direction shown.
- **Desktop:** arrow keys (← → ↑ ↓) do the same.
- Pick your character on the start screen, press **START RUN**, and
  survive as long as you can. Collect $BEM COINs for score.

## Run it locally

No build step and no dependencies to install. The game is
`index.html` plus the artwork and the Three.js library in `assets/`.
Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

A local server is the reliable option (opening `index.html` directly
as a file can block asset/audio loading in some browsers).

## Repository layout

```
index.html          the whole game (HTML, CSS, JavaScript)
assets/
  *-back.png        back-view runner artwork for the 15 characters
  *-front.jpg       front portraits for the character-select cards
  zone-*.jpg        backdrop panoramas for the 9 zones
  logo.png          TapeRun logo / app icon
  coin.jpg          $BEM COIN artwork
  three.min.js      Three.js (WebGL library, bundled)
```

Images are optimized for size (palette PNGs, resized JPEGs) with the
same filenames and formats, so the on-chain / static-hosting footprint
stays small without visibly changing the artwork at display size.

## Tech stack

- HTML, CSS, and JavaScript with Three.js (WebGL) for the 3D track/world
- 2D character artwork from the TapeOut character sheets, articulated
  for the run / jump / slide animation
- Web Audio API for the synthesized background music and sound effects
- Deployed as a static site (Netlify)

## Links

- Play: https://taperun.netlify.app
- TapeOutWorld: https://x.com/TapeOutWorld
- Game builder: https://x.com/maybe_partha

## Licence

MIT — see `LICENSE`. The MIT licence covers the game code in this
repository. Character artwork, the TapeOut name/marks, and zone/logo
artwork belong to their respective owners (TapeOut / the character
creators) and are included here for this fan/community game; they are
not relicensed under MIT.

## Author

Partha Paul — https://x.com/maybe_partha
