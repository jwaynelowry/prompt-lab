# GB-158 · Highline Viaduct

**Level:** Hard  
**Tech:** Three.js  
**Kind:** machines  
**On the website:** [https://wikiwayne.com/prompts/highline-viaduct](https://wikiwayne.com/prompts/highline-viaduct) (preview, model runs, playable builds)  

## What it tests

Train cars following a real curve on a 7-arch viaduct, signals driven by real track state, persistent rubble cleared cube by cube., seed 158.

## Checks

- rays pass through all 7 arches
- wheels within 0.15 of track
- never passes red, red only while rubble on track
- 300+ rubble cubes at rest
- Trips/Passengers equal observed events.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
