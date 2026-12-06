# PL-157 · Canyon Truss Lab

**Level:** Hard  
**Tech:** Canvas 2D  
**Kind:** physics  
**On the website:** [https://wikiwayne.com/prompts/canyon-truss-lab](https://wikiwayne.com/prompts/canyon-truss-lab) (preview, model runs, playable builds)  

## What it tests

A 2D bridge engineering sandbox: real strain and yield in truss beams, beams that snap, sprung multi-axle trucks and honest crossing counters.

## Checks

- First frame: canyon cliffs, truss bridge and river span at least 55% of the screen height, activeBeams >= 15, and static equilibrium settles with abutment pins fixed within 0.5 px.
- Honest axial stress: parking the 16 t Crane Rig at mid-span raises peakStressPct at least 3x above unloaded self-weight, with top-chord compression and bottom-chord tension showing opposite strain signs.
- Overload collapse: sending the 16 t Crane Rig onto the UNDERBRACED preset pushes peakStressPct >= 100, increments snappedBeams >= 1, and drops the vehicle into the river (plunges +1).
- Reinforced arch success: switching to ARCH TRUSS carries the 28 t Twin Freight Hauler all the way to the right cliff with snappedBeams === 0 for that run and increments crossings by 1.
- Attract showcase: running 30 s of hands-free advance() produces >= 2 crossings (light + reinforced heavy) and >= 1 mid-canyon plunge, with zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
