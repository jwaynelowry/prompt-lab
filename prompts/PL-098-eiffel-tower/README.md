# PL-098 · Eiffel Tower

**Level:** Hard  
**Tech:** Three.js  
**Kind:** cities  
**On the website:** [https://wikiwayne.com/prompts/eiffel-tower](https://wikiwayne.com/prompts/eiffel-tower) (preview, model runs, playable builds)  

## What it tests

An iron-lattice tower diorama made of cubes: open arches, moving lifts, reversible assembly and a wind response that depends on height.

## Checks

- The open iron lattice and all four arches hold up from the rear
- Lift cars follow their tracks, stop and board visibly
- Explode and reassemble restores sampled cubes within 0.01 units
- Wind response is height-weighted, decays and is labeled as an interpretation

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
