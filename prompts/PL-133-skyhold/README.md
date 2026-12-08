# PL-133 · Skyhold

**Level:** Hard  
**Tech:** Three.js  

## What it tests

Interactive 360° original fantasy voxel diorama; floating sky citadel (70-unit main island with deep inverted-cone underside and cyan gravity crystals), five orbiting islets on chain bridges, edge waterfalls into a cloud sea, docking airships.

## Checks

- Every island has a deep finished underside
- waterfalls fall 30+ units then mist.
- Overloaded islet tilts and sinks
- bridge links snap only past 1.5× rest spacing.
- Airships dock only when tethers visibly connect
- nothing clips rock.
- Recharge and Lift the Citadel restore within 0.01 units with bridges attached.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
