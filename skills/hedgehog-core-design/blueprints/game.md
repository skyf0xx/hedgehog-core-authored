# Game blueprint

A starting layer sequence for `hedgehog-core-design` Step 3 on the game
system shape. Adapt it for the project at hand — the adaptation points
below are expected, not exceptions — and record what changed in
`core-design.md`'s rationale.

```
pattern: hexagonal   # state is deterministic and tickable through scripted intents with no window open — see "Boundary that must hold"
state   — the world model and the rules that mutate it: pure, deterministic, no rendering or input
systems — the per-tick logic (movement, collision, ai, scoring) operating on state
input   — device events to intents, so state never reads a keyboard or gamepad directly
render  — drawing current state to the canvas/scene graph, reading state and never writing it
loop    — the tick/frame driver wiring input, systems, and render together
```

## Adaptation points

- Merge `systems` into `state` for a game whose rules are small enough to
  live with the model (a puzzle game, a turn-based prototype).
- Add an `assets` layer before `render`, depending on nothing, when the
  game has a real content pipeline (sprite atlases, audio banks, level
  data) rather than a handful of inline files.
- On an engine that owns the frame loop, `loop` disappears into the
  engine — keep the other four, mapped onto the engine's own lifecycle
  hooks, and scope them to the engine's text sources (scripts), since
  scenes and prefabs are binary and can't be gated.

## Boundary that must hold

`render` reads `state` and never writes it, and `state` never reads input
devices or draws. A deterministic state layer is what makes a game
testable at all — you can tick it through a scripted sequence of intents
and assert the outcome with no window open. It's also what makes replays,
save files, and any future networking possible; a game whose rules mutate
during rendering can never get those without a rewrite.

## Libraries to start from

Read this section in Step 2 too: the engine row settles the stack. The
rest is a shortlist, one default per need, so no layer hand-writes
physics, pathfinding, noise, or post-processing. Take only the rows the
brief calls for, and depart from a default for a named constraint.
Package names are npm names unless marked.

### Engine

| The game is | Use |
|---|---|
| 2D, default | `pixi.js` (renderer only; the layers above own everything else) |
| 2D built on scenes, tilemaps, and cameras (platformer, top-down RPG) | `phaser` |
| 2D, tiny arcade or jam-sized | `littlejsengine` |
| 3D, default | `three` |
| 3D inside a React app | `@react-three/fiber` + `@react-three/drei` |
| 3D needing an engine's built-in GUI, inspector, and asset system | `@babylonjs/core`, or `playcanvas` |

### Rules and simulation (`state`, `systems`)

These run in Node, so the layer's tests need no browser.

| Need | Default | Instead, when |
|---|---|---|
| Physics | `@dimforge/rapier2d-deterministic-compat`, `@dimforge/rapier3d-deterministic-compat` | plain overlap checks are enough → write them, no engine |
| Seeded randomness | `pure-rand` (import from its subpaths; it has no root export) | |
| Many entities with mixed behavior | `koota` | a few entity types → plain typed objects |
| Grid pathfinding, field of view, dungeon maps | `rot-js` | movement over a graph of waypoints → `ngraph.path` |
| 3D navigation mesh | `navcat` | |
| Terrain and noise | `simplex-noise`, given a seeded random function | |
| Tile-pattern map generation | `wavefunctioncollapse`, given a seeded random function (it defaults to `Math.random`) | |

### Look (`render`)

| Need | Default | Instead, when |
|---|---|---|
| Bloom, depth of field, color grading (3D) | `postprocessing` | 2D → `pixi-filters` |
| Ambient occlusion (3D) | `n8ao` | |
| Particles and effects (3D) | `three.quarks` | a ready-made spell or explosion → copy the one effect from GitHub `00vchannel/00GameDevs-VFX-Library` (MIT) |
| Camera | `camera-controls` | |
| Raycasts against heavy meshes | `three-mesh-bvh` | |
| Trees | `@dgreenheck/ez-tree` | |
| Gaussian-splat scenes | `@sparkjsdev/spark` | |
| Large tilemaps (PixiJS) | `@pixi/tilemap` | |
| Menus, health bars, UI motion | `animejs` | |

Post-processing, lighting, and hit feedback (shake, flash, particles,
sound) do most of the work of making a game look finished. Plan them as
intents; a game that only draws correct state looks like a prototype.

### Input, sound, multiplayer, shipping

| Need | Default | Instead, when |
|---|---|---|
| Touch joystick | `nipplejs` | |
| Synthesized sound effects, no audio files | `zzfx` | |
| Music and recorded sound | `howler` | PixiJS → `@pixi/sound`; Phaser has its own |
| Multiplayer with an authoritative server | `colyseus` + `@colyseus/sdk` | casual play between trusted peers, no game server → `trystero`; turn-based → `boardgame.io` |
| Level editor | Tiled or LDtk (desktop apps), exporting JSON the `assets` layer validates | |
| 3D model optimization | `@gltf-transform/cli` | |
| Live tuning panel, development only | `tweakpane` | |
| One self-contained HTML file | `vite-plugin-singlefile` | |
| App stores | `@capacitor/core` | |

### Using the list

- **Record each pick** in `core-design.md`, with the layer that owns it.
  `layer-eng` reads it there before writing code.
- **Install the picks together at bootstrap.** Three.js add-ons pin a
  range of `three`, and some lag its latest release. On a peer conflict,
  move `three` to a version every pick accepts or drop the add-on; never
  force the install.
- **Check the license** before adding anything off this list. LYGIA, a
  popular shader library, is free for noncommercial use only.
- **Keep browser-only packages out of `state` and `systems`.** `phaser`,
  `zzfx`, `nipplejs`, `@pixi/sound`, and `@dgreenheck/ez-tree` throw when
  imported without a window or audio device, which breaks headless tests.
- **Step physics at a fixed timestep and pass the seed in.** `Math.random`
  or a frame-time delta inside `state` or `systems` ends determinism.
- **On Phaser, Babylon.js, or PlayCanvas, choose who owns physics.**
  Built-in physics runs inside the engine; keep the rules in `state`
  testable without it, or use Rapier in `systems`.
- **Treat network messages as intents**, entering where `input` does, so
  `state` never knows whether a move was local or remote.

Two projects are worth reading, not installing: `phoboslab/q1k3` (a
minimal first-person shooter) and `PavelDoGreat/WebGL-Fluid-Simulation`.
