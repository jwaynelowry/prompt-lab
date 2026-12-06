# PL-165 · Rope Snap Lab

**Level:** Hard  
**Tech:** Canvas 2D  
**Kind:** physics  
**On the website:** [https://wikiwayne.com/prompts/rope-snap-lab](https://wikiwayne.com/prompts/rope-snap-lab) (preview, model runs, playable builds)  

## What it tests

A stiff mass-spring rope wrapped around posts: wrap constraints, elastic snap-back recoil and honest cut versus overload counters.

## Checks

- First frame: test deck, winch, bollards and S-wrapped rope fill at least 55% of screen height, 72 rope nodes exist, and zero nodes sit inside any bollard radius.
- Elastic storage & recoil: winding to >= 80% strain then cutting mid-span increments cuts by 1, accelerates the severed ends past 18 m/s (peakWhipMs >= 18), and produces zero NaN coordinates over 3 s.
- Bollard wrap integrity: during high-tension winding and recoil, no intact rope node penetrates deeper than 5% into any bollard cylinder.
- Overload auto-snap: winding past 100% yield without calling cut breaks the highest-strain link automatically, increments autoSnaps by 1, and drops peak tension below 20% of yield within 1.5 s.
- Attract showcase: advancing 30 s hands-free visits all 3 wrap presets, records cuts >= 1 and autoSnaps >= 1, and logs zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
