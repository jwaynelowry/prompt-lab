# PL-198 · Geyser Cycle

**Level:** Medium  
**Tech:** Three.js  
**Kind:** landscapes  
**On the website:** [https://wikiwayne.com/prompts/geyser-cycle](https://wikiwayne.com/prompts/geyser-cycle) (preview, model runs, playable builds)  

## What it tests

Cyclical natural phenomenon with measurable phase timing, particle ballistic honesty, live countdown/pool counters.

## Checks

- first frame cone/vent/pool >=60% height
- inter-eruption intervals within 12% of period over 2 cycles
- apex >=60% height, dropletsPeak>=400, droplets show up-then-down velocity
- eruptions only at real apex crossings, poolLevelPct dips+recovers
- attract 30 s eruptions>=1 all 5 phases seen

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
