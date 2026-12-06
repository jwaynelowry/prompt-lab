# PL-173 · Rainy Study Nook

**Level:** Easy  
**Tech:** SVG, HTML/CSS  
**Kind:** rooms  
**On the website:** [https://wikiwayne.com/prompts/rainy-study-nook](https://wikiwayne.com/prompts/rainy-study-nook) (preview, model runs, playable builds)  

## What it tests

A cozy mood built from layered SVG, plus a deterministic time loop that matches real time.

## Checks

- The page has no canvas element and no external image, has exactly 14 rain drops on the glass, and the nook fills at least 70% of the screen height at t = 0.
- Over advance(20), every drop's y position never decreases except when it is placed back at the top after landing, and dropsLanded equals the number of drops that reached the sill.
- Exactly 1 lightning flash starts every 9 s (within 0.1 s): after advance(27.2), flashes is 3, and the window's brightness peaks during each flash.
- Toggling the lamp changes the lamp glow opacity from at least 0.8 to at most 0.1 within 0.5 s and back, and lampToggles goes up by exactly 1 each time.
- advance(28) of attract mode shows at least 10 drops landed, 3 flashes, 2 lamp toggles, and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
