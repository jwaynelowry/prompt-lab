# PL-176 · Mole Patch

**Level:** Easy  
**Tech:** Canvas 2D  
**Kind:** games  
**On the website:** [https://wikiwayne.com/prompts/mole-patch](https://wikiwayne.com/prompts/mole-patch) (preview, model runs, playable builds)  

## What it tests

Simple game rules done exactly (hit zone, streak multiplier, escapes) and a demo that plays a full round.

## Checks

- There are exactly 9 holes, the grid is at least 60% of the screen height, at least 1 mole is up at t = 0, and over advance(60) there are never more than 3 moles up at the same time.
- A tap on the center of a mole that is fully up adds exactly 1 to hits and 10 x the multiplier to score; a tap on an empty hole changes neither.
- Three hits in a row make the multiplier 2 (the next hit adds 20 to score), and a mole that escapes sets the streak back to 0 and adds exactly 1 to escapes.
- After advance(60) the round ends: rounds goes from 0 to 1, the results card shows the score, and a new round with TIME 60 starts 3 s later.
- In a 28 s attract loop the robot lands at least 20 hits, every mole that is not hit stays up (from the start of its rise to the start of its sinking) at least 0.5 s, and there are zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
