# PL-197 · Pendulum Wave

**Level:** Medium  
**Tech:** Three.js  
**Kind:** physics  
**On the website:** [https://wikiwayne.com/prompts/pendulum-wave](https://wikiwayne.com/prompts/pendulum-wave) (preview, model runs, playable builds)  

## What it tests

Coupled oscillator detuning producing emergent wave/chaos patterns, honest swing counting.

## Checks

- first frame 15 pendulums + beam fill width
- slowest period 14-19% longer than fastest
- traveling phase gradient at 10-14 s with spreadDeg>40
- swings only on real bottom-dead-center crossings
- attract 30 s releases>=2 swings>=100 spreadDeg varies

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
