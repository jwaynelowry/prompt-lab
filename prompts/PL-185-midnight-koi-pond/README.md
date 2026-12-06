# PL-185 · Midnight Koi Pond

**Level:** Medium  
**Tech:** Canvas 2D  
**Kind:** fluids  
**On the website:** [https://wikiwayne.com/prompts/midnight-koi-pond](https://wikiwayne.com/prompts/midnight-koi-pond) (preview, model runs, playable builds)  

## What it tests

Smooth chain-bend fish animation that stays in bounds, water shading and taps tied to real event counters.

## Checks

- At t = 0 at 1280x720: all stats() counters are zero; counts() is {koi: 12, lanterns: 5, pads: 7, fireflies: 24}; pond().b x 2 is at least 85% of the window height (the pond is 634 px tall); every body point of every koi lies inside the ellipse scaled to 0.97; every link between neighbouring body points is 14 px long (within 0.2); every lantern center lies inside the ellipse scaled to 0.9; the four corners of layout().hud lie outside the pond ellipse; the mean luminance over the whole canvas is at least 0.07 (luminance = (0.2126 R + 0.7152 G + 0.0722 B) / 255).
- At 1280x720, after attract(false), sampling koi() every 0.5 s for 20 s (40 samples): every body point of all 12 koi stays inside the ellipse scaled to 0.99; every link is 14 px long (within 0.7); the angle between neighbouring links is at most 32 degrees everywhere; each koi's speed is between 70 and 90 px/s while not seeking; and checking every single frame of the 20 s, no koi's heading changes by more than 1.6 degrees in one frame (shortest angular difference, wrapping at 360).
- At 1280x720, after attract(false) and advance(3.0): among the 12 koi pick the one whose point 100 px ahead of its head (along its heading) lies inside the ellipse scaled to 0.55 and is nearest the pond center; a real pointerdown on the canvas at that point gives taps 1, ripples 1, sounds 1 and one pellet; advance(0.5) shows a ripple with age between 0.45 and 0.55 whose radius is 45 (within 3) at the tap point; advance(0.5) more (t = 1.0 after the tap) gives fed 1, taps 1, ripples 2, sounds 2 and no pellets left; a pointerdown at (4, 4) (outside the pond) leaves taps at 1.
- At 1280x720, after attract(false) and setLayer(name, false) for "koi", "pads", "lanterns" and "fireflies": in the rectangle 240 x 120 centered on the pond center, the standard deviation of the luminance is at least 0.03 with caustics on and below 0.015 after setLayer("caustics", false); with caustics on again, at least 20% of the rectangle's pixels change by 6 or more in some color channel between advance(0) and advance(1.0); the mean luminance of the rectangle with caustics on is at least 0.12; with all layers back on, the pixel at the center of lantern 0 has red at least 200 and red minus blue at least 40.
- On a fresh load with the demo running: at t = 2.9 taps is 0; at t = 3.2 taps is 1; at t = 8.2 taps is 2; at t = 13.4 taps is 3; at t = 14.0 taps is 4; at t = 19.2 taps is 5; at t = 24.2 taps is 6; at t = 27.7 taps is 6, fed is at least 5, ripples equals taps + fed, sounds equals taps + fed, and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
