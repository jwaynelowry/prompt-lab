# PL-175 · Gear Train

**Level:** Easy  
**Tech:** SVG  
**Kind:** machines  
**On the website:** [https://wikiwayne.com/prompts/gear-train](https://wikiwayne.com/prompts/gear-train) (preview, model runs, playable builds)  

## What it tests

Gear geometry worked out from tooth counts (spacing and mesh phase) and exact speed ratios.

## Checks

- There are exactly 7 gears with 12, 24, 16, 32, 20, 40 and 14 teeth, each neighboring pair has its centers apart by the sum of its pitch radii within 0.5 px, and the train is at least 60% of the screen height.
- After advance(10) at 30 rpm, the measured rotation of every gear matches 30 x teeth(1) / teeth(n) rpm within 0.5%, and the directions alternate clockwise and counter-clockwise.
- At the contact point of every neighboring pair, a tooth of one gear sits in the gap of the other (within 5 degrees), at t = 0 and again after advance(10).
- turns equals floor(rotation / 360 degrees) for every gear (within 1) after advance(20), and reversing the driver makes all seven gears turn the other way within 1 frame and adds exactly 1 to reversals.
- A 28 s attract loop shows at least 1 reversal, driverTurns of at least 10, and zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
