# Hordebreak

A one-screen lane shooter for phones and desktop. Steer a squad down a road,
pick gates to grow it, shoot through hordes, step off marked ground, call in
airstrikes and bring down a boss every fifth level. The opening fork previews the squad size in your chosen lane.
At level 10, Gatebreaker marks one lane at a time before charging. Coins buy weapons, tougher
infantry and upgrades between battles.

**Play it: https://rodkend78.github.io/hordebreak/**

The campaign is endless and runs through five zones of ten levels each
(Breakwater, Ashfall, Nightline, Blight, Emberfront), then round again. New
enemies, weapons and troop ranks keep unlocking up to level 37, and from
level 21 stretches of road come under shellfire.

The whole game is a single file, `index.html`: plain WebGL2 and WebAudio, no
libraries, no image or sound files. Open it in a browser to play.

## Controls

| Action | Touch | Mouse and keyboard |
| --- | --- | --- |
| Steer | Drag left and right | Move the mouse, or arrow keys / A and D |
| Airstrike (level 3+, once charged) | Tap **Strike** | Click the road, press Space, or click **Strike** |
| Pause | Tap **II** | Esc or P |
| Fullscreen | | F, or the button on the home screen |

On a phone the game plays in a tall view from above. In a wide window
(at least 820 by 560, wider than tall) it fills the window with a lower camera
that looks further up the road, the menus stand in a column on the left, and
the armory shows its three shelves side by side.

## Build

```bash
python3 build.py
```

This joins `head.html`, every module listed in `order.txt`, and `tail.html`
into `index.html`. There is no bundler and nothing to install.

## Publishing

The site is served by GitHub Pages from the `gh-pages` branch. Every push to
`main` runs `.github/workflows/publish.yml`, which checks that `index.html`
is up to date with the sources and then moves `gh-pages` to the new commit.
The live page follows a minute or two later.

## Layout

| Path | What it holds |
| --- | --- |
| `src/data.js` | Weapons, infantry, enemies, upgrades, economy |
| `src/sim.js` | The rules: deterministic, fixed-step, no drawing |
| `src/levelgen.js` | Builds a level from its number and seed |
| `src/bot.js` | Automatic player that proves each level is winnable before it is shown |
| `src/render.js` | WebGL2 renderer (instanced meshes and sprites) |
| `src/fx.js`, `src/audio.js` | Effects and synthesised sound |
| `src/ui.js`, `src/main.js` | Menus, HUD, game loop, controls, saving |
| `src/meshes.js` | Unpacks the models for the renderer |
| `src/models.js`, `src/thumbs.js` | **Generated** from Blender: packed models and armory portraits |
| `art/` | Blender scripts that author every model |
| `tools/` | Balance run and screenshot driver |

## Models

Characters, weapons and props are authored in Blender from Python
(`art/models.py`, using the small toolkit in `art/kit.py`). The horde follows
one style: chunky faceted bodies in the unit's colour, steel armour plates,
bone spikes, and glowing hexagon and triangle insets.
Troopers wear a navy undersuit under steel plates, with a crested helmet in
their rank's colour and lit accents in a pale shade of it; each rank adds
armour, up to a caped commander.

The bake paints ambient occlusion and lighter chamfered edges into vertex
colours, and each mesh is packed into the 15-byte vertex format the game's
shader reads (position, normal, colour, tint, glow, bone).

## Animation

Every figure has a skeleton (`Rig` in `art/kit.py`): hips, chest, head, upper
and lower arms and legs, plus extras such as the hound's jaw and tail. Each
part of a model is carried rigidly by one bone, like a jointed toy.

Clips are written in `art/anim.py` as functions from a phase to a pose: walk
cycles with knees that fold through the stride, and an attack per enemy (the
grunt's two-handed claw, the hound's pounce, the shieldbearer's spear thrust,
the golem's overhead smash, the spitter rearing back to spit). Troopers also
have recoil versions of their march and stance, which the renderer steps them
through after each volley. The build bakes
them to 16 or so frames each and packs them as a quaternion and a shift per
bone, about 29 KB in all.

In the game the frames become a float texture, one row per frame. Each
instance carries the two frames it is between, and the vertex shader moves
every vertex with its bone, so hundreds of figures animate in one draw call.
The renderer picks the clip: enemies walk until they are about to reach the
squad, then play their attack timed so the blow lands on arrival; the boss
winds up while its marked ground counts down; troopers march or stand ready.

`python art/build_art.py anim` renders filmstrips of every clip into `out/`.

To change a model and rebuild:

```bash
pip install bpy            # Blender as a Python module (about 400 MB)
python art/build_art.py export   # writes out/models.bin and out/models.json
python art/build_art.py thumbs   # renders armory portraits to out/thumbs/
python3 gen_models.py            # regenerates src/models.js and src/thumbs.js
python3 build.py
```

`python art/build_art.py horde` (or `squad`, `boss`, `props`, `late`) renders preview
sheets into `out/`.

## Checks

```bash
node tools/balance.mjs 40
```

Plays levels 1 to 40 headlessly as a player who wins and spends sensibly, with
both a careful and a deliberately sloppy bot, and prints how much each level
had to be eased.

```bash
node tools/shot.cjs '{"level":10}' out/shot "2,6"
```

Drives the built page in headless Chromium through Playwright and saves
screenshots. Further arguments pick a mode (`play`, `strike`, `home`,
`armory`) and a moment to fast-forward to; see the top of the script.

## Saving

Progress is kept in the browser's `localStorage` under `hordebreak-save-v1`.
