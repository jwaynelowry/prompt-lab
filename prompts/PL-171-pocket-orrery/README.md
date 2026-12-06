# PL-171 · Pocket Orrery

**Level:** Easy  
**Tech:** Canvas 2D  
**Kind:** space  
**On the website:** [https://wikiwayne.com/prompts/pocket-orrery](https://wikiwayne.com/prompts/pocket-orrery) (preview, model runs, playable builds)  

## What it tests

Six planets circling at constant speeds taken from real orbit ratios, with counters tied to line-ups.

## Checks

- At t = 0 there are exactly 6 planets and 6 rings, all planets at angle 0, and the outermost ring is at least 80% of the shorter screen side across.
- After advance(47.6) (11.9 Earth years at 1x), laps is exactly [49, 19, 11, 6, 1, 0] and earthYears is 11.
- Over advance(8) at 1x, the measured angular speed of Mercury divided by that of Earth is 4.153 within 1%, and Jupiter's angle is 360 x t / 47.448 degrees within 0.5.
- Detect meetings with a swept test (compare the angle gap on the previous and the current step, so a fast planet cannot skip past the 2 degree window between two steps). At 1x, every time lineups goes up, the angle gap between Earth and the lined-up planet is under 5 degrees (one step can move about 4.7 degrees), and lineups never changes without a gold line on screen.
- Switching to 16x makes each planet's angle advance 16 times faster per second within 2%, and a full 28 s attract loop has laps[2] of at least 6 with zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
