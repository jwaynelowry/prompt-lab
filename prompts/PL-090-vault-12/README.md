# PL-090 · Vault 12

**Level:** Hard  
**Tech:** Three.js  

## What it tests

A live 'Wheels aligned N/12' that can go backwards against a real 90 s alarm clock: will it crack in time?.

## Checks

- All 12 wheels + fence readable in one cutaway frame
- wheels pick up in real lock order
- Counter rises only on measured alignment (<1 deg) and drops on at least 2 setbacks (seed 90)
- Countdown is real time (10 s = 10 s +/- 0.2)
- Seed 90 cracks (fence drop, 8 bolts one by one, door swing, gold room)
- seed 91 ends in alarm with the real count
- 60 fps desktop, 0 console errors, ?test=1 PASS

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
