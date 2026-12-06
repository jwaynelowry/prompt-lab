# PL-174 · Steel Cradle

**Level:** Easy  
**Tech:** Canvas 2D  
**Kind:** physics  
**On the website:** [https://wikiwayne.com/prompts/steel-cradle](https://wikiwayne.com/prompts/steel-cradle) (preview, model runs, playable builds)  

## What it tests

Clean, steady click timing in a five-ball cradle, with the resting balls staying perfectly still.

## Checks

- With five balls at rest (use a setup call or a quick release from 0 degrees), the gap between neighbors is 0 within 1 px, and the whole cradle is at least 65% of the screen height.
- Lift 1 ball to 35 degrees and release: the first strike happens at T / 4 = 0.3875 s after release (within 3%), exactly 1 ball leaves the other end reaching 34.6 degrees or more, and the middle three balls never move more than 0.5 px.
- Lift 3 balls and release: exactly 3 balls leave the other end, and the 2 that were not lifted never move more than 0.5 px.
- Over 6 strikes in a row, consecutive strikes are T / 2 = 0.775 s apart (within 3%), and the amplitude never gets bigger than the starting amplitude.
- In a 28 s attract loop: strikes is at least 12, lifts is at least 4, strikes equals the number of click sounds triggered, and there are zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
