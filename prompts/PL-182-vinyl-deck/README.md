# PL-182 · Vinyl Deck

**Level:** Medium  
**Tech:** HTML/CSS  
**Kind:** ui  
**On the website:** [https://wikiwayne.com/prompts/vinyl-deck](https://wikiwayne.com/prompts/vinyl-deck) (preview, model runs, playable builds)  

## What it tests

Timed interface animation that matches the audio state, in a layout that works on a phone.

## Checks

- At t = 0: stats() is all zeros; trackIndex() is 0, position() is 0, armAngle() is 4 (within 0.1) and recordRpm() is 0; layout().deck height is at least 90% of the window height; at 1280x720 the record diameter is at least 55% of the window height (at 390x844, at least 80% of the window width); the three buttons are each at least 56 px wide and tall; document.documentElement.scrollWidth does not exceed window.innerWidth; every button and the scrubber lie inside the window.
- After attract(false) and play(): at advance(0.6) armAngle() is 14 (within 0.5) and recordRpm() is 25 (within 1); at advance(1.2) more (t = 1.8) armAngle() is 24.35 (within 0.3), recordRpm() is 33.3 (within 0.2) and position() is 0.6 (within 0.05); at advance(8.7) more (t = 10.5) turns is exactly 5, recordAngle() / 360 is between 5.59 and 5.63, position() is 9.3 (within 0.1) and armAngle() is 29.4 (within 0.3).
- After attract(false), play() and advance(2.0): a real drag on the scrubber (pointerdown at 20% of its width, pointermove to 51%, pointerup) gives seeks 1 and position() 12.24 (within 0.1), and the thumb center is within 3 px of scrubber.x + 0.51 x scrubber.w; reading notes right after the release, advance(2.0) adds exactly 6 notes (track 1 melody at 12.5, 13.0, 13.5, 14.0 and bass at 13.0, 14.0).
- After attract(false), play() and advance(2.0): reading notes just before next(), next() gives trackIndex() 1, trackChanges 1 and position() within 0.05 of 0; advance(6.25) then adds exactly 17 notes (track 2 melody at 0 to 6.0 s = 11, bass at 0 to 6.0 s = 6) and armAngle() is 27.6 (within 0.4); seek(0.99) then advance(0.4) gives position() of 24.0 (within 0.05), trackIndex() 1 and trackChanges 1; advance(0.5) more gives trackIndex() 2, trackChanges 2 and position() 0.16 (within 0.06).
- On a fresh load with the demo running: at t = 0.9 plays is 0, recordRpm() is 0 and armAngle() is 4 (within 0.1); at t = 1.3 plays is 1 and recordRpm() is between 8 and 17; at t = 10.4 seeks is 1 and position() is 18.4 (within 0.1); at t = 16.3 trackIndex() is 0, position() is 24.0 (within 0.05) and trackChanges is 0; at t = 17.0 trackIndex() is 1, trackChanges is 1 and position() is 0.5 (within 0.06); at t = 22.5 trackIndex() is 2 and trackChanges is 2; at t = 27.7 recordRpm() is 0, armAngle() is 4 (within 0.2), plays is still 1, turns equals floor(recordAngle() / 360), and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
