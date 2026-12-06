# PL-169 · Fourier Scribe

**Level:** Hard  
**Tech:** SVG  
**Kind:** charts  
**On the website:** [https://wikiwayne.com/prompts/fourier-scribe](https://wikiwayne.com/prompts/fourier-scribe) (preview, model runs, playable builds)  

## What it tests

Spinning circles that draw a curve: an exact Fourier transform, pure SVG and CSS animation, measurable error and freehand sketch decomposition.

## Checks

- Pure SVG & framing: the scene uses `<svg>` with zero `<canvas>` elements and zero external network requests (`performance.getEntriesByType("resource").length === 0`), and the drawing + epicycles span at least 65% of screen height.
- Exact DFT convergence: on the Compass Rose, raising `harmonics` from `4` to `40` strictly reduces measured `rmsErrorPx` by at least 75% (ending under 4.0 px).
- Tip continuity & closure: stepping one full cycle (`t: 0 -> 2*pi`) keeps the SVG pen nib within 0.5 px of the analytic Fourier sum at every sampled frame and increments `loopsCompleted` by exactly 1.
- Custom sketch DFT: submitting a synthetic square/star stroke computes new Fourier coefficients, increments `customSketches` by 1, and reconstructs the submitted vertices within 6 px RMS at 36 harmonics.
- Attract showcase: advancing 28 s hands-free visits >= 3 distinct shapes, completes >= 2 full loops, and logs zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
