# PL-168 · Fresnel Beacon

**Level:** Hard  
**Tech:** Three.js  
**Kind:** machines  
**On the website:** [https://wikiwayne.com/prompts/fresnel-beacon](https://wikiwayne.com/prompts/fresnel-beacon) (preview, model runs, playable builds)  

## What it tests

A stormy lighthouse lantern room: low-light brass and glass, volumetric fog beams, an exact gear ratio and beams that detect passing ships.

## Checks

- First frame: lantern room, Fresnel lens and volumetric beams fill at least 55% of screen height, average canvas brightness is >= 14% (readable stormy twilight, not black), and zero console errors occur.
- Clockwork gear ratio: advancing 6 s rotates the main lens carriage continuously and keeps pinion-to-main-gear angular ratio within 1% of 3.0:1.
- Honest beam-crossing detection: sweeping a beam across a ship's exact bearing triggers its signal flash and increments `shipsGuided` by 1, whereas freezing the lens aimed away from all ships adds 0 over 5 s.
- Speed & foghorn controls: doubling `lensRpm` halves the time per full revolution (`beamSweeps +1`) within 5%, and triggering the foghorn increments `foghorns` by 1.
- Attract night watch: advancing 30 s hands-free records `beamSweeps >= 2`, `shipsGuided >= 3`, and `foghorns >= 1`, with zero NaN transforms or console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
