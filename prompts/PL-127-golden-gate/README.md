# PL-127 · Golden Gate

**Level:** Hard  
**Tech:** Three.js  
**Kind:** cities  
**On the website:** [https://wikiwayne.com/prompts/golden-gate](https://wikiwayne.com/prompts/golden-gate) (preview, model runs, playable builds)  

## What it tests

Interactive 360° USA landmark voxel diorama; San Francisco Bay-inspired strait with an international-orange suspension bridge (120-unit main span, 52-unit towers with open portals, sagging main cables, 100+ suspenders per side, open deck truss) and a rolling cube fog bank.

## Checks

- Cables sag in a smooth curve and every sampled suspender touches cable and deck.
- Fog spills over the ridge and buries the deck while both tower tops stay above it.
- Cable bundle thickens per visible wheel pass
- timeline restores within 0.01 units.
- Load dip peaks under the truck and decays

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
