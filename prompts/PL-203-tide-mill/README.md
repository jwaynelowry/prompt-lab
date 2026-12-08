# PL-203 · Tide Mill

**Level:** Medium  
**Tech:** Three.js  
**Kind:** machines  
**On the website:** [https://wikiwayne.com/prompts/tide-mill](https://wikiwayne.com/prompts/tide-mill) (preview, model runs, playable builds)  

## What it tests

Mechanical power transmission readability, flow->speed->throughput chain, honest revolution counting.

## Checks

- first frame wheel >=50% height, water flowing
- stone/wheel rpm ratio within 5% at 3 flows
- rpm 100% vs 20% >=4x, stops <3 s at 0%
- sacksFilled once at capacity, flourPct resets, grain only while grinding
- attract 30 s sacks>=1 rev>=15 flow dip+recovery

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
