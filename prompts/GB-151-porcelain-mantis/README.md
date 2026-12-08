# GB-151 · Porcelain Mantis

**Level:** Hard  
**Tech:** Three.js  
**Kind:** creatures  
**On the website:** [https://wikiwayne.com/prompts/porcelain-mantis](https://wikiwayne.com/prompts/porcelain-mantis) (preview, model runs, playable builds)  

## What it tests

Real 2-bone leg IK without foot sliding, multi-part hierarchical rigging + reversible radial exploded teardown, proximity-verified strike physics, studio PBR lighting & clearcoat materials, 45+ parts at 60 fps under ~1,500 lines.

## Checks

- hero first frame >=50% height, >=45 parts, 0 errors
- all 4 IK feet planted on y=0 with zero sliding
- strike snaps forelegs & catches count only on real contact
- wings unfold cleanly & explode 100% reveals spinning gears then reassembles cleanly at 0%
- 50+ fps, OrbitControls + touch, 30 s attract with seed 360

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
