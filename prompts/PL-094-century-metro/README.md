# PL-094 · Century Metro

**Level:** Hard  
**Tech:** SVG  
**Kind:** charts  
**On the website:** [https://wikiwayne.com/prompts/century-metro](https://wikiwayne.com/prompts/century-metro) (preview, model runs, playable builds)  

## What it tests

100 years in 100 seconds: a fictional city's subway map draws itself with live trains and a riders counter, until the Ring line closes through 8 interchanges.

## Checks

- Only 0/45/90 deg segments, 12 px rounded corners, 9 distinguishable colours, 90+ stations
- Zero label overlaps and no label on a line (getBBox test)
- Trains follow real paths and stop
- Riders rises only on stops
- flood closes then reopens 4 stations

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
