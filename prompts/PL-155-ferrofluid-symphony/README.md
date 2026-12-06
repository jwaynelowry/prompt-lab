# PL-155 · Ferrofluid Symphony

**Level:** Hard  
**Tech:** Three.js  
**Kind:** fluids  
**On the website:** [https://wikiwayne.com/prompts/ferrofluid-symphony](https://wikiwayne.com/prompts/ferrofluid-symphony) (preview, model runs, playable builds)  

## What it tests

A pool of magnetic liquid that grows spikes: a displaced shiny surface with volume conservation, 3D magnet tracking and ripple collapses.

## Checks

- First frame: the brass dish and ferrofluid pool span at least 50% of the screen height, and at least 12 distinct surface maxima rise >= 6 mm above the resting plane with zero console errors.
- Volume conservation: across low, medium and maximum field strength, average pool surface height stays within 2 mm of the resting plane while peakHeightMm exceeds 22 mm at full field.
- Wand tracking: moving the magnet wand to 3 different quadrants shifts the highest spike centroid into that same quadrant within 0.5 s each time.
- Bridge & polarity drop: lowering the wand under 4.5 cm pulls peakHeightMm above 28 mm and increments bridges by 1; triggering a polarity drop increments polarityDrops by 1 and decays activeSpikes to 0 within 0.9 s.
- Attract showcase: 28 s of hands-free advance() visits at least 3 presets, records >= 1 bridge and >= 1 polarity drop, and keeps all fluid vertices inside the brass dish radius.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
