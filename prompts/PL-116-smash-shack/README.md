# PL-116 · Smash Shack

**Level:** Very Hard  
**Tech:** Three.js  
**Kind:** games  
**On the website:** [https://wikiwayne.com/prompts/smash-shack](https://wikiwayne.com/prompts/smash-shack) (preview, model runs, playable builds)  

## What it tests

Melee hit detection on real contact, per-material fracture with volume check, metal denting, flail physics, hit-stop/shake/Web Audio game feel, 400 debris at 60fps, iPhone landscape controls, automated ?test=1 player.

## Checks

- Each weapon feels different (pillow flops, hammer bounces)
- Hits break things only on real contact
- Each material breaks its own way (metal dents)
- No debris through the floor
- 60fps with a wrecked room, playable on iPhone

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
