# GB-168 · Storm In A Teacup

**Level:** Medium  
**Tech:** Three.js  
**Kind:** fluids  
**On the website:** [https://wikiwayne.com/prompts/storm-in-a-teacup](https://wikiwayne.com/prompts/storm-in-a-teacup) (preview, model runs, playable builds)  

## What it tests

Vortex actually carries the boat; spoon hits flip only on overlap; SUGAR and CAPSIZES match visible events; tea darkens with BREW; playable in about 60 s on iPhone and desktop. Intended for Google Labs Pillowfort plus the usual chat and agent models; same prompt text for every model.

## Checks

- cup fills the first frame and the boat never leaves the tea
- no-input current spins the boat at least 30 deg/s and the spoon knocks it over on real contact
- SUGAR rises only when the boat touches a cube still larger than 2 px, and untouched cubes shrink away in 8 s
- BREW and tea color stay in sync
- win/lose screens match the real score

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
