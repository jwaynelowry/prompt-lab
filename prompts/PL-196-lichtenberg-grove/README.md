# PL-196 · Lichtenberg Grove

**Level:** Medium  
**Tech:** Three.js  
**Kind:** generative  
**On the website:** [https://wikiwayne.com/prompts/lichtenberg-grove](https://wikiwayne.com/prompts/lichtenberg-grove) (preview, model runs, playable builds)  

## What it tests

Organic branching generation that reads as real Lichtenberg figures, voltage-dependent morphology, persistent fading glow.

## Checks

- first frame slab >=65% height, electrode + residual glow
- strike grows >=15 branches, fork angles 10-50 deg, longest 200-900 px
- HIGH >=2x LOW glowing pixels
- counters only on real strikes/forks, activeGlow decays
- attract 30 s strikes>=3 across >=2 voltages

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
