# PL-163 · Precession Lab

**Level:** Hard  
**Tech:** Three.js  
**Kind:** machines  
**On the website:** [https://wikiwayne.com/prompts/precession-lab](https://wikiwayne.com/prompts/precession-lab) (preview, model runs, playable builds)  

## What it tests

A museum gyroscope on a brass gimbal: gravity-torque precession, bearing friction, gimbal constraints and a release with a bump stop.

## Checks

- First frame: gyroscope and stand span at least 50% of the screen height, spinRpm starts above 600, and the three gimbal axes are mutually orthogonal within 1 degree.
- Precession physics: with positive counterweight displacement, precessionDeg accumulates in the correct direction and increases by at least 20 degrees over 5 s; reversing the counterweight reverses precession direction.
- Friction effect: increasing bearing friction measurably reduces spinRpm and precession rate over 3 s without changing rotor orientation constraints.
- Release safety: releasing the outer lock increments releases once, produces visible tilt/wobble and one bumpStops event, and never lets the assembly pass through the plinth.
- Attract demonstration: advancing 30 s visits at least three counterweight positions, records one release and one bump-stop, and resets to a stable centered gyroscope with zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
