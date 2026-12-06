# PL-172 · Night Windows

**Level:** Easy  
**Tech:** Canvas 2D  
**Kind:** cities  
**On the website:** [https://wikiwayne.com/prompts/night-windows](https://wikiwayne.com/prompts/night-windows) (preview, model runs, playable builds)  

## What it tests

City windows that switch off one at a time, with counters that match every visible change.

## Checks

- At t = 0 there are exactly 14 buildings and 240 windows, at least 210 of them lit, the clock reads 9:00 PM, and the skyline is at least 60% of the screen height.
- Over advance(24), the number of lit windows only ever goes down (no taps), no frame has more than 2 switch-offs, and exactly 8 windows are lit when the clock reads 12:00 AM.
- windowsOff equals the real drop in lit windows, and windowsOn stays 0 until the wake-up begins.
- chimes goes from 0 to exactly 12 at midnight, spaced 0.2 s apart (within 0.05 s), and never changes at any other time.
- After advance(29.5) from the start the city has woken: at least 230 windows are lit again, windowsOn equals the number of windows switched back on, the clock reads 9:00 PM, and there are zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
