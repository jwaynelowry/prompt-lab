# PL-201 · Storm Mill

**Level:** Medium  
**Tech:** Three.js  
**Kind:** machines  
**On the website:** [https://wikiwayne.com/prompts/storm-mill](https://wikiwayne.com/prompts/storm-mill) (preview, model runs, playable builds)  

## What it tests

Wind->sail->pump causal chain, hysteresis reefing, honest stroke/water coupling.

## Checks

- first frame mill/sails/trough >=60% height
- sail rpm ordering + ~4 s spin-up inertia
- reefing once per crossing with visible furl
- pumpStrokes only at TDC crossings, particles only while rod moves
- attract 30 s gusts>=1 reefings>=1 strokes>0

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
