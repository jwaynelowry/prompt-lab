# PL-186 · Claw Crane Carnival

**Level:** Medium  
**Tech:** Canvas 2D  
**Kind:** machines  
**On the website:** [https://wikiwayne.com/prompts/claw-crane-carnival](https://wikiwayne.com/prompts/claw-crane-carnival) (preview, model runs, playable builds)  

## What it tests

Circle stacking, pendulum motion, honest grip logic and counters tied to real events.

## Checks

- At t = 0 (before any advance), after attract(false): all stats() counters are zero; prizes().length is 44; every prize speed is at most 6 units per second (or the prize is asleep); no two prizes overlap by more than 2 units (r1 + r2 - distance <= 2); every prize has x - r >= 142 and x + r <= 562 and y + r <= 526; the highest prize top (y - r) is between 300 and 420; clawPos() is (300, 238) (each within 0.5), swing() is 0 and prongs() is 38 (within 0.5); at 1280x720 layout().cabinet is at least 90% of the window height tall (at 390x844 at least 90% of the window width wide); the three buttons are each at least 56 px wide and tall; after advance(5.0) every prize is still at most 6 units per second (or asleep), the overlap rule still holds and plays is 0.
- After attract(false), at 1280x720: a real keydown of ArrowRight on window, advance(1.0), then keyup gives trolleyX() 426 (within 3) at the keyup; recording |swing()| every frame for the next 4.5 s gives a peak P1 in the first 1.2 s of at least 8 degrees, a maximum over 3.0 to 4.5 s of at most 0.25 x P1, and at least 2 sign changes of swing() (ignoring values within 0.05 degrees of zero); at the frame of the largest |swing()| clawPos().x is within 1 of trolleyX() + 140 sin(swing()); after 8.0 s in total from the keyup |swing()| is at most 0.5 and trolleyX() is 440 (within 3; the trolley coasts 14 units while braking).
- After attract(false): grab(92) (over the empty chute opening), then advance until busy() is false (at most 20 s) gives plays 1, misses 1, grabs 0, slips 0, won 0, heldId() null on every frame, and every prize within 0.5 units of where it started; then pick the topmost prize (smallest y - r) with x between 170 and 300 and grab(its x + 12), advance until busy() is false: plays 2, grabs 1, misses 1, slips 1, won 0, prizes().length 44; heldId() was that prize's id during the lift and became null on the same frame slips went to 1; after advance(3.0) more every prize is at most 6 units per second (or asleep) and the overlap rule (at most 2 units) holds again.
- After attract(false), pick the topmost prize (smallest y - r) with x between 170 and 300 and grab(its x): on the frame the prongs finish closing, heldId() is that prize's id and its x is within 16 of clawPos().x; on every frame while it is held its distance from clawPos() is at most 60; advancing until busy() is false (at most 20 s) gives plays 1, grabs 1, misses 0, slips 0, won 1, jingles 1 and prizes().length 43; on the frame won becomes 1 the delivered prize's last recorded y was between 520 and 560 and its x between 48 and 136; at that frame confetti().count is 60, and 2.2 s after that frame it is 0; on every frame of the run every prize has x - r >= 38 and x + r <= 562, no prize center is inside the divider rectangle (x 136 to 144, y 304 to 524), and any prize whose center is below y = 530 has x between 48 and 136.
- On a fresh load with the demo running: at t = 1.3 all stats() counters are zero; at t = 3.5 plays is 1 (the first DROP comes after 1.5 s and the second at least 5 s later); at t = 26.0 plays is at least 3, grabs is at least 3, won is at least 2, plays minus (grabs + misses) is 0 or 1 (1 only while busy() is true and the prongs have not yet closed), prizes().length equals 44 minus won, jingles equals won, and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
