# SMASH TABLE

A cartoon 2D destruction physics sandbox in a single file. Fire things at towers, watch them break, rewind the collapse, then build something sillier.

- One file: `index.html`
- Vanilla JavaScript, Canvas 2D, Web Audio
- No libraries, no images, no fonts, no audio files. Everything is drawn and synthesized in code.
- Works offline and straight from disk (`file://`). Makes zero network requests.

## How to run

Double-click `index.html`. That's it.

The Classic Tower is loaded and ready. Drag the ball in the slingshot backwards and let go.

Tested in Google Chrome. Other browsers should work but have not been tested.

## Controls

| Input | What it does |
|---|---|
| Drag the pouch | Aim and fire (the dotted arc shows the path) |
| `Q` / `E` or `1`-`8` | Change projectile |
| `Space` | Pause / resume. In Build mode: drop the structure |
| Hold `Shift` | Slow motion |
| `V` | Rewind (press again to pause) |
| `R` | Play: reset the structure. Build: rotate selection (`Shift+R` reverses) |
| `B` | Toggle Build mode |
| `Z` / `Y` | Undo / redo (Build mode) |
| `Delete` | Delete selection |
| `Ctrl+D` | Duplicate selection |
| `G` | Toggle grid snap |
| Hold `Alt` | Allow overlapping placement |
| Arrow keys | Nudge selection one grid step |
| `Enter` | Finish a polygon |
| `Esc` | Cancel the current action |
| Mouse wheel | Zoom |
| Right/middle drag, or drag empty sky | Pan |
| `C` | Recenter camera |
| `M` | Mute |
| `P` | Show / hide side panel |
| `H` | Help |

## What's in it

### Quick Smash (play mode)
- Slingshot with a pull-strength meter and a trajectory preview. The preview uses the exact same integration as the real projectile, so it matches until the projectile hits something. It ignores collisions on purpose.
- 8 projectiles, each with different physics:
  - **Stone** - all-rounder
  - **Steel** - small, very heavy
  - **Rubber** - very bouncy
  - **Paper** - featherweight, air drag kills its range
  - **Foam** - soft, pushes without breaking
  - **Fireball** - sets wood, cardboard and TNT on fire
  - **TNT crate** - goes boom shortly after landing
  - **Splitter** - click mid-flight to split into three
- Speed: 1/4x, 1/2x, 1x, 2x, pause.
- Camera follows the shot, zooms out a little during big collapses, then returns to the overview.

### Materials
Wood, stone, glass, steel, concrete, styrofoam, cardboard, rubber, ice, sandbag and cartoon TNT. Each one has its own density, friction, bounciness, strength, sound and way of breaking:
- Wood splinters along the grain
- Stone breaks into chunks
- Glass shatters into shards from the impact point
- Steel snaps (rarely)

### Rewind
The last 3 seconds are recorded as complete snapshots (one per physics step). You can play backward, scrub, play forward, inspect any object (hover while paused), and return to the present. Restoring a snapshot brings back the exact state, including fragments and broken joints.

There is no branching: you watch history, you don't change it. To try again, use Restart.

### Build mode
Press **Build**. Same screen, physics paused.
- Tools: rectangle, plank, triangle, circle, convex polygon
- Select, multi-select (Shift-click or drag a box), move, rotate, resize, duplicate, delete
- Joints: weld (rigid), distance (rope), revolute (hinge). Click object A, then object B. Click empty space to pin it to the world.
- Inspector: size, angle, pinned, HP, friction, bounciness, density, joint break strength
- Grid snap and angle snap with adjustable steps
- Floating objects get an orange dashed outline
- 60 steps of undo/redo

Press **Drop!** to simulate. Pressing **Build** again brings back your original construction, not the wreck. To keep the wreck, use **Keep current arrangement** in the side panel.

### Presets
1. **Classic Tower** - stone base, wooden frame, glass crown
2. **Glass Palace** - welded glass floors and a hanging chandelier
3. **Stone Bunker** - heavy walls on wooden supports, boulder on the roof
4. **Domino Bridge** - hinged bridge lined with dominoes
5. **TNT Warehouse** - TNT crates on shelves and a welded steel cage

### Saving
- **Save** stores builds in the browser (localStorage). Build mode work is also autosaved.
- Some browsers block storage for files opened from disk. The game notices and keeps working; use **Export build** / **Import build** (JSON files) instead.
- **Export screenshot** is in Settings.

## Settings
Master volume, effects volume, screen shake, particle amount, TNT power, trajectory preview, auto camera, joint markers, performance stats, and **Run self-tests**.

## Self-tests
Settings -> **Run self-tests** runs 21 engine tests inside the page: stacking stability, no HP loss at rest, preview accuracy, no tunnelling, material differences, joint breaking, sleeping and waking, fracture, body limit, and exact rewind. They take a few seconds.

## Code layout

Everything is in the `<script>` of `index.html`, in labelled sections:

1. Constants
2. Material data (plus the material-pair override table)
3. Seeded RNG
4. Vector maths
5. Shape and geometry utilities
6. Rigid bodies
7. Broad phase (uniform grid)
8. Narrow phase (SAT + contact clipping)
9. Contact manifolds
10. Collision solver (sequential impulses)
11. Joint solver
12. Physics world
13. Projectile substepping
14. Damage system
15. Fracture system
16. Launcher
17. Camera
18. Building tools
19. Preset structures
20. Snapshot and rewind
21. Particles
22. Audio engine
23. Renderer
24. UI
25. Input
26. Persistence
27. Testing utilities
28. Initialization
29. Main loop

To tune the game, the main knobs are `PHYS` (section 1), `MATERIALS` and `PAIR_OVERRIDES` (section 2), `PROJECTILES` (section 2) and `PRESETS` (section 19).

The comment at the top of `index.html` lists the development status of every stage, known approximations and every test that was run.

## Known limitations

- Arcade physics, not engineering accuracy. Damage, HP and TNT numbers are tuned for fun.
- Only projectiles are substepped against tunnelling. Small fast fragments can very rarely slip through very thin objects.
- Touch works with one finger only (no pinch zoom).
- Only tested in Chrome. Sound was checked by measuring it, not by ear.
- Not in this version (planned for v2): Contraption Lab, Challenge Cards, Material Testing Lab, environmental modifiers, random structure generator.
