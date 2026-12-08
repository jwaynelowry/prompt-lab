# PL-199 · Soap Film Spectrum

**Level:** Hard  
**Tech:** Three.js  
**Kind:** fluids  
**On the website:** [https://wikiwayne.com/prompts/soap-film-spectrum](https://wikiwayne.com/prompts/soap-film-spectrum) (preview, model runs, playable builds)  

## What it tests

WebGL2 ping-pong FBO simulation, thin-film interference approximation, measurable deformation and band detection.

## Checks

- first frame film >=55% height, color variance, wire visible
- preset hue shifts + THIN contiguous dark band >=2% area
- drag changes local thickness >15% mean, strokes +1 at end
- blackBands only on real detection
- attract 30 s >=3 presets + >=1 auto poke

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
