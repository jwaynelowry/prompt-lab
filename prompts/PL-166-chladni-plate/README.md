# PL-166 · Chladni Plate

**Level:** Hard  
**Tech:** WebGL  
**Kind:** fluids  
**On the website:** [https://wikiwayne.com/prompts/chladni-plate](https://wikiwayne.com/prompts/chladni-plate) (preview, model runs, playable builds)  

## What it tests

16,000 sand grains on a vibrating plate in raw WebGL2: real standing-wave patterns, grains settling on still lines and pitch-matched sound.

## Checks

- Scale & zero network: grains === 16000, brass plate fills at least 70% of screen height, and `performance.getEntriesByType("resource").length === 0`.
- Nodal self-assembly: starting from a uniform random grain distribution under mode (3, 5), advancing 4 s raises `nodalRatio` from < 0.25 to >= 0.75 while all 16,000 grains stay within the plate bounds.
- Mode switching physics: switching from locked mode (3, 5) to mode (2, 7) immediately drops `nodalRatio` below 0.35 (proving grains really sat on the old nodes), then advancing 4 s re-locks `nodalRatio >= 0.72` and increments `modesLocked` by 1.
- Bow-off quiescence: disabling excitation (`drive = 0`) halts stochastic bouncing so mean grain displacement per frame drops below 0.0005 plate units within 0.5 s.
- Attract showcase: advancing 28 s hands-free visits >= 4 distinct (n, m) modes, records `modesLocked >= 3`, and logs zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
