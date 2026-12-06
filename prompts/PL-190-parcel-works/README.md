# PL-190 · Parcel Works

**Level:** Very Hard  
**Tech:** Canvas 2D  
**Kind:** machines  
**On the website:** [https://wikiwayne.com/prompts/parcel-works](https://wikiwayne.com/prompts/parcel-works) (preview, model runs, playable builds)  

## What it tests

Inverse kinematics, timed pick-and-place on a moving belt, parcel conservation and counters tied to real events.

## Checks

- After attract(false) at t = 0: stats() has spawned 3 and picks, sorted, rejected, jams, perMin and soundTriggers all 0; parcels() lists 3 parcels in state "belt": G at x 4.38, B at x 2.58, G at x 0.78, each with y 0 (each within 0.01); arms() lists R, G and B in state "idle" with bases at (3.0, 2.6), (6.6, 2.6) and (10.2, 2.6) and tools at (3.0, 1.6), (6.6, 1.6) and (10.2, 1.6) (each within 0.02), |elbow - base| equal to 2.0 and |tool - elbow| equal to 1.6 (each within 0.01); at 1280x720 layout().subject.h is at least 612 (0.85 of 720, expected 643) and at 390x844 layout().subject.w is at least 0.9 of 390 and layout().subject.h is between 0.25 and 0.33 of 844; each arm rectangle in layout() is at least 56 x 56.
- After attract(false), advance(12.0) frame by frame: on every frame, for every arm, |elbow - base| is 2.0 and |tool - elbow| is 1.6 (each within 0.01), the elbow moved at most 0.3 since the last frame, and for any held parcel its center is within 0.03 of its arm's tool; every belt parcel's x grows by 0.02 per frame (within 0.001); stats().picks first becomes 1 at a time between 2.00 and 2.10 and binCounts().G is 1 once sorted first becomes 1, which happens at a time between 7.20 and 7.30; arm R is in state "reach" at t = 3.1, "grip" at 3.45, "carry" at 3.9, "release" at 4.45, "return" at 4.85 and "idle" at 5.3; and the first frame on which R's parcel is in state "lane" is between t = 4.33 and 4.40 with its center within 0.03 of (1.2, 2.6).
- After attract(false), advance(60.0) frame by frame: on every frame parcels().length + sorted + rejected equals spawned, every "lane" parcel has x within 0.02 of its lane (R 1.2, G 4.8, B 8.4) and the matching color, and no parcel moves more than 0.15 between two frames. At t = 60.0: spawned 43, picks 36, sorted 32, rejected 3, perMin 36, binCounts() {R 9, G 12, B 11}, parcels().length 8, soundTriggers 71 and jams 0.
- After attract(false), advance(6.9) (arm G is idle), then a real click (pointerdown and pointerup) at the center of layout().arms.G: jams is 1 and at t = 8.0 arm G is in state "jammed"; jam("G") then returns false and jams stays 1; at t = 10.2 arm G is "idle"; at t = 14.0 spawned is 12, picks 8, sorted 5, rejected 1, jams 1, perMin 15 and soundTriggers 15 (= 8 + 5 + 1 + 1), and the one rejected parcel was green.
- On a fresh load with the demo running: at t = 1.4 spawned is 4, picks 0 and parcels().length 4; at t = 3.1 picks is 1; at t = 5.3 picks is 3; at t = 26.3 spawned is 20, picks 17, sorted 11, rejected 1, perMin 33 and soundTriggers 29; at t = 28.3 (after the cut-back) spawned is 24, picks 17, sorted 13, rejected 1, parcels().length is 3 and all three arms are "idle" with their tools within 0.02 of their rest points; at t = 29.8 spawned is 25 and parcels().length is 4; and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
