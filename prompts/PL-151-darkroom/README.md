# PL-151 · Darkroom

**Level:** Hard  
**Tech:** Three.js  
**Kind:** games  
**On the website:** [https://wikiwayne.com/prompts/darkroom](https://wikiwayne.com/prompts/darkroom) (preview, model runs, playable builds)  

## What it tests

A first-person escape room under red safelight: low-light materials, first-person controls and collision, a staged puzzle, and an image that develops in a tray.

## Checks

- First frame: the bench, enlarger and trays together span at least 50% of the screen height (projected bounding box), and the average brightness of the rendered canvas is at least 18%.
- Walls are solid: walking for 10 s straight into each wall, the bench and the closed door never brings the camera closer than 0.25 m to them.
- The photo really develops: in the DEV tray the print's average brightness drops from above 90% to below 60% over 5–7 s, in at least 4 steadily darker samples, and it does not change before the sheet enters DEV.
- Honest counters: a scripted solve ends with cluesFound = 3, printsDeveloped = 1 and escapes = 1; one scripted wrong code adds exactly 1 to wrongCodes; switching the white light on mid-development adds exactly 1 to printsRuined and turns that sheet black.
- The door opens only for the code drawn in the photo (the test reads it from the scene data and tries a wrong code first), and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
