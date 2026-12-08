# PL-200 · Penrose Ascent

**Level:** Hard  
**Tech:** Three.js  
**Kind:** generative  
**On the website:** [https://wikiwayne.com/prompts/penrose-ascent](https://wikiwayne.com/prompts/penrose-ascent) (preview, model runs, playable builds)  

## What it tests

Perpetual-motion readability without visible loops, per-foot step counters, figure spread dynamics.

## Checks

- first frame tower+stair >=60% height, 4 figures visible
- every figure altitude strictly increases mod lap wrap, laps only at top plane
- stepsClimbed only on real tread changes
- figure spread >=120 deg after 30 s
- attract 30 s laps>=1 steps>=150 walkers>=1

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
