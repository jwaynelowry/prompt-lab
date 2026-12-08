# PL-132 · Atlantis

**Level:** Hard  
**Tech:** Three.js  
**Kind:** cities  
**On the website:** [https://wikiwayne.com/prompts/atlantis](https://wikiwayne.com/prompts/atlantis) (preview, model runs, playable builds)  

## What it tests

Interactive 360° fiction/legend voxel diorama (public-domain Plato); concentric ring city with three water rings and two land rings, straight canal through tunnelled bridge gates, bronze/tin/red-gold walls, central temple-palace, roofed docks and springs.

## Checks

- Three water rings and two land rings alternate and stay concentric on every ray.
- Ships wait at gates and pass under bridges without clipping, counted only when moored.
- The city itself sinks 30+ units and rings flood outer to inner.
- Underwater view muffles all sound
- Raise restores within 0.01 units.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
