# PL-113 · Brushwork

**Level:** Hard  
**Tech:** Canvas 2D  
**Kind:** generative  
**On the website:** [https://wikiwayne.com/prompts/brushwork](https://wikiwayne.com/prompts/brushwork) (preview, model runs, playable builds)  

## What it tests

Upload any photo and watch it repainted coarse to fine: layered curved strokes that follow edges, thousands of animated strokes and a measured match score.

## Checks

- Upload works on a phone and the photo is not sideways
- Curved strokes follow the shapes instead of forming a tile mosaic
- The result clearly looks like the photo, with a match of at least 90%
- The photo is never copied onto the canvas

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
