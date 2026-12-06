# PL-154 · Gumdrop Gauntlet

**Level:** Medium  
**Tech:** Canvas 2D  
**Kind:** games  
**On the website:** [https://wikiwayne.com/prompts/gumdrop-gauntlet](https://wikiwayne.com/prompts/gumdrop-gauntlet) (preview, model runs, playable builds)  

## What it tests

A 30-racer obstacle race: many-body 2D physics, spinning sweepers, a torque seesaw, varied AI racers and honest race counters.

## Checks

- All 30 racers exist, and over 20 s of simulated racing no two racers overlap by more than 3 px for more than 2 frames in a row.
- Every sweeper hit pushes the racer in the sweeper's direction of motion and adds exactly 1 to knockdowns; no racer ever passes through a sweeper, a platform or the ground.
- With racers placed on only one side of the seesaw, its angle tips toward that side within 1 s, three times in a row, switching sides.
- qualified stops at exactly 10 and matches the number of racers whose bodies crossed the finish line; slimeFalls matches the number of slime respawns.
- A full AI race run with advance() ends in 25–30 s of game time, races goes up by exactly 1, and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
