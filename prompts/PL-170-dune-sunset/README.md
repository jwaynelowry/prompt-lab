# PL-170 · Dune Sunset

**Level:** Easy  
**Tech:** SVG  
**Kind:** landscapes  
**On the website:** [https://wikiwayne.com/prompts/dune-sunset](https://wikiwayne.com/prompts/dune-sunset) (preview, model runs, playable builds)  

## What it tests

Five desert dune layers that slide at exact parallax ratios under a smooth sky blend, drawn only in SVG.

## Checks

- At t = 0 the page has no canvas element, exactly 5 dune layers with 5 different fill colors, and the dunes cover at least 55% of the screen height.
- After setCamera(0) then setCamera(600), the measured horizontal shift of the five layers is 60, 150, 270, 420 and 600 px (each within 2%), and the sun has not moved sideways.
- advance(25.2) brings the sun's disc completely below the horizon, the sunsets counter goes from 0 to exactly 1, and the sky's top color gets at least 40% darker.
- Over advance(25.2), birdsCrossed ends at exactly 3, and every bird's x position only ever increases.
- starsLit is 0 at t = 0 and at least 50 after advance(25.2), every lit star has opacity above 0.5, and the whole run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
