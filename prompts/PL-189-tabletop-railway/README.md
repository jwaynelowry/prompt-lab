# PL-189 · Tabletop Railway

**Level:** Very Hard  
**Tech:** Three.js  
**Kind:** rooms  
**On the website:** [https://wikiwayne.com/prompts/tabletop-railway](https://wikiwayne.com/prompts/tabletop-railway) (preview, model runs, playable builds)  

## What it tests

Graph-based train control with safe block reservation, cars that follow a path and rules that cannot break safety.

## Checks

- After attract(false) at t = 0: checkpoints, signalStops, switchThrows, refusals and holds are 0 and minGap is between 1.3 and 1.8; segments() gives O1 17.425, O2 13.425, I1 9.027, I2 13.027, C1 2.557 and C2 2.557 (each within 0.01); trains() has 3 trains of 4 cars with speed 0 and heads at Cedar O1 offset 12.0, Birch I2 offset 6.0, Maple O2 offset 7.0 (each within 0.01); switches() reports S1 and S2 straight and not moving; signals() reports all six segments "G"; every car center has onTrack at most 0.02; scenery() has one station within 0.1 of (0, 0) and 10 trees, each with onTrack at least 0.9 and |x| <= 6.8, |y| <= 4.3; at 1280x720 layout().table.h is at least 432 (expected about 499), at 390x844 layout().table.w is between 331 and 390; every r in layout() is at least 28.
- After attract(false), advance(8.0) frame by frame: on every frame each train's speed is between 0 and 2.401 (and drops by at most 0.08 per frame while above 0.15), the center distance from the locomotive to car 1 is 0.50 and from each car to the next is 0.45 (each within 0.04), and every car center has onTrack at most 0.02; at some frame a train's speed reaches 2.4 (within 0.01); at t = 8.0 Birch's head is on I2 with an offset between 0.4 and 1.2 and its speed is 2.4 (within 0.01).
- After attract(false): throwSwitch("S2") returns true and after advance(0.5) switches().S2 is "diverge" and not moving and switchThrows is 1; at t = 4.0 Cedar's head is on O1 with an offset within 0.1 of 16.125 and speed at most 0.01, signals().O1 is "R" and signalStops is 1; at t = 7.0 Maple's head is on C1 with an offset within 0.1 of 1.257 and speed at most 0.01, signalStops is 2, signals().C1 is "R"; throwSwitch("S1") then returns false, refusals is 1, switches().S1 is still "diverge" and switchThrows is 3.
- After attract(false), run 120 s (7,200 ticks) with this script: every 120 ticks call throwSwitch, alternating "S1" and "S2" (refusals are fine); at t = 10, 20, ... 110 s call holdTrain, cycling Cedar, Birch, Maple, with 3.0 s. On every tick: minGap is at least 0.6, every speed is between 0 and 2.401, no speed drops by more than 0.08 from one tick to the next while speed is above 0.15, and every car has onTrack at most 0.02. At the end: holds is 11; stats().checkpoints equals the number of times, counted by the test from trains() head.seg frame by frame, that a head entered its own checkpoint segment; stats().signalStops equals the number of events the test counts, frame by frame, where a train's speed went from above 0.01 to at most 0.01 while signals() for its head segment was "R" and held was false; signalStops is at least 8, checkpoints is at least 10, every train's distance is at least 100, and each train's distance is within 0.5 of the sum, over all ticks, of its speed / 60.
- On a fresh load with the demo running: at t = 2.5 switchThrows is 1, signalStops 0 and checkpoints 0; at t = 4.3 signalStops is 1, checkpoints is 2 and switchThrows is 1; at t = 26.0 signalStops, checkpoints and switchThrows are each between 4 and 6; minGap is at least 1.0 on every tick of the 28 s; at t = 27.9 note the three counters, at t = 28.4 they are unchanged, switches() reports both straight, Cedar's head is within 0.3 of O1 offset 12.0, Birch's within 0.3 of I2 offset 6.0 and Maple's within 0.3 of O2 offset 7.0; and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
