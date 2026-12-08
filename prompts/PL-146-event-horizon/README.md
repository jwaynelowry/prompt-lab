# PL-146 · Event Horizon

**Level:** Medium  
**Tech:** Three.js  

## What it tests

Real-time gravitational lensing shader, accretion disk, starfield, orbit camera.

## Checks

- horizon, disk and 1,000+ stars readable, subject fills 50%+
- stars and far disk warp into an Einstein ring or lensed arcs
- orbit/zoom/setCameraOrbit stay correct
- camera cannot enter the horizon
- disk rotates with the slider
- synth pulse each half-rotation
- 60 fps, 0 errors

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
