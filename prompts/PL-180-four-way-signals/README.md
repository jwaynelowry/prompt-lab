# PL-180 · Four-Way Signals

**Level:** Medium  
**Tech:** Canvas 2D  
**Kind:** cities  
**On the website:** [https://wikiwayne.com/prompts/four-way-signals](https://wikiwayne.com/prompts/four-way-signals) (preview, model runs, playable builds)  

## What it tests

Cars that follow the rules (no red runs, no overlaps) and a tap that retimes the light without cutting a running green.

## Checks

- At t = 0: the canvas fills the window and layout().scale equals min(width, height) / 720; lightState() is NS_GREEN with age 0; cars() has exactly 10 cars; the 6 east-west cars have speed 0 and fronts within 1 u of 566, 512, 458 (east) and 714, 768, 822 (west); the 4 north-south cars have speed 90 (within 1) and fronts within 1 u of 170, 90 (south) and 550, 630 (north); stats() is all zeros except green = 6.
- After attract(false) and advance(59.5) at the default timing: redRuns is 0; cycles is exactly 5 (green phases begin at 10, 20, 30, 40 and 50 s); and at every frame no two car rectangles overlap (including inside the intersection) and every pair of consecutive cars in one lane has at least 8 u of gap.
- After attract(false), advance(9.5): the leading east-west car on each side is still stopped (speed 0) with its front within 1 u of 566 and 714, every stopped east-west car has a gap of 12 to 20 u to the car ahead, and stops is at least 3. Then advance(1.5) more (t = 11.0): both lead east-west cars have speed above 10 u/s and fronts past their stop lines (past x = 570 eastbound, below x = 710 westbound), and redRuns is 0.
- After attract(false), tap() once at t = 0 (green becomes 9, retimes 1): lightState().phase is EW_GREEN after advance(12), EW_YELLOW after 8 s more (t = 20), ALL_RED after 2 s more (t = 22) and NS_GREEN after 2 s more (t = 24), with cycles equal to 2 at t = 24; then two more tap() calls give green 4 and then green 6, and retimes is 3.
- On a fresh load with the demo running, and watching cars() every frame: at t = 1.9 retimes is 0; at t = 2.4 retimes is 1 and green is 9; at t = 21.9 cycles is 1 and retimes is 1; at t = 22.4 retimes is 2 and green is 4; at t = 24.0 lightState().phase is NS_GREEN and cycles is 2; at t = 28.5 passed is at least 6 and equals the number of cars that left cars() with their rear beyond a screen edge, and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
