# PL-139 · The Deep Forge

**Level:** Hard  
**Tech:** Three.js  
**Kind:** cities  
**On the website:** [https://wikiwayne.com/prompts/the-deep-forge](https://wikiwayne.com/prompts/the-deep-forge) (preview, model runs, playable builds)  

## What it tests

Underground goblin mining city, 100+ goblins, real ore flow (chip, cart, forge, bars), stone giant wakes from the wall, ladder queues, REPAIR.

## Checks

- 100+ goblins, picks chip ore
- oreMined/barsForged match real loads
- ladder queues, no clipping
- stomp shake, scaffold breaks + rebuilds
- 50+ fps, <=40 draws, 30k+ voxels

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
