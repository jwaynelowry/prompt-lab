# PL-153 · Pop! 10,000 FPS

**Level:** Hard  
**Tech:** Three.js  
**Kind:** fluids  
**On the website:** [https://wikiwayne.com/prompts/pop-10000-fps](https://wikiwayne.com/prompts/pop-10000-fps) (preview, model runs, playable builds)  

## What it tests

A water balloon popped in slow motion: soft-body tearing, water that holds its shape then splashes, true time scaling and refractive water.

## Checks

- Before the pop, the balloon fills at least 50% of the screen height, and no water vertex or particle sits outside the skin.
- Tear: after a scripted pop, the tear front reaches the far side 1.5–3 ms (simulated) after the prick, with 2–4 cracks and at least 6 shreds.
- Floating shape: 4 ms after the prick, skin covers less than 30% of the water surface, while the water's height and width are still within 10% of the balloon's size.
- Fall and splash: the water reaches the tray within 15% of the free-fall time from its height, splashes goes up by exactly 1 per pop, and no water ever ends up below the tray surface.
- Real slow motion: stepping the same pop at 1x and at 1/1,000x gives the same physical state at the same simulated time (positions within 1 mm), proving slow motion is real time-scaling and not a separate canned animation; the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
