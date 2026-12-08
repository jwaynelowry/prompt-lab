# PL-202 · Comet Watch

**Level:** Medium  
**Tech:** Three.js  
**Kind:** space  
**On the website:** [https://wikiwayne.com/prompts/comet-watch](https://wikiwayne.com/prompts/comet-watch) (preview, model runs, playable builds)  

## What it tests

Orbital mechanics readability, vector-correct tail, timed attract orbit phase.

## Checks

- first frame dome+comet+tail readable, brightness >=10%
- perihelion angular speed >=3x aphelion, perihelionPasses once/orbit
- tail within 15 deg anti-sunward, length >=1.5x aphelion
- Space burst >=8 meteors in 3 s
- attract 30 s perihelion>=1 meteors>=3 trackedPct>=70

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
