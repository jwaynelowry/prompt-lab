# PL-179 · Sleepy Owl

**Level:** Easy  
**Tech:** SVG  
**Kind:** creatures  
**On the website:** [https://wikiwayne.com/prompts/sleepy-owl](https://wikiwayne.com/prompts/sleepy-owl) (preview, model runs, playable builds)  

## What it tests

Three small independent motions on one character: the head turns while the body stays still.

## Checks

- The page has no canvas element, the owl has a body group, a head group, two eyes with eyelids, a beak and two feet, and at t = 0 the owl is at least 55% of the screen height with both eyes fully open.
- Over advance(20), blinks is at least 3 and the gap between consecutive blinks is always between 3 and 5 s; each blink closes the lids to at least 95% in 0.12 to 0.2 s and reopens.
- The body's vertical scale peaks at 1.03 (within 0.002) once per 3.6 s (within 0.1 s), and breaths equals the number of finished breaths (floor of the time over 3.6 s).
- The head's rotation reaches +35 then -35 degrees (each within 1 degree) on alternate turns, the body never rotates more than 0.5 degrees, and headTurns goes up by exactly 1 per turn.
- With the pointer at the far left of the screen, each pupil sits 3 to 6 px to the left of its eye center; a 28 s attract loop has at least 4 blinks, 7 breaths, 3 head turns, naps of 1, and zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
