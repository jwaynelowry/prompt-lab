# PL-181 · Dollhouse Cutaway

**Level:** Medium  
**Tech:** Three.js  
**Kind:** rooms  
**On the website:** [https://wikiwayne.com/prompts/dollhouse-cutaway](https://wikiwayne.com/prompts/dollhouse-cutaway) (preview, model runs, playable builds)  

## What it tests

Picking rooms with taps in 3D, independent lamp states and timed day-to-night fades.

## Checks

- At t = 0 there is exactly one canvas filling the window; lighting() is { sky 0, sun 2.0, ambient 0.9, rooms [0, 0, 0] } (each within 0.05); houseRect() is fully inside the window, its height is at least 70% of the window height and its center is within 5% of the window width of the middle; getCameraOrbit().distance is 21 (within 0.1) at 1280x720; roomScreenPoint(0..2) y values are in descending order of room height (kitchen lowest on screen) and each is at least 0.18 x window height apart; stats() is { lightsOn 0, toggles 0, nights 0, days 0 }.
- After attract(false): a real pointerdown and pointerup (within 100 ms, no movement) at roomScreenPoint(1) gives toggles 1 and lightsOn 1, and after advance(0.5) lighting().rooms is [0, at least 0.99, 0]; then a real drag (pointerdown at roomScreenPoint(2), pointermove 80 px to the right, pointerup) leaves toggles at 1 and changes getCameraOrbit().azimuth by at least 5 degrees.
- After attract(false): tapRoom(0), then advance(0.2) gives rooms[0] between 0.4 and 0.6, and advance(0.3) more gives at least 0.99; tapRoom(0) again, advance(0.2) gives between 0.4 and 0.6 and advance(0.3) more gives at most 0.01; toggles is 2 and lightsOn is 0.
- After attract(false): tapRoom(2), setNight(true), advance(1.0) gives sky between 0.45 and 0.55; advance(1.2) more (t = 2.2) gives sky at least 0.99, sun at most 0.2, ambient at most 0.2, nights 1, days 0, and rooms[2] at least 0.99; then setNight(false), advance(2.2) gives sky at most 0.01, sun at least 1.95, days 1, rooms[2] still at least 0.99 and toggles still 1.
- On a fresh load with the demo running: at t = 6.5 nights is 1 and toggles is 0; at t = 7.6 toggles is 1, lightsOn is 1, rooms[0] is at least 0.99 and rooms[1] is 0; at t = 11.6 toggles is 3 and lightsOn is 3; at t = 20.6 toggles is 4, lightsOn is 2 and rooms[1] is at most 0.01; at t = 26.6 toggles is 6, lightsOn is 0, days is 1 and sky is at most 0.01; the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
