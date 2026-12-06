# PL-178 · Bar Race

**Level:** Easy  
**Tech:** SVG  
**Kind:** charts  
**On the website:** [https://wikiwayne.com/prompts/bar-race](https://wikiwayne.com/prompts/bar-race) (preview, model runs, playable builds)  

## What it tests

Data-driven bar animation where the counters match each real rank swap.

## Checks

- The page has no canvas element, has exactly 10 bars, they are sorted longest to shortest at 1975 (Marlowe first, Dunmere last), and they fill at least 70% of the screen height.
- With setView(2025), the bar values equal the formula within 0.5% (Tindra about 4,789 and Dunmere about 4,587 thousand), and every bar's length divided by its value is the same within 1%.
- Over advance(27), overtakes ends at exactly 37, which is the number of city pairs whose order at 1975 is the opposite of their order at 2025, and no pair ever swaps back.
- After advance(27.1), leaderChanges is exactly 2, years is exactly 50, and the bar in first place at the end is Tindra.
- At every frame of a 27 s run in which no slide is active (every bar has settled in its slot), the ten bars' vertical slots do not overlap (a gap of at least 4 px between neighbors); during a slide, two swapping bars may cross. The run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
