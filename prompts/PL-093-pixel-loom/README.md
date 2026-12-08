# PL-093 · Pixel Loom

**Level:** Medium  
**Tech:** Canvas 2D  
**Kind:** generative  
**On the website:** [https://wikiwayne.com/prompts/pixel-loom](https://wikiwayne.com/prompts/pixel-loom) (preview, model runs, playable builds)  

## What it tests

A mystery picture appears one thread at a time from the bottom up; you keep watching to guess it, and the helper robot fixes snapped threads on the way.

## Checks

- Crisp integer-scaled pixels, 48+ warp threads
- Every row shows shed open + shuttle pass + beater
- plain-weave over-under visible
- 3 snaps each mended by the robot, knots stay visible, counter matches
- Final grid matches target cell by cell

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
