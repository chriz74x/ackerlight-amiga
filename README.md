# Ackerlight — Speedball Trainer (Amiga, 1988)

A native browser recreation of the original Ackerlight Speedball crack/trainer intro, reverse-engineered from the Amiga executable.

![Ackerlight Speedball — 1084S Flat, 346 × 270](screenshot.png)

## Run

Open `index.html` in a modern browser, or publish the three files in this repository using GitHub Pages (Settings → Pages → Deploy from a branch → `main`, `/ (root)`). No emulator, server-side code, build process or external runtime dependencies are required.

The intro starts automatically when audio autoplay is permitted. If the browser blocks audio, a **Click to start** button appears in the center of the screen and the intro remains at frame zero until it is pressed. Music and animation then start together.

## Features

- Native JavaScript recreation of the original 68000 routines and Copper effects.
- Original graphics, scrolling text and Soundtracker samples.
- PAL timing: 50 logical frames per second, native 346 × 270 visible raster.
- Web Audio playback of the original 15-instrument module.
- RAW, 1084S Flat (default) and 1084S Curved display modes using the Lola Retro RGB shader pipeline. RAW fallback when WebGL2 is unavailable.
- Pause, restart, mute and fullscreen controls; Space toggles pause, C cycles display modes.
- Original binary data embedded as DEFLATE-compressed Base64, decompressed once at startup using `DecompressionStream`.

## Fidelity

The V14 graphics engine was compared with the original executable running on FS-UAE 3.1.66, configured as an Amiga 500 PAL with Kickstart 1.3. The video texture was captured before OpenGL presentation; identical 2 × 2 pixel blocks were reduced by direct sampling, without interpolation or color tolerance.

| Metric | Result |
| --- | ---: |
| Captured textures compared | 10,148 |
| Distinct logical frames | 10,146 |
| RGB pixels compared | 948,026,160 |
| Differing RGB pixels | 0 |

This establishes exact RAW RGB equality for the captured frames, not a proof for every possible future frame. Thirteen logical frames were not captured in the tested interval. Audio has not been validated sample for sample. The CRT screenshot above was rendered directly at 346 × 270 with the included Flat GLSL shader pipeline using OpenGL ES; no screenshot rescaling was applied. The final package changes only the startup and audio gate relative to the verified V14 engine, not its graphics routines, shader code or compressed assets.

## Credits

- Original intro: Ackerlight (1988)
- Logo: Dark Angel
- Font: C-Dryk
- Music: *Spacetravelling* by Pat
- Browser recreation: chriz74x
- CRT rendering: Lola Retro RGB shader pipeline (license notice retained in `index.html`), as integrated in [Parallax](https://chriz74x.github.io/parallax-amiga/).

Original graphics, music and other intro assets remain the property of their respective creators. No blanket license is asserted for those assets.
