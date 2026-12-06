# PL-156 · Glassblower's Kiln

**Level:** Hard  
**Tech:** Three.js  
**Kind:** fluids  
**On the website:** [https://wikiwayne.com/prompts/glassblowers-kiln](https://wikiwayne.com/prompts/glassblowers-kiln) (preview, model runs, playable builds)  

## What it tests

Shaping hot glass at a workbench: real-time lathe sculpting with volume conservation, heat stiffening, glow-to-glass shading and a shelf of finished vessels.

## Checks

- First frame: the blowpipe parison and workbench span at least 50% of the screen height, tempC starts above 950°C, and the parison spins continuously.
- Thermal stiffening: puffing for 1.5 s at >950°C expands maximum vessel radius by at least 35%, whereas puffing for 1.5 s when cooled below 550°C changes radius by less than 3%.
- Jack sculpting: pressing the jacks at the mid-section narrows that ring by at least 18%, nudges neighboring rings outward, and increments neckings by exactly 1.
- Cooling & color transition: as tempC drops from 1,050°C to 250°C, emissive orange intensity falls by over 85% while jewel-glass transmission color remains clearly visible on the annealer shelf.
- Attract cycle: advancing 28 s hands-free completes at least 1 sculpted vessel with neckings >= 1 and vesselsAnnealed >= 1, places the cooled vessel on the shelf, starts a new gather in a different jewel color, and logs zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
