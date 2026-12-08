# PL-105 · Ravine Run

**Level:** Hard  
**Tech:** Three.js  
**Kind:** machines  
**On the website:** [https://wikiwayne.com/prompts/ravine-run](https://wikiwayne.com/prompts/ravine-run) (preview, model runs, playable builds)  

## What it tests

Realistic first-person front-seat steel roller coaster ride, station → lift → drop → ravine → airtime → tunnel → helix → brakes → same station.

## Checks

- Rails stay constant-gauge and seamless, with lap bar/nose visible.
- Gravity alone carries the train from the crest to the brakes
- no fake speed.
- Camera locked to seat, banks with track, free look recenters.
- HUD speed matches measured arc distance

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
