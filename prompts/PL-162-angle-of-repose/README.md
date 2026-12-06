# PL-162 · Angle of Repose

**Level:** Hard  
**Tech:** Canvas 2D  
**Kind:** physics  
**On the website:** [https://wikiwayne.com/prompts/angle-of-repose](https://wikiwayne.com/prompts/angle-of-repose) (preview, model runs, playable builds)  

## What it tests

A sandpile observatory with 3,000 colliding grains: material-specific repose angles, avalanche detection and exact grain conservation.

## Checks

- First frame: cell and heap span at least 55% of screen height, grains >= 3000, and at least three grain size classes are visible.
- Containment and separation: after 15 s at 0° tilt, no grain is outside the glass cell or below the floor and fewer than 2% of same-size neighbors overlap by more than 20% of a grain diameter.
- Repose threshold: dry sand remains stable below 32° but produces a measured avalanche after crossing 34°, with avalanches +1; damp sand remains stable at 40° and avalanches after crossing 46°.
- Feed conservation: 120 added grains increase grains by exactly 120; grains lost through the open outlet appear in the catch tray, so cell + catch + outlet = initial + fed.
- Attract experiment: advancing 30 s visits all three materials, records at least two avalanches, and leaves no NaN grain positions or console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
