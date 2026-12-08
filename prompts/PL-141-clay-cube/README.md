# PL-141 · Clay Cube

**Level:** Hard  
**Tech:** Three.js  
**Kind:** games  
**On the website:** [https://wikiwayne.com/prompts/clay-cube](https://wikiwayne.com/prompts/clay-cube) (preview, model runs, playable builds)  

## What it tests

Legal animated layer turns, touch dragging, inverse-move auto-solve, color-stable cubies.

## Checks

- 3x3x3, centers stay on opposite pairs
- drag turns 9 cubies together 90 degrees, no mid-turn recolor
- SCRAMBLE is 20+ seeded legal turns
- SOLVE is inverse replay, isSolved only when faces are uniform
- 60 fps, touch, 0 errors

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
