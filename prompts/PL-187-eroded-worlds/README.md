# PL-187 · Eroded Worlds

**Level:** Very Hard  
**Tech:** Three.js  
**Kind:** landscapes  
**On the website:** [https://wikiwayne.com/prompts/eroded-worlds](https://wikiwayne.com/prompts/eroded-worlds) (preview, model runs, playable builds)  

## What it tests

A typed-array erosion simulation with mass conservation, live geometry and color updates, input handling and a scripted camera.

## Checks

- After attract(false) at t = 0: stats().grid is 128 and droplets, eroded, deposited, lost, riverCells and plips are 0; running() is false; heights() has 16384 values with minimum 0 and maximum 40 (each within 0.01); camera() is {az 35, el 28, dist 240} at 1280x720 and {az 35, el 28, dist 560} at 390x844 (each within 0.01); at 1280x720 terrainBox().h is at least 360 and terrainBox().y is at least 40; at 390x844 terrainBox().w is between 331 and 390; colorAt is within 3 per channel of (79,143,60) for every cell with 6.5 <= h <= 19.5, of (244,247,250) for every cell with h >= 32.5, of (27,92,140) for every cell with h <= 3.5, of (217,197,140) for every cell with 4.5 <= h <= 5.5 and of (122,110,99) for every cell with 20.5 <= h <= 31.5; between 3,500 and 8,000 cells have h < 6 (the sea and sand ring); both buttons in layout() are at least 56 x 56.
- After attract(false): read s0 = stats().heightSum, then erode(20000): droplets is 20000, plips is 40, |heightSum - (s0 - lost)| is at most 1.0, |eroded - deposited - lost| is at most 1.0, eroded is between 4,000 and 16,000, lost is between 300 and 3,500, deposited is above 0, and heights() has a minimum of at least -0.001 and a maximum of at most 40.5. Then reset(), erode(5000), read S1 = stats().heightSum, reset(), erode(5000), read S2: |S1 - S2| is at most 1e-6 (the same seed gives the same terrain), and after the last reset() stats() droplets is 0.
- After attract(false), save a copy h0 of heights(), then erode(100000): the 164 cells with the largest (h0 - h) have a mean (h - h0) of at most -3.0 and the 164 cells with the largest (h - h0) have a mean (h - h0) of at least +3.0 (ties broken by lower index); the single largest (h0 - h) and the single largest (h - h0) are each at least 4.0; riverCells is between 400 and 2,500; and for every one of the 16384 cells, (visitsAt >= 600) is true exactly when colorAt is within 3 per channel of (63,167,214).
- After attract(false) and reset(): real input events on the canvas (a PointerEvent sequence pointerdown at (640, 360), pointermove to (740, 410), pointerup; then a WheelEvent with deltaY 100) give camera() az 5.0 and el 43.0 (each within 0.05) and dist 264 (within 0.5); a WheelEvent with deltaY -10000 clamps dist to 120 and one with deltaY 100000 clamps it to 700 (each within 0.01). Then a real keydown of Space on window makes running() true, advance(1.0) makes droplets exactly 2400; a real click (pointerdown and pointerup) at the centre of layout().buttons.run makes running() false and advance(1.0) leaves droplets at 2400; a real keydown of r on window gives droplets 0, riverCells 0 and a heightSum equal to the value read at load (within 1e-6). Then erode(5000): for the 12 cells (5,5) (30,100) (64,64) (90,20) (120,120) (10,60) (64,10) (100,64) (40,40) (70,90) (20,20) (110,110), meshHeightAt equals heightAt within 0.01.
- On a fresh load with the demo running, advancing in 1/60 s ticks to each read time in turn (1.9, 2.5, 7.0, 10.0, 14.0, 26.5, 27.5, 28.5 and 30.5 s): at t = 1.9 droplets is 0, running() is false and camera().az is within 1.0 of 59.4; at t = 2.5 droplets is 1,200 (within 80); at t = 7.0 camera().az is within 1.0 of 125 and el within 1.0 of 38; at t = 10.0 droplets is 19,200 (within 80); at t = 14.0 camera().az is within 1.0 of 215 and el within 1.0 of 28; at t = 26.5 and again at t = 27.5 droplets is 57,600 (within 80), running() is false, riverCells is between 150 and 1,300, eroded is between 9,000 and 32,000, |heightSum - (s0 - lost)| is at most 1.0 (s0 = heightSum at load) and plips equals floor(droplets / 500); at t = 28.5 droplets is 0, riverCells is 0, heightSum equals s0 (within 1e-6) and camera().az is within 1.0 of 41.4; at t = 30.5 droplets is 1,200 (within 80); and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
