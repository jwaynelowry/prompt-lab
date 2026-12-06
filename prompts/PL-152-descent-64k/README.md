# PL-152 · Descent 64K

**Level:** Hard  
**Tech:** WebGL  
**Kind:** generative  
**On the website:** [https://wikiwayne.com/prompts/descent-64k](https://wikiwayne.com/prompts/descent-64k) (preview, model runs, playable builds)  

## What it tests

A 32-second dive in raw WebGL2 under a 64 KB file budget: shader craft, seawater light physics, a timed camera path and beat-synced visuals.

## Checks

- Size and self-contained: bytes is under 65,536 and the page requested no files at all (performance.getEntriesByType("resource") is empty).
- Seawater light: measured from the rendered canvas, the ratio of average red to average blue at 150 m is under one third of that ratio at 5 m, and the average brightness at 600 m is under half of that at 5 m.
- Timeline: advance() to 8.5 s, 16.5 s and 22.5 s gives zone 2, 3 and 4; one full dive plus the fade takes 33 s ± 0.2 s, and loops goes up by exactly 1.
- Beat sync: light pulses start every 0.5 s ± 20 ms through SUNLIT and TWILIGHT (at least 20 pulses checked), on the same clock the audio is scheduled with.
- Fish: at least 200 fish exist in SUNLIT, no two fish centers stay closer than one body length for more than 3 frames in a row, fish within 2 m of the camera move away from it, and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
