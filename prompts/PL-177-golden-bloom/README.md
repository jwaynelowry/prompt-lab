# PL-177 · Golden Bloom

**Level:** Easy  
**Tech:** Canvas 2D  
**Kind:** generative  
**On the website:** [https://wikiwayne.com/prompts/golden-bloom](https://wikiwayne.com/prompts/golden-bloom) (preview, model runs, playable builds)  

## What it tests

Exact sunflower seed placement at the golden angle, with the spiral families clearly visible.

## Checks

- At t = 0 the flower (petals) is at least 70% of the screen height, and 89 seeds are already placed.
- After advance(10), seeds has grown by exactly 600 (within 1), and getSeed(500) has r = c x sqrt(500) and an angle of 500 x 137.508 degrees (mod 360), both within 0.5 px / 0.1 degrees.
- After advance(26) from the start of a bloom (1,597 seeds are reached at about 25.1 s), there are exactly 1,597 seeds on screen, blooms is 1, and no two seed centers are closer than 1.2 x c.
- With the "21 spirals" highlight on at 1,597 seeds, exactly 76 seeds (within 1) are highlighted, all of them with n mod 21 = 0, and highlights goes up by 1.
- After a nudge and its easing back, getSeed(500) is back at its exact old position within 0.5 px, nudges goes up by 1, and there are zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
