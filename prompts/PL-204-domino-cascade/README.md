# PL-204 · Domino Cascade

**Level:** Hard  
**Tech:** Three.js  
**Kind:** physics  
**On the website:** [https://wikiwayne.com/prompts/domino-cascade](https://wikiwayne.com/prompts/domino-cascade) (preview, model runs, playable builds)  

## What it tests

Ordered propagation without physics cost, section topology integrity, full cycle cascade->finale->reset.

## Checks

- first frame >=230 standing dominoes, course >=55% height
- fall indices monotonic in course order, fallen==240 once/cascade
- split-merge both branches fall, ramp Y measurably higher
- finale once, gong rotates, ball lands in cup
- attract 30 s full cycle, dominoesFallen returns 0

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
