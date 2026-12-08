# Prompt Lab

**143 visual coding prompts** by Wayne Lowry ([@wikiwayne](https://x.com/wikiwayne)), from Easy to Very Hard.

Each prompt asks an AI model to build **one runnable HTML file**: games, physics, fluids, worlds, charts, page layouts and more. The same text goes to every model, so you can compare what they build side by side.

Browse them with previews, model results and playable builds at **[wikiwayne.com/prompts](https://wikiwayne.com/prompts)**. This repo is the easy way to get the text.

## How to use

1. Pick a prompt below and open its folder.
2. Paste `prompt.txt` into any model, unchanged. Or upload `any-tool.txt` to an AI tool (it tells the tool to build, not summarize).
3. Open the HTML file it makes in a browser. Add `?test=1` to the URL if the prompt has self-checks.

Get them all: `git clone https://github.com/jwaynelowry/prompt-lab.git`. `catalog.json` lists every prompt with its level, tech, tests and checks.

Check a download: `shasum -a 256 -c SHA256SUMS`. The prompt text is exact: every file matches the locked original.

IDs: `PL-###` prompts come from the main Prompt Lab log. `GB-###` prompts were written by Wayne's Grok Bot, which kept its own count, so its numbers start with GB to avoid clashes.

## Prompts

Easy: 13 · Medium: 34 · Hard: 82 · Very Hard: 14

### Easy

| ID | Prompt | Tech | What it tests |
|---|---|---|---|
| PL-063 | [Glass Weather](prompts/PL-063-glass-weather/) | HTML/CSS, SVG | A frosted-glass weather dashboard: hand-drawn animated SVG icons, exact data, a unit toggle and a responsive layout. |
| PL-064 | [Bouncing Bubbles](prompts/PL-064-bouncing-bubbles/) | Canvas 2D | Bubbles colliding with the edges and each other, tap to add more, and a live counter that matches what is on screen. |
| PL-119 | [Tornado in a Jar](prompts/PL-119-tornado-in-a-jar/) | WebGL | 2D/WebGL glass jar, 3000+ glitter particles swirl into tornado on tap/hold, 4 themes, Web Audio. |
| PL-170 | [Dune Sunset](prompts/PL-170-dune-sunset/) | SVG | Five desert dune layers that slide at exact parallax ratios under a smooth sky blend, drawn only in SVG. |
| PL-171 | [Pocket Orrery](prompts/PL-171-pocket-orrery/) | Canvas 2D | Six planets circling at constant speeds taken from real orbit ratios, with counters tied to line-ups. |
| PL-172 | [Night Windows](prompts/PL-172-night-windows/) | Canvas 2D | City windows that switch off one at a time, with counters that match every visible change. |
| PL-173 | [Rainy Study Nook](prompts/PL-173-rainy-study-nook/) | SVG, HTML/CSS | A cozy mood built from layered SVG, plus a deterministic time loop that matches real time. |
| PL-174 | [Steel Cradle](prompts/PL-174-steel-cradle/) | Canvas 2D | Clean, steady click timing in a five-ball cradle, with the resting balls staying perfectly still. |
| PL-175 | [Gear Train](prompts/PL-175-gear-train/) | SVG | Gear geometry worked out from tooth counts (spacing and mesh phase) and exact speed ratios. |
| PL-176 | [Mole Patch](prompts/PL-176-mole-patch/) | Canvas 2D | Simple game rules done exactly (hit zone, streak multiplier, escapes) and a demo that plays a full round. |
| PL-177 | [Golden Bloom](prompts/PL-177-golden-bloom/) | Canvas 2D | Exact sunflower seed placement at the golden angle, with the spiral families clearly visible. |
| PL-178 | [Bar Race](prompts/PL-178-bar-race/) | SVG | Data-driven bar animation where the counters match each real rank swap. |
| PL-179 | [Sleepy Owl](prompts/PL-179-sleepy-owl/) | SVG | Three small independent motions on one character: the head turns while the body stays still. |

### Medium

| ID | Prompt | Tech | What it tests |
|---|---|---|---|
| PL-007 | [CRT Heptagon Ball Pit](prompts/PL-007-crt-heptagon-ball-pit/) | Canvas 2D | Twenty numbered balls bouncing inside a spinning heptagon with hand-written collisions, spin and friction, under a green-phosphor monitor look. |
| PL-059 | [Neon Beat Grid](prompts/PL-059-neon-beat-grid/) | Canvas 2D | A 16x4 step sequencer: audio-clock timing, playhead in sync with the sound, audio that starts on a phone tap, and fixed neon colors. |
| PL-060 | [Paper Crane](prompts/PL-060-paper-crane/) | SVG | An SVG sheet of paper that folds itself into a crane: six-stage morph timing, two-sided paper, SVG filters and playback controls. |
| PL-061 | [CRT Snake](prompts/PL-061-crt-snake/) | Canvas 2D | A Snake game with queued input, correct collision rules, swipe controls, a saved high score and a retro monitor look. |
| PL-062 | [Ink Flow Field](prompts/PL-062-ink-flow-field/) | p5.js | A generative flow field: 3,000 particles tracing a noise field, seeded output, mouse interaction and PNG export. |
| PL-073 | [Football Field](prompts/PL-073-football-field/) | Three.js | A 3D football field with 22 players built from simple shapes and a looping 8-second play: snap, throw, catch and tackle, with no clicks needed. |
| PL-074 | [Electric Roadster](prompts/PL-074-electric-roadster/) | Three.js | A showroom shot of an original red electric roadster: glossy paint, glass, spoked wheels, lights, floor reflection and an orbiting camera. |
| PL-084 | [Floating Islands Biplane](prompts/PL-084-floating-islands-biplane/) | Three.js | A charming flight over floating islands and waterfalls: path planning with clearance, many small animated parts and camera switching. |
| PL-093 | [Pixel Loom](prompts/PL-093-pixel-loom/) | Three.js | A mystery picture appears one thread at a time from the bottom up; you keep watching to guess it, and the helper robot fixes snapped threads on the way. |
| PL-095 | [Slingshot Salvage](prompts/PL-095-slingshot-salvage/) | Canvas 2D | Playable vector arcade, tether-and-fling rocks (no gun). |
| PL-118 | [Midnight Koi Pond](prompts/PL-118-midnight-koi-pond/) | Three.js | Top-down night koi pond, 12 bendy koi, 5 drifting lanterns, ripples + caustics, lily pads, tap-to-feed, fireflies, Web Audio. |
| PL-120 | [Neon Sign Smash Shop](prompts/PL-120-neon-sign-smash-shop/) | WebGL | Typed word -> neon tube sign on brick wall, flicker power-on, wet ground reflection, brick smash shatters letters, rebuild, Web Audio. |
| PL-134 | [Geode](prompts/PL-134-geode/) | Three.js | Three.js stone cracks and opens, 300+ faceted transmission crystals grow inside, new color each loop. |
| PL-135 | [Rain On The Glass](prompts/PL-135-rain-on-the-glass/) | Three.js | Shader rain window, 150+ refracting drops (flipped view of bokeh city), trails and merges, wipe-able fog, lightning + delayed thunder. |
| PL-136 | [Bonsai Year](prompts/PL-136-bonsai-year/) | Three.js | Three.js procedural bonsai, 1,500+ instanced leaves, blossoms, autumn leaf fall that piles up, 600+ snowflakes that settle, tap to shake. |
| PL-140 | [Brass Orrery](prompts/PL-140-brass-orrery/) | Three.js | Real relative orbits, click-to-focus camera, time-scale control, PBR brass materials. |
| PL-144 | [Paper Chaos](prompts/PL-144-paper-chaos/) | Three.js | Newton's-cradle momentum transfer vs double-pendulum chaos, energy conservation, paper-cutout style. |
| PL-146 | [Event Horizon](prompts/PL-146-event-horizon/) | Three.js | Real-time gravitational lensing shader, accretion disk, starfield, orbit camera. |
| PL-154 | [Gumdrop Gauntlet](prompts/PL-154-gumdrop-gauntlet/) | Canvas 2D | A 30-racer obstacle race: many-body 2D physics, spinning sweepers, a torque seesaw, varied AI racers and honest race counters. |
| PL-180 | [Four-Way Signals](prompts/PL-180-four-way-signals/) | Canvas 2D | Cars that follow the rules (no red runs, no overlaps) and a tap that retimes the light without cutting a running green. |
| PL-181 | [Dollhouse Cutaway](prompts/PL-181-dollhouse-cutaway/) | Three.js | Picking rooms with taps in 3D, independent lamp states and timed day-to-night fades. |
| PL-182 | [Vinyl Deck](prompts/PL-182-vinyl-deck/) | HTML/CSS | Timed interface animation that matches the audio state, in a layout that works on a phone. |
| PL-183 | [Storm Map](prompts/PL-183-storm-map/) | Canvas 2D | Data-driven animation where counters match real threshold crossings and the rain field follows a given formula. |
| PL-184 | [Event Horizon](prompts/PL-184-event-horizon/) | Three.js, WebGL | A real-time gravitational lensing shader with an accretion disk, starfield, orbit camera and slider input. |
| PL-185 | [Midnight Koi Pond](prompts/PL-185-midnight-koi-pond/) | Canvas 2D | Smooth chain-bend fish animation that stays in bounds, water shading and taps tied to real event counters. |
| PL-186 | [Claw Crane Carnival](prompts/PL-186-claw-crane-carnival/) | Canvas 2D | Circle stacking, pendulum motion, honest grip logic and counters tied to real events. |
| PL-195 | [Euler's Disk](prompts/PL-195-eulers-disk/) | Three.js | Nonlinear rotational dynamics rendered readably, event-tied topple/rock counters, energy-dependent airtime. |
| PL-196 | [Lichtenberg Grove](prompts/PL-196-lichtenberg-grove/) | Three.js | Organic branching generation that reads as real Lichtenberg figures, voltage-dependent morphology, persistent fading glow. |
| PL-197 | [Pendulum Wave](prompts/PL-197-pendulum-wave/) | Three.js | Coupled oscillator detuning producing emergent wave/chaos patterns, honest swing counting. |
| PL-198 | [Geyser Cycle](prompts/PL-198-geyser-cycle/) | Three.js | Cyclical natural phenomenon with measurable phase timing, particle ballistic honesty, live countdown/pool counters. |
| PL-201 | [Storm Mill](prompts/PL-201-storm-mill/) | Three.js | Wind->sail->pump causal chain, hysteresis reefing, honest stroke/water coupling. |
| PL-202 | [Comet Watch](prompts/PL-202-comet-watch/) | Three.js | Orbital mechanics readability, vector-correct tail, timed attract orbit phase. |
| PL-203 | [Tide Mill](prompts/PL-203-tide-mill/) | Three.js | Mechanical power transmission readability, flow->speed->throughput chain, honest revolution counting. |
| GB-168 | [Storm In A Teacup](prompts/GB-168-storm-in-a-teacup/) | Three.js | Vortex actually carries the boat; spoon hits flip only on overlap; SUGAR and CAPSIZES match visible events; tea darkens with BREW; playable in about 60 s on iPhone and desktop. Intended for Google Labs Pillowfort plus the usual chat and agent models; same prompt text for every model. |

### Hard

| ID | Prompt | Tech | What it tests |
|---|---|---|---|
| PL-058 | [Snow Globe Village](prompts/PL-058-snow-globe-village/) | Three.js | A snow globe with a village inside: 2,000 snow particles kept inside a sphere, shake physics, an orbit camera and shadows. |
| PL-065 | [Marble Run Machine](prompts/PL-065-marble-run-machine/) | Three.js | A 3D marble run with real physics: 20 to 40 colliding marbles, a looping elevator, shadows, orbit and touch controls, and exact counters. |
| PL-066 | [Matrix Garden](prompts/PL-066-matrix-garden/) | Three.js | A garden made of falling green code: a code shader on every surface, glow versus readability, a scripted camera tour and in-page screen recording. |
| PL-069 | [Synth Cockpit](prompts/PL-069-synth-cockpit/) | Canvas 2D, Three.js | A playable four-track step-sequencer synth: a look-ahead audio scheduler, swing, pitched bass steps and a visual driven by the sound. |
| PL-070 | [Voxel Island Day v2](prompts/PL-070-voxel-island-day-v2/) | Three.js | The voxel island again, with a stricter rule that sand and snow must look clearly different in daylight, plus the draw-call budget and day cycle. |
| PL-071 | [Neon Beat Lab](prompts/PL-071-neon-beat-lab/) | Canvas 2D, Three.js | A drum-and-bass step sequencer: a look-ahead scheduler, swing, pitched bass steps and a visual that reads the app's own sound output. |
| PL-072 | [Hexagon Pinball Storm v2](prompts/PL-072-hexagon-pinball-storm-v2/) | Canvas 2D | The hexagon pinball toy again, with a shorter plan-first prompt and a stated collision method: fifty balls, no tunneling, and zero escapes. |
| PL-075 | [Creepy Juggling Clown](prompts/PL-075-creepy-juggling-clown/) | Three.js | A spooky cartoon circus tent with a clown juggling five balls in a smooth cascade, using spotlight, fog and flickering string lights. |
| PL-078 | [Bioluminescent Jelly](prompts/PL-078-bioluminescent-jelly/) | Three.js | An interactive glowing jellyfish: soft-body vertex springs, translucent shading, many animated tentacles and touch poking. |
| PL-079 | [Brick Island Eruption](prompts/PL-079-brick-island-eruption/) | Three.js | A toy-brick island that erupts: instancing, a scripted multi-phase animation, particle-like physics and lava turning into land. |
| PL-080 | [Skeleton Watch Exploded](prompts/PL-080-skeleton-watch-exploded/) | Three.js | An interactive mechanical skeleton watch: gear meshing math, an exploded-view layout, labels, picking and precise timing. |
| PL-081 | [Barred Spiral Galaxy](prompts/PL-081-barred-spiral-galaxy/) | Three.js | A cinematic spiral galaxy: shader performance with over 100,000 points, spiral math, additive blending and a scripted camera flight. |
| PL-082 | [Pelican Rides a Bicycle](prompts/PL-082-pelican-rides-a-bicycle/) | Three.js | A pelican riding a bicycle: a character built from primitives, leg IK on the pedals, wheel and ground-speed math, and a camera director. |
| PL-085 | [Galloping Horse](prompts/PL-085-galloping-horse/) | Three.js | A galloping low-poly horse: multi-bone animation, gait timing, foot planting and honest counters. |
| PL-086 | [Rainy Night Corner Store](prompts/PL-086-rainy-night-corner-store/) | Three.js | A tilt-shift miniature of a rainy night store: wet-surface lighting, rain particles, many small animated props and sound tied to events. |
| PL-087 | [Tether Swing City](prompts/PL-087-tether-swing-city/) | Three.js | A web-swinging game in a night city: pendulum physics, building collisions, endless streaming, a chase camera and touch controls. |
| PL-090 | [Vault 12](prompts/PL-090-vault-12/) | Three.js | A live 'Wheels aligned N/12' that can go backwards against a real 90 s alarm clock: will it crack in time?. |
| PL-091 | [Ring Count](prompts/PL-091-ring-count/) | Three.js | Watch a tree live through droughts, fires, lightning and a whole village, then a saw slices the trunk and every event you saw is written in the rings. |
| PL-092 | [Icebreaker](prompts/PL-092-icebreaker/) | Three.js | A tiny red ship rams through 1500 cracking ice floes racing a setting sun to rescue 6 stranded crew; the crane shot reveals the whole carved channel. |
| PL-094 | [Century Metro](prompts/PL-094-century-metro/) | Three.js | 100 years in 100 seconds: a fictional city's subway map draws itself with live trains and a riders counter, until the Ring line closes through 8 interchanges. |
| PL-097 | [Pisa 3.97°](prompts/PL-097-pisa-3-97/) | Three.js | Procedural 3D cylindrical Romanesque colonnade arches in pure voxels + subtle banana-curve lean, real-time 180° cutaway slice without fps drop, helical stair pathfinding, Air vs Vacuum drop timing accuracy, Center-of-Mass tipping & 600+ rigid/particle voxel collapse, 360° camera tour + iPhone touch. |
| PL-098 | [Eiffel Tower](prompts/PL-098-eiffel-tower/) | Three.js | An iron-lattice tower diorama made of cubes: open arches, moving lifts, reversible assembly and a wind response that depends on height. |
| PL-099 | [Giza](prompts/PL-099-giza/) | Three.js | A desert plateau diorama made of cubes: a solid pyramid with real inner voids, a sphinx, stone hauling forces and reversible excavation. |
| PL-100 | [Taj Mahal](prompts/PL-100-taj-mahal/) | Three.js | A marble garden diorama made of cubes: symmetry, canal reflections made of cubes, dome courses and geometry that stays consistent. |
| PL-101 | [Great Wall](prompts/PL-101-great-wall/) | Three.js | A mountain wall diorama made of cubes: masonry that follows the terrain, agents walking real stairs, and signals blocked by line of sight. |
| PL-102 | [Machu Picchu](prompts/PL-102-machu-picchu/) | Three.js | A mountain-ridge diorama made of cubes: stepped terraces, visible gravity-fed water routing and reversible overlays. |
| PL-103 | [Colosseum](prompts/PL-103-colosseum/) | Three.js | An oval arena diorama made of cubes: open arcades, timed lift interlocks and a cube-built canopy that deploys over the seats. |
| PL-104 | [Sydney Opera House](prompts/PL-104-sydney-opera-house/) | Three.js | A harbor diorama made of cubes: overlapping hollow sail roofs, reversible rib construction and music triggered by where boats are. |
| PL-105 | [Ravine Run](prompts/PL-105-ravine-run/) | Three.js | Realistic first-person front-seat steel roller coaster ride, station → lift → drop → ravine → airtime → tunnel → helix → brakes → same station. |
| PL-107 | [Folio Harbor Studio](prompts/PL-107-folio-harbor-studio/) | HTML/CSS, SVG | An editorial studio website with a runway calculator: type hierarchy, responsive art direction, an accessible accordion and consistent arithmetic. |
| PL-108 | [Keelwright Actuators](prompts/PL-108-keelwright-actuators/) | SVG | Exploded-view geometry, part callouts, keyboard selection, fixed demo spec table consistency. |
| PL-109 | [Isobath Field Lab](prompts/PL-109-isobath-field-lab/) | SVG | Depth probe UX, temperature formula consistency, zone filters/empty state, chart a11y. |
| PL-110 | [Recast Materials Exchange](prompts/PL-110-recast-materials-exchange/) | SVG | 2–3 material selection cap, live impact arithmetic, filters/empty state, compare table UX. |
| PL-111 | [Phaseglass Instruments](prompts/PL-111-phaseglass-instruments/) | SVG | Sample/channel switching, wavelength intensity vs documented curves, kit price table match. |
| PL-112 | [Ember Isle Rescue](prompts/PL-112-ember-isle-rescue/) | Three.js | A floating-island fire brigade: trucks path-find on roads, fires spread and go out, water arcs, smoke, many lights and an orbit camera. |
| PL-113 | [Brushwork](prompts/PL-113-brushwork/) | Canvas 2D | Upload any photo and watch it repainted coarse to fine: layered curved strokes that follow edges, thousands of animated strokes and a measured match score. |
| PL-117 | [Silly String Madness v2](prompts/PL-117-silly-string-madness-v2/) | Three.js | First-person carnival shooter spraying silly string at friendly clowns and giant original plushies until they pop into confetti. |
| PL-121 | [Clockwork Tower Cutaway](prompts/PL-121-clockwork-tower-cutaway/) | WebGL | Cutaway clock tower, 30+ meshing gears with correct ratios, escapement, hands driven by train, hourly automata strike bell, speed slider, window.__clock + ?test=1. |
| PL-122 | [Supercell](prompts/PL-122-supercell/) | Three.js | Three.js tilt-shift farm town, tornado funnel, debris + staged building destruction, lightning/thunder delay, rain/hail, cinematic camera, EF picker, window.__storm + ?test=1. |
| PL-123 | [Liftoff](prompts/PL-123-liftoff/) | Three.js | Original voxel rocket + tower, golden-hour coast, countdown, smoke column 2,000+ cubes, arc over ocean. |
| PL-125 | [Volcano Night Eruption](prompts/PL-125-volcano-night-eruption/) | Three.js | Voxel island volcano, 600+ lava bombs with gravity, 2,000+ ash cubes, lightning inside cloud, 3 lava rivers burning jungle, steam at sea. |
| PL-126 | [Chopstick Catch](prompts/PL-126-chopstick-catch/) | Three.js | Stainless rocket ship re-entry, belly-flop, flip, landing burn, caught by tower arms; Texas coast sunset. |
| PL-127 | [Golden Gate](prompts/PL-127-golden-gate/) | Three.js | Interactive 360° USA landmark voxel diorama; San Francisco Bay-inspired strait with an international-orange suspension bridge (120-unit main span, 52-unit towers with open portals, sagging main cables, 100+ suspenders per side, open deck truss) and a rolling cube fog bank. |
| PL-128 | [Petra](prompts/PL-128-petra/) | Three.js | Interactive 360° Jordan landmark voxel diorama; rose-red sandstone canyon with a 90-unit winding Siq opening on a Treasury facade carved into the cliff (six-column lower storey, round upper kiosk, inner chamber), wavy four-color strata. |
| PL-129 | [Angkor Wat](prompts/PL-129-angkor-wat/) | Three.js | Interactive 360° Cambodia landmark voxel diorama; moat-ringed temple with western causeway, three concentric stepped galleries and a quincunx of five lotus-bud towers (40 / 28 units), two reflecting pools with cube-instance reflections. |
| PL-130 | [Pharos](prompts/PL-130-pharos/) | Three.js | Interactive 360° ancient Egypt lost-wonder voxel diorama; interpretive 100-unit three-tier Lighthouse of Alexandria (square, octagonal, round tiers, internal ramp cutaway, fire chamber and rotating mirror) on a harbor island with mole, reef and sailing ships. |
| PL-131 | [Stonehenge](prompts/PL-131-stonehenge/) | Three.js | Interactive 360° Neolithic Britain historic voxel diorama; chalk-plain island with 110-unit ditch and bank, 30-upright sarsen circle with continuous lintel ring, five-trilithon horseshoe, bluestones, Heel Stone and northeast Avenue. |
| PL-132 | [Atlantis](prompts/PL-132-atlantis/) | Three.js | Interactive 360° fiction/legend voxel diorama (public-domain Plato); concentric ring city with three water rings and two land rings, straight canal through tunnelled bridge gates, bronze/tin/red-gold walls, central temple-palace, roofed docks and springs. |
| PL-133 | [Skyhold](prompts/PL-133-skyhold/) | Three.js | Interactive 360° original fantasy voxel diorama; floating sky citadel (70-unit main island with deep inverted-cone underside and cyan gravity crystals), five orbiting islets on chain bridges, edge waterfalls into a cloud sea, docking airships. |
| PL-137 | [Kraken Harbor](prompts/PL-137-kraken-harbor/) | Three.js | Golden-hour fishing harbor, 60+ working villagers, original 8-tentacle sea monster attacks, cannons, 300+ pier debris, REBUILD. Hook window.__kraken. |
| PL-138 | [Dragonfall Keep](prompts/PL-138-dragonfall-keep/) | Three.js | Snowy cliff castle at dusk, 80+ guards/archers/villagers, original dragon, 1,500+ fire particles, wood-only fire spread, bucket brigade. Hook window.__keep. |
| PL-139 | [The Deep Forge](prompts/PL-139-the-deep-forge/) | Three.js | Underground goblin mining city, 100+ goblins, real ore flow (chip, cart, forge, bars), stone giant wakes from the wall, ladder queues, REPAIR. Hook window.__forge. |
| PL-141 | [Clay Cube](prompts/PL-141-clay-cube/) | Three.js | Legal animated layer turns, touch dragging, inverse-move auto-solve, color-stable cubies. |
| PL-142 | [Luna Works](prompts/PL-142-luna-works/) | Three.js | Chunked procedural terrain, first-person place/break, day/night lighting, touch look and move. |
| PL-143 | [Canyon Ring Run](prompts/PL-143-canyon-ring-run/) | Three.js | Flight dynamics over procedural canyons, honest ring hit-tests, wall collisions, keyboard and touch. |
| PL-145 | [Glass Tank](prompts/PL-145-glass-tank/) | Three.js | SPH/PBF fluid, tilt with world gravity, sealed tank walls, honest pour and spill counts. |
| PL-151 | [Darkroom](prompts/PL-151-darkroom/) | Three.js | A first-person escape room under red safelight: low-light materials, first-person controls and collision, a staged puzzle, and an image that develops in a tray. |
| PL-152 | [Descent 64K](prompts/PL-152-descent-64k/) | WebGL | A 32-second dive in raw WebGL2 under a 64 KB file budget: shader craft, seawater light physics, a timed camera path and beat-synced visuals. |
| PL-153 | [Pop! 10,000 FPS](prompts/PL-153-pop-10000-fps/) | Three.js | A water balloon popped in slow motion: soft-body tearing, water that holds its shape then splashes, true time scaling and refractive water. |
| PL-155 | [Ferrofluid Symphony](prompts/PL-155-ferrofluid-symphony/) | Three.js | A pool of magnetic liquid that grows spikes: a displaced shiny surface with volume conservation, 3D magnet tracking and ripple collapses. |
| PL-156 | [Glassblower's Kiln](prompts/PL-156-glassblowers-kiln/) | Three.js | Shaping hot glass at a workbench: real-time lathe sculpting with volume conservation, heat stiffening, glow-to-glass shading and a shelf of finished vessels. |
| PL-157 | [Canyon Truss Lab](prompts/PL-157-canyon-truss-lab/) | Canvas 2D | A 2D bridge engineering sandbox: real strain and yield in truss beams, beams that snap, sprung multi-axle trucks and honest crossing counters. |
| PL-158 | [Primordial Matrix](prompts/PL-158-primordial-matrix/) | WebGL | A microscope view of 4,000 particle-life organisms in raw WebGL2: spatial-grid physics, a force matrix, chase versus crystal behavior and zoom. |
| PL-159 | [Coin Dozer Royale](prompts/PL-159-coin-dozer-royale/) | Three.js | A coin-pusher arcade cabinet: a reciprocating shelf with friction, 160 non-overlapping coins, exact coin conservation and prize-triggered jackpots. |
| PL-160 | [Silk Wind](prompts/PL-160-silk-wind/) | Three.js | Three parachute landings in a wind tunnel: cloth pressure, tether constraints, damage response, ground collision and measured landing classes. |
| PL-161 | [Ebru Engine](prompts/PL-161-ebru-engine/) | WebGL | A marbling bath in raw WebGL2: real pigment advection and pressure projection, comb-driven ridges and a faithful print transfer. |
| PL-162 | [Angle of Repose](prompts/PL-162-angle-of-repose/) | Canvas 2D | A sandpile observatory with 3,000 colliding grains: material-specific repose angles, avalanche detection and exact grain conservation. |
| PL-163 | [Precession Lab](prompts/PL-163-precession-lab/) | Three.js | A museum gyroscope on a brass gimbal: gravity-torque precession, bearing friction, gimbal constraints and a release with a bump stop. |
| PL-164 | [Trebuchet Yard](prompts/PL-164-trebuchet-yard/) | Three.js | A miniature trebuchet: linked lever motion, sling release, ballistic range response and fracture of a breakable wall. |
| PL-165 | [Rope Snap Lab](prompts/PL-165-rope-snap-lab/) | Canvas 2D | A stiff mass-spring rope wrapped around posts: wrap constraints, elastic snap-back recoil and honest cut versus overload counters. |
| PL-166 | [Chladni Plate](prompts/PL-166-chladni-plate/) | WebGL | 16,000 sand grains on a vibrating plate in raw WebGL2: real standing-wave patterns, grains settling on still lines and pitch-matched sound. |
| PL-167 | [Turing Reef](prompts/PL-167-turing-reef/) | WebGL | A glass dish of living coral patterns in raw WebGL2: a real GPU reaction-diffusion solver, relief shading, live seeding and regime changes. |
| PL-168 | [Fresnel Beacon](prompts/PL-168-fresnel-beacon/) | Three.js | A stormy lighthouse lantern room: low-light brass and glass, volumetric fog beams, an exact gear ratio and beams that detect passing ships. |
| PL-169 | [Fourier Scribe](prompts/PL-169-fourier-scribe/) | SVG | Spinning circles that draw a curve: an exact Fourier transform, pure SVG and CSS animation, measurable error and freehand sketch decomposition. |
| PL-199 | [Soap Film Spectrum](prompts/PL-199-soap-film-spectrum/) | Three.js | WebGL2 ping-pong FBO simulation, thin-film interference approximation, measurable deformation and band detection. |
| PL-200 | [Penrose Ascent](prompts/PL-200-penrose-ascent/) | Three.js | Perpetual-motion readability without visible loops, per-foot step counters, figure spread dynamics. |
| PL-204 | [Domino Cascade](prompts/PL-204-domino-cascade/) | Three.js | Ordered propagation without physics cost, section topology integrity, full cycle cascade->finale->reset. |
| GB-151 | [Porcelain Mantis](prompts/GB-151-porcelain-mantis/) | Three.js | Real 2-bone leg IK without foot sliding, multi-part hierarchical rigging + reversible radial exploded teardown, proximity-verified strike physics, studio PBR lighting & clearcoat materials, 45+ parts at 60 fps under ~1,500 lines. |
| GB-152 | [Thunder Crush](prompts/GB-152-thunder-crush/) | Three.js | Real ramp-launch projectile physics tied to speed, 4-wheel spring-damper suspension & wheel spin, contact-only multi-car mesh deformation + tumbling debris, stadium floodlight shadows & particle dust/sparks at 60 fps under ~1,500 lines. |
| GB-156 | [Tide Abbey](prompts/GB-156-tide-abbey/) | Three.js | Landmark massing in cubes, cell-by-cell tide flooding, walkers reacting to real water. Hook window.__tideabbey, seed 156. |
| GB-157 | [Monsoon Terraces](prompts/GB-157-monsoon-terraces/) | Three.js | Water cascading terrace by terrace, visible fill levels, weather-driven pickers. Hook window.__terraces, seed 157. |
| GB-158 | [Highline Viaduct](prompts/GB-158-highline-viaduct/) | Three.js | Train cars following a real curve on a 7-arch viaduct, signals driven by real track state, persistent rubble cleared cube by cube. Hook window.__highline, seed 158. |

### Very Hard

| ID | Prompt | Tech | What it tests |
|---|---|---|---|
| PL-076 | [Endless Neighborhood Day](prompts/PL-076-endless-neighborhood-day/) | Three.js | A never-ending park and street screensaver: 30 to 40 agents that each decide for themselves, with no timeline and no looping. |
| PL-083 | [Wizard's Chess](prompts/PL-083-wizards-chess/) | Three.js | A playable gothic chess game: correct rules, move generation, a simple computer opponent and a shattering effect on captures. |
| PL-088 | [Grand Opening Night](prompts/PL-088-grand-opening-night/) | Three.js | A 100-second stadium show: thousands of instanced objects, timed multi-scene choreography, live canvas painting, code-made audio and an automatic camera. |
| PL-114 | [Endless Nightmares](prompts/PL-114-endless-nightmares/) | Three.js | An endless forest-town screensaver: a day and night cycle, named residents with backstories, event-tied counters and a self-balancing population. |
| PL-115 | [Wrecking Yard](prompts/PL-115-wrecking-yard/) | Three.js | A demolition sandbox on a hand-built physics engine: 1,500 bodies at 60 fps, live fracture, a deterministic replay and headless physics tests. |
| PL-116 | [Smash Shack](prompts/PL-116-smash-shack/) | Three.js | Melee hit detection on real contact, per-material fracture with volume check, metal denting, flail physics, hit-stop/shake/Web Audio game feel, 400 debris at 60fps, iPhone landscape controls, automated ?test=1 player. |
| PL-187 | [Eroded Worlds](prompts/PL-187-eroded-worlds/) | Three.js | A typed-array erosion simulation with mass conservation, live geometry and color updates, input handling and a scripted camera. |
| PL-188 | [Orbit Dock](prompts/PL-188-orbit-dock/) | Canvas 2D | Two-body orbit integration, rotating-frame drift, docking logic and counters tied to real events. |
| PL-189 | [Tabletop Railway](prompts/PL-189-tabletop-railway/) | Three.js | Graph-based train control with safe block reservation, cars that follow a path and rules that cannot break safety. |
| PL-190 | [Parcel Works](prompts/PL-190-parcel-works/) | Canvas 2D | Inverse kinematics, timed pick-and-place on a moving belt, parcel conservation and counters tied to real events. |
| PL-191 | [Attractor Observatory](prompts/PL-191-attractor-observatory/) | WebGL | GPU point rendering at scale, fixed-count shader iteration, an exact seeded generator, live uniforms and real pixel readback. |
| PL-192 | [Pocket Sheet](prompts/PL-192-pocket-sheet/) | HTML/CSS | A tokenizer, parser and evaluator with dependency and cycle handling, capped undo history and exact counters. |
| PL-193 | [Sky Lanes](prompts/PL-193-sky-lanes/) | Three.js | Great-circle routes and bearings, camera projection, midnight schedule wrap, filters and scrub rules. |
| PL-194 | [Ant Empire](prompts/PL-194-ant-empire/) | Canvas 2D | Agent simulation at scale without pairwise checks, grid diffusion and evaporation, conserved counters and emergent trails. |

## License

The prompts are licensed under [CC BY 4.0](LICENSE): use, share and change them freely, as long as you credit Wayne Lowry (@wikiwayne) and link back here.
