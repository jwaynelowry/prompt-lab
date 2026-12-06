# PL-167 · Turing Reef

**Level:** Hard  
**Tech:** WebGL  
**Kind:** generative  
**On the website:** [https://wikiwayne.com/prompts/turing-reef](https://wikiwayne.com/prompts/turing-reef) (preview, model runs, playable builds)  

## What it tests

A glass dish of living coral patterns in raw WebGL2: a real GPU reaction-diffusion solver, relief shading, live seeding and regime changes.

## Checks

- First frame & self-contained: petri dish spans at least 70% of screen height, initial `coveragePct` sits between 5% and 65% (visible pattern, not blank or solid), and `performance.getEntriesByType("resource").length === 0`.
- Genuine PDE growth: advancing 3 s in CORAL regime executes >= 1,200 PDE steps and increases `coveragePct` by at least +12 percentage points with zero NaN pixels.
- Pipette seeding: dropping a chemical B bloom at an empty dish location increases local B concentration there above 0.40 and increments `bloomsSeeded` by 1.
- Regime reorganization: switching from CORAL to MITOSIS increments `regimeSwitches` by 1 and produces a measurable spatial variance / coverage shift over 4 s without wiping the dish flat to 0%.
- Attract showcase: advancing 28 s hands-free visits >= 3 regimes (`regimeSwitches >= 2`), seeds >= 1 bloom, keeps `coveragePct` healthy (8%–85%), and logs zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
