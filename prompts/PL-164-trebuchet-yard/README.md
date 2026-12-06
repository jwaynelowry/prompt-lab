# PL-164 · Trebuchet Yard

**Level:** Hard  
**Tech:** Three.js  
**Kind:** physics  
**On the website:** [https://wikiwayne.com/prompts/trebuchet-yard](https://wikiwayne.com/prompts/trebuchet-yard) (preview, model runs, playable builds)  

## What it tests

A miniature trebuchet: linked lever motion, sling release, ballistic range response and fracture of a breakable wall.

## Checks

- First frame: trebuchet, sling and wall span at least 50% of screen height; beam and sling are connected and the counterweight is above the axle.
- Linked motion: during the first 1.5 s after firing, beam angle, counterweight height and sling endpoint change continuously without a position jump greater than 0.5 m per 1/120 s step.
- Range response: increasing counterweight mass by 50% increases measured first-shot range by at least 20% for the same release angle.
- Real impact: a projectile hitting a wall block above 8 m/s increments wallHits once and blocksBroken once; a low-speed rebound does not increment blocksBroken.
- Attract range test: advancing 30 s produces at least 3 shots, 1 wall hit and 1 broken block, then reloads with zero console errors and no NaN projectile state.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
