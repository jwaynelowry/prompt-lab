# PL-160 · Silk Wind

**Level:** Hard  
**Tech:** Three.js  
**Kind:** physics  
**On the website:** [https://wikiwayne.com/prompts/silk-wind](https://wikiwayne.com/prompts/silk-wind) (preview, model runs, playable builds)  

## What it tests

Three parachute landings in a wind tunnel: cloth pressure, tether constraints, damage response, ground collision and measured landing classes.

## Checks

- First frame: canopy, payload and targets span at least 50% of screen height; canopy has at least 1,000 vertices and all 12 suspension lines have finite positive lengths.
- Cloth/tether integrity: after 20 s of windy descent, no cloth vertex becomes NaN, every suspension line stays within 8% of its rest length, and the payload never crosses below the ground plane.
- Vent effect: releasing a red gore decreases effective canopy area by at least 12%, increases average descent speed by at least 15% over the next 3 s, and increments ventEvents exactly once.
- Landing classification: controlled descent produces a soft landing below 2.0 m/s; a fully vented descent produces a hard landing above 4.5 m/s, and both counters increment exactly once.
- Attract showcase: advancing 30 s hands-free completes at least two landings, includes at least one vent event, and finishes with a repaired canopy and no console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
