# PL-184 · Event Horizon

**Level:** Medium  
**Tech:** Three.js, WebGL  
**Kind:** space  
**On the website:** [https://wikiwayne.com/prompts/event-horizon](https://wikiwayne.com/prompts/event-horizon) (preview, model runs, playable builds)  

## What it tests

A real-time gravitational lensing shader with an accretion disk, starfield, orbit camera and slider input.

## Checks

- At t = 0 at 1280x720: all stats() counters are zero; starCount() is 1200; camera() is az 0, el 20, dist 9 (each within 0.01); the pixel at (640, 360) has luminance below 0.02 (luminance = (0.2126 R + 0.7152 G + 0.0722 B) / 255); in the 3-row strip y 359..361, x 900..1199, at least 540 of the 900 pixels have luminance above 0.08 (the disk); in the strip y 0..99 (the whole width) at least 15 pixels have luminance above 0.3 (stars); layout().slider is at least 160 px wide and 44 px tall and inside the window, and layout().hud is 48 px tall and sits at the bottom edge.
- After attract(false), setDisk(false), setCameraOrbit(0, 0, 9) and advance(0), at 1280x720: scanning right from the center along the row y = 360, the first pixel with luminance of at least 0.2 is 233 px from the center (within 8 px) and every pixel on that row up to 225 px from the center has luminance below 0.02; in each of the four directions (right, left, up, down) the brightest pixel between 260 and 350 px from the center has luminance of at least 0.9 and lies between 298 and 329 px from the center (the Einstein ring of the beacon).
- After attract(false): a real pointer drag on the canvas (pointerdown at (400, 300), five pointermove steps to (500, 300), pointerup) gives camera() az 30 (within 0.5) and el 20 (within 0.5); a second drag from (500, 300) to (500, 260) gives el 32 (within 0.5) and drags 2; a wheel event with deltaY 100 gives dist 9.947 (within 0.05) and zooms 1; setCameraOrbit(0, 95, 1) gives el 80, dist 4 and az 0 (clamped); a wheel event with deltaY 3000 gives dist 20 and zooms 2; setCameraOrbit(10, -95, 2) gives el -80, dist 4 and az 10; the pixel at (640, 360) still has luminance below 0.02 at dist 4.
- After attract(false): diskAngle() is 0 and pulses 0; in the rectangle (0, 200, 1280, 320) at least 10% of the pixels change by 25 or more in some color channel between advance(0) and advance(2.5) (the disk turns, diskAngle() is 90 within 0.5); advance(2.4) more gives diskAngle() 176.4 (within 0.5) and pulses 0; advance(0.2) more gives 183.6 (within 0.5) and pulses 1; setting the real slider (input#diskSpeed value "2", then an "input" event) gives speedChanges 1; advance(2.4) gives diskAngle() 356.4 (within 0.5) and pulses 1; advance(0.2) gives 370.8 (within 0.5) and pulses 2; setDiskSpeed(0) gives speedChanges 2 and advance(5.0) leaves diskAngle() at 370.8 (within 0.1) with pulses 2; pulseSounds equals pulses throughout.
- On a fresh load with the demo running: at t = 5.2 pulses is 1 and at t = 10.2 pulses is 2; at t = 11.0 camera() az is 55 (within 0.4) and dist is 7.25 (within 0.05); at t = 14.2 speedChanges is 1 and at t = 14.7 pulses is 3; at t = 17.0 el is 35 (within 0.4); at t = 19.7 pulses is 5; at t = 21.2 speedChanges is 2; at t = 23.0 dist is 7.25 (within 0.05); at t = 27.7 az is 70 (within 0.4), el is 20 (within 0.4), dist is 9 (within 0.05), diskAngle() is 1249.2 (within 1.5), pulses is 6, pulseSounds equals pulses, drags and zooms are 0, and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
