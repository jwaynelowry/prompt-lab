# GB-152 · Thunder Crush

**Level:** Hard  
**Tech:** Three.js  
**Kind:** physics  
**On the website:** [https://wikiwayne.com/prompts/thunder-crush](https://wikiwayne.com/prompts/thunder-crush) (preview, model runs, playable builds)  

## What it tests

Real ramp-launch projectile physics tied to speed, 4-wheel spring-damper suspension & wheel spin, contact-only multi-car mesh deformation + tumbling debris, stadium floodlight shadows & particle dust/sparks at 60 fps under ~1,500 lines.

## Checks

- hero first frame (truck + ramp + 8 intact cars, >=50% height, 0 errors)
- speed changes landing (25 mph cars 1–2, 55 mph cars 4–5, 85 mph car 7–8/overshoot)
- only struck cars crush & eject debris, carsCrushed matches visual
- 4 tires spin, stay flush on ramp/dirt, suspension compresses on landing
- 50+ fps, manual drive/presets/cam/touch, 30 s attract with seed 360

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
