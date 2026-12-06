# PL-188 · Orbit Dock

**Level:** Very Hard  
**Tech:** Canvas 2D  
**Kind:** space  
**On the website:** [https://wikiwayne.com/prompts/orbit-dock](https://wikiwayne.com/prompts/orbit-dock) (preview, model runs, playable builds)  

## What it tests

Two-body orbit integration, rotating-frame drift, docking logic and counters tied to real events.

## Checks

- After attract(false) at t = 0: stats() is {dockings 0, crashes 0, rcsOn 0, fuelUsed 0, simTime 0}; fuel() is 20.0 and frameAngle() is 0; orbit() has mu 3.986e14, radius 6,771,000 (within 1), n 0.0011331553 (within 1e-8) and period 5544.86 (within 0.05); rel() is x 10, y -30, vx 0, vy 0 (each within 0.001); docked() is false; at 1280x720 layout().station.h is at least 374 (expected 396), at 390x844 it is between 0.14 and 0.17 of 844; layout().chaser lies fully inside the window at both sizes; layout().station, layout().chaser and layout().hud do not overlap each other; every pad button in layout() is at least 56 x 56.
- After attract(false), advance(924.2) (55,452 ticks, simTime 5545.2 s, no thrust): orbit().energy and orbit().h each differ from their t = 0 values by at most 1e-8 relative; orbit().radius is within 1.0 of 6,771,000; with t = simTime() and n = orbit().n, rel().x is within 0.5 of 10 (4 - 3 cos(n t)) and rel().y is within 2.0 of -30 + 60 (sin(n t) - n t) (about 10.0 and -407.0); frameAngle() is within 0.01 of n t 180 / pi (about 360.022); fuelUsed and crashes are 0.
- (a) After attract(false), reset(), setChaser(0, -300, 0, 0), burn(0, 0.5) and advance(462.07) (27,724 ticks, simTime 2772.4 s): with t = simTime(), rel().x is within 15 of (2 x 0.5 / n)(1 - cos(n t)) (about 1,765) and rel().y is within 45 of -300 + (4 x 0.5 / n) sin(n t) - 3 x 0.5 t (about -4,458.5); fuelUsed is 0.5 (within 1e-6). (b) Then reset() and setChaser(10, -30, 0, 0), a real keydown of ArrowRight on window, advance(2.0), a real keyup: rel().vy is 1.2 (within 0.02), fuelUsed is 1.2 (within 0.01) and rcsOn is 1; after advance(1.0) more, rel().vy is within 0.01 of its value at the keyup and fuelUsed is unchanged.
- After attract(false): (a) reset(), setChaser(0, -9.5, 0, 0.1), advance(3.0): dockings 1, crashes 0, docked() true, rel() within 0.001 of (0, -8, 0, 0), and on the frame dockings became 1 simTime() was between 9.5 and 10.5. (b) reset(), setChaser(0, -9.5, 0, 0.8), step frame by frame (at most 5 s) until crashes is 1: on that frame simTime() is between 1.8 and 2.0, rel().y is within 0.001 of -8.0 and rel().vy is within 0.02 of -0.24; after advance(5.0) more crashes is still 1, dockings 0 and rel().y is below -12. (c) reset(), setChaser(3, -9.5, 0, 0.2), advance(2.0): crashes 1 and dockings 0.
- On a fresh load with the demo running: at t = 1.4 dockings, crashes and rcsOn are 0 and rel() is within 0.05 of (10, -30); at t = 3.0 rcsOn is at least 1 and fuelUsed is above 0; at t = 10.0 the distance from rel() to (0, -8) is between 9 and 16 and the relative speed is between 0.15 and 0.35; at t = 12.0 dockings is 0; at t = 26.5 dockings is 1, crashes 0, docked() true, rel() within 0.01 of (0, -8, 0, 0) and fuelUsed between 0.3 and 1.2; at t = 28.3 dockings is still 1, docked() is false, rel() is within 0.05 of (10, -30) and simTime() is between 1.5 and 2.1; and the run has zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
