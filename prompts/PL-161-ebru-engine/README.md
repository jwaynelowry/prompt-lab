# PL-161 · Ebru Engine

**Level:** Hard  
**Tech:** WebGL  
**Kind:** fluids  
**On the website:** [https://wikiwayne.com/prompts/ebru-engine](https://wikiwayne.com/prompts/ebru-engine) (preview, model runs, playable builds)  

## What it tests

A marbling bath in raw WebGL2: real pigment advection and pressure projection, comb-driven ridges and a faithful print transfer.

## Checks

- First frame: bath spans at least 70% of the screen height, pigment occupies at least 8% of bath pixels, and no external resource files are requested.
- Advection is real: a directional stroke displaces the pigment center of mass by at least 0.08 bath units in the stroke direction while keeping pigment mass within 5% after 20 s.
- Comb feathering: one edge-to-edge comb sweep creates at least 12 alternating high-curvature ridges and increments combSweeps exactly once.
- Print fidelity: after 3 s of paper contact, the lifted print matches the bath pigment in at least 90% of sampled colored cells and increments prints exactly once.
- Attract routine: advancing 30 s produces at least 8 drops, 1 stylus stroke, 1 comb sweep and 1 lifted print, then starts a new bath with zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
