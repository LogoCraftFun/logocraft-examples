# LogoCraft Examples

Example programs for [LogoCraft](https://logocraft.fun) — a Logo-language turtle graphics mod for Minecraft 1.20.1.

To run these, you need the LogoCraft mod installed.

## Installing

Copy this whole folder to `<minecraft>/config/logocraft/examples/`.  (The mod should copy this in place for you, the first time it is run; but you may need to manually copy future updates.)
Then:

1. Place a **Logo Engine** block in your world.
2. Paste an example's `.bnq` text into a Book and Quill (for example `beginner/hello.bnq`), put
   it in the engine, and close the engine. Its `INCLUDE` line loads that example's folder:

   ```logo
   INCLUDE "examples/beginner
   ```

   Each `.logo` file INCLUDEs the libs it calls itself (`INCLUDE "examples/libs/shapes2D`),
   so the book doesn't need to.

3. Run its setup with `/lc main`.

`INCLUDE` names are relative to `config/logocraft/`. You can also type Logo code straight into
a book.

---

## Folder Structure

### By Skill Level

**[beginner/](beginner/)** — Core turtle concepts, immediate visual results

- `hello.logo` / `hello.bnq` — first program, draws a square
- `beginner_shapes.logo` — squares, triangles, circles
- `welcome.logo`, `playground.logo` — free-form practice

**[intermediate/](intermediate/)** — Practical building recipes using procedures and parameters

- Bridges, viaducts, castles, dams, tunnels
- 20–100 lines, introduces `TO`/`END` procedures

**[advanced/](advanced/)** — Complex algorithms and techniques

- `cannon/` — ballistics and projectile physics
- `traps/` — event-driven block interaction
- 100+ lines, advanced math and recursion

### By Purpose

**[demos/](demos/)** — Full interactive demos showcasing LogoCraft capabilities

- `golf/` — starter golf game with simple course features and ball physics
- `angrybirds/` — ballistic trajectory simulation
- `billiards/`, `frisbee/`, `racquetball/` — physics entity demos
- `particles/`, `piano/`, `clipboard/`, `events_blocks/`

**[educational/](educational/)** — Cross-disciplinary examples

- `chemistry/` — element molecules using Logo geometry
- `gauss/` — Galton board (Gaussian distribution) marble demo

**[lab/](lab/)** — Focused single-feature demonstrations and experiments

- `ledDice.logo`
- `physics/` — throwing tests that measure how the physics entities fly (frisbee, simpleball, marble, mobs)
- Well-commented, copy-paste friendly

**[playgrounds/](playgrounds/)** — Exploratory shape programs

- `shapes2D/`, `shapes3D/` — 2D polygons, 3D surfaces, wireframes

### Reusable Libraries

**[libs/](libs/)** — Reusable function libraries; `INCLUDE ` these into your own programs

- `geometry.logo` — angles, distances, coordinate math
- `vectors.logo` — 3D vector operations
- `typeText.logo` — text rendering with DigitBlocks
- `shapes2D.logo` — circles, polygons, stars
- `shapes3D.logo` — spheres, cylinders, pyramids
- `collisions.logo` — entity collision helpers
- `lathe.logo` — rotationally-symmetric 3D shapes
- `slices.logo` — cross-sections to pair with extruding
- `extrude.logo` — simple linear paths to "extrude" a cross-section
- `wedges.logo` — "extrude" paths with earth-works focus
- `debug.logo` — demo wrapper to PRINT with clipboard tags



---

## Quick Start

In a blank book, type a procedure, then place book inside a Logo Engine and close the engine:

```logo
TO square
  TRAILON
  TB "stone
  REPEAT 4 [ FD 10 RT 90 ]
END
```

Then run it from chat with `/lc square`. That draws a 10-block stone square. Code in a book
only runs when called with `/lc`, so it goes inside `TO ... END`. From there, browse
`beginner/` for guided next steps.

To use a library, INCLUDE it at the top of the book:

```logo
INCLUDE "examples/libs/shapes2D
```

Then `/lc polyR 8 24` draws a 24-sided circle of radius 8.

---

## Contributing

Contributions welcome — new examples, improvements to existing ones, or translations into other languages.

1. Fork this repo
2. Add your `.logo` file to the appropriate folder
3. Include the standard header (see any existing file) and at least a one-line description comment
4. Open a pull request

---

## License

CC BY-NC-SA 4.0 — free to use, modify, and share for educational purposes. See [LICENSE.md](LICENSE.md).
