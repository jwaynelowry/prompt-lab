# PL-158 · Primordial Matrix

**Level:** Hard  
**Tech:** WebGL  
**Kind:** fluids  
**On the website:** [https://wikiwayne.com/prompts/primordial-matrix](https://wikiwayne.com/prompts/primordial-matrix) (preview, model runs, playable builds)  

## What it tests

A microscope view of 4,000 particle-life organisms in raw WebGL2: spatial-grid physics, a force matrix, chase versus crystal behavior and zoom.

## Checks

- Scale & framing: agents === 4000, the microscope slide fills at least 70% of the screen height, and zero external network files are requested (`performance.getEntriesByType("resource").length === 0`).
- Steric repulsion (no point collapse): after 5 s of simulation under maximum +1.0 self-attraction, fewer than 2% of sampled neighbor pairs sit closer than `0.35 * r_min`, and all 4,000 agents remain inside the slide radius.
- Asymmetric chase vs symmetric crystal: under an antisymmetric predator matrix (`M[0][1] = +0.9, M[1][0] = -0.9`), meanSpeed after 4 s is at least 2.2x higher than under a symmetric crystal matrix (`M[a][b] = M[b][a]`).
- Live genome & pipette response: switching presets increments mutations by 1 and measurably changes `clusters` by >= 20% within 3 s; dropping a nutrient pulse increments nutrientDrops by 1 and draws nearby organisms inward.
- Smooth 4,000-agent runtime: 28 s of hands-free advance() visits >= 3 genomes with mutations >= 2, nutrientDrops >= 1, and zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
