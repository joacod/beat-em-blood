# Engine Architecture

`beat-em-blood` is an offline, single-player belt-scrolling beat ’em up engine for Apple Silicon Macs written in [Blood](https://blood-lang.org/). **Breakwater** is the included sample game. Keep game-specific data and artwork in [content.blood](../content.blood) and `assets/` so forks can reskin or adapt the game without changing engine rules.

## Toolchain & host baseline

- **Blood toolchain:** `0.0.26`, pinned via [package.blood](../package.blood) and [package.lock](../package.lock). Keep both updated together during intentional upgrades.
- **Target platform:** macOS arm64 (Apple Silicon) with Apple Clang through Blood's official native host (`ui` and `image` packages).
- **Pre-alpha ABI note:** Blood is pre-alpha. Changes to the language or `ui` ABI require retesting against the new toolchain pin before adoption.

## Core invariants

1. **Single-owner deterministic world.** `World` has one owner. Pass read borrows by default, `mut` for exclusive state updates, and `move` for ownership transfers. Avoid per-tick heap collections and shared mutable state.
2. **Bounded contiguous actors.** Keep fighters in a fixed-size array with stable slots per encounter (`CAPACITY = 4` enemies plus the hero). Use value records for input (`Pad`), move definitions (`Move`), and combat state (`Actor`).
3. **Zero-allocation hot paths.** Simulation (`step`, `fight`) and warmed render frame assembly (`Screen.draw`) must pass `@budget(max_heap_allocs: 0, max_buffer_copies: 0)` tests. Measure release builds (`blood bench`) separately from display throughput.
4. **Fixed 60 Hz simulation step.** Advance using an integer nanosecond carry (`Timer.advance`) in sixtieths of a nanosecond. Cap elapsed time per poll at 100 ms (at most 6 catch-up ticks) to prevent spiral-of-death stalls.
5. **Effects at the boundary.** Declare `needs`, `provide`, and `fails` at the platform host boundary ([main.blood](../main.blood) and asset loading in [render.blood](../render.blood)). Core simulation ([world.blood](../world.blood), [combat.blood](../combat.blood), [game.blood](../game.blood)) needs no clock, filesystem, or window.

## Input & presentation

- **Event polling:** Poll the AppKit host in [main.blood](../main.blood). Printable keys arrive via `EV_TEXT`/`EV_COMMIT`, named keys via `EV_KEY`, releases via `EV_KEY_UP`, and focus loss via `EV_BLUR`. Suppress OS auto-repeat (`MOD_REPEAT`) and latch attack/jump edges until consumed by a simulation tick.
- **GPU batching:** Draw using `ui.engine.image_inst` records in a pre-reserved, reusable framebuffer (`win.core.fb.images`). No per-frame CPU framebuffer upload.
- **Texture upload & filtering:** Decode straight-alpha RGBA PNGs once at startup with `image.png_decode`, validate dimensions, and resample 3× nearest-neighbor before uploading to keep pixel edges sharp under Metal's linear sampler. Leave transparent padding around sprite cells and reverse UVs for left-facing sprites.
- **Logical viewport & sorting:** Render a 480 × 270 logical scene with aspect-preserving letterboxing. Anchor sprites at the feet, keep ground shadows at the feet's ground projection during jumps, and depth-sort draw indices by foot `y` without reordering simulation slots.

## Module map

| File | Responsibility |
| --- | --- |
| [world.blood](../world.blood) | Logical dimensions, fixed-timestep `Timer`, `Actor`/`Pad`/`World` types, jump elevation, belt clamping, camera follow. |
| [combat.blood](../combat.blood) | Move startup/active/recovery, combo buffering, air strikes, hit masks, hit stop, stun, knockback, player-first interruption, enemy pursuit. |
| [game.blood](../game.blood) | Top-level `Mode` flow, encounter spawning, pickup rules, wave clear gating, victory/defeat/restart. |
| [render.blood](../render.blood) | Startup PNG validation/upload, frame cell selection, foot-sorted batching, HUD, prompts, optional `menus.png` override. |
| [main.blood](../main.blood) | Host window/effects boundary, event routing, fixed-tick loop, `--snapshot`, `--title`, and `--smoke` CLI flags. |
| [content.blood](../content.blood) | Sample game data: story text, move frame data, fighter stats, encounter spawns, pickups, asset paths. |
| [art.blood](../art.blood) | Offline placeholder PNG generator (`beat.art.main`). Overwrites the four standard sheets under `assets/`. |
| [bench.blood](../bench.blood) | Repeatable fixed-step fight microbenchmark (`blood bench -k fight`). |
| [world_tests.blood](../world_tests.blood) | Timer carry/stall cap, belt & camera bounds, jump elevation & air steering. |
| [combat_tests.blood](../combat_tests.blood) | Frame windows, hit masks, hit stop, combo buffering, dodge, jump clearance, air attacks, KO. |
| [game_tests.blood](../game_tests.blood) | Input routing, repeat suppression, blur pause, pickups, restart, zero-alloc scripted full run. |
| [render_tests.blood](../render_tests.blood) | Letterboxing, frame batch reuse, menu sheet override, animation & jump-row fallback selection. |

## Scope philosophy

Target a 16.67 ms frame budget at 60 Hz with short, predictable loops instead of scene graphs, physics middleware, or a generic ECS. Keep asset specifications and tuning units in [docs/CONTENT.md](CONTENT.md).
