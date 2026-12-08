# PL-195 · Euler's Disk

**Level:** Medium  
**Tech:** Three.js  
**Kind:** physics  
**On the website:** [https://wikiwayne.com/prompts/eulers-disk](https://wikiwayne.com/prompts/eulers-disk) (preview, model runs, playable builds)  

## What it tests

Nonlinear rotational dynamics rendered readably, event-tied topple/rock counters, energy-dependent airtime.

## Checks

- first frame disk >=55% height, wobble nonzero
- late-tilt wobble Hz >=1.8x early-tilt
- topple exactly once per impact, rest tilt <2 deg, re-spin returns wobble
- energy dial ordering within 25%
- attract 30 s topples>=1 spinups>=2

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
