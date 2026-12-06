# PL-183 · Storm Map

**Level:** Medium  
**Tech:** Canvas 2D  
**Kind:** charts  
**On the website:** [https://wikiwayne.com/prompts/storm-map](https://wikiwayne.com/prompts/storm-map) (preview, model runs, playable builds)  

## What it tests

Data-driven animation where counters match real threshold crossings and the rain field follows a given formula.

## Checks

- At t = 0 at 1280x720: the canvas fills the window; stats() is { warnings 0, active 0, selections 0, scrubs 0, hour 0 }; layout().island.h is between 475 and 490 px (about 481), its center is within 3% of the window center, and layout().towns are within 3 px of (472, 299), (614, 508), (730, 327), (815, 259) and (594, 234); echoCover() is 0.066 (within 0.01); selected() is -1.
- After attract(false): setHour(6) gives rainAt(0) = 0.959 (within 0.03); setHour(12) gives rainAt(2) = 0.708 (within 0.03), echoCover() = 0.224 (within 0.02) and stats().active = 1; setHour(18) gives rainAt(3) = 1.457 (within 0.03); at the end scrubs is 3, warnings is 0 and hour is 18.
- After attract(false) and play(): advance(6.4) gives hour 6.4 (within 0.02) and warnings 1; advance(2.8) more (hour 9.2) gives warnings 3; advance(2.8) more (hour 12.0) gives warnings 4; advance(2.1) more (hour 14.1) gives warnings 5 and active 1; advance(15) more gives hour 24 (playback stopped), warnings exactly 7 and active 0; advance(1) more leaves hour 24 and warnings 7.
- After attract(false): a real pointerdown and pointerup at the slider's horizontal 50% (slider.x + 0.5 x slider.w, vertical center) gives hour 12.0 (within 0.2), scrubs 1 and warnings 0; a real drag (pointerdown at 50%, pointermove to 25%, pointerup) gives hour 6.0 (within 0.2), scrubs 2, and the thumb center within 3 px of slider.x + 0.25 x slider.w; then a real tap at layout().towns[2] gives selected() 2 and selections 1; tapping it again gives selected() -1 and selections 1; tapping layout().towns[4] gives selected() 4 and selections 2; tapping the empty ocean at (40, 360) gives selected() -1 and selections 2.
- On a fresh load with the demo running: at t = 1.2 hour is 12.0 (within 0.05) and scrubs is 1; at t = 1.9 hour is 0 and scrubs is 2; at t = 2.1 hour is 0.1 (within 0.05); at t = 7.5 hour is 5.5 (within 0.05) and warnings is 1; at t = 8.4 selections is 1 and selected() is 0; at t = 18.4 hour is 16.4 (within 0.05), selections is 2 and selected() is 3; at t = 26.5 hour is 24, warnings is 7, active is 0 and selected() is -1; the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
