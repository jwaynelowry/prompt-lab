# PL-145 · Glass Tank

**Level:** Hard  
**Tech:** Three.js  

## What it tests

SPH/PBF fluid, tilt with world gravity, sealed tank walls, honest pour and spill counts.

## Checks

- 1,200+ particles read as a connected liquid, caustics in first frame
- tilt settles to a world-level surface, no wall tunneling
- pour past ~80 deg
- spilled matches particles that left
- RESET returns them
- paddle or finger makes a visible splash
- 50+ fps, touch tilt, 0 errors

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
