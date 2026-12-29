# Engine Architecture

`beat-em-blood` is an offline, single-player belt-scrolling beat ’em up engine for Apple Silicon Macs written in [Blood](https://blood-lang.org/). **Breakwater** is the included two-stage sample game. Keep game-specific data and artwork in [content.blood](../content.blood) and `assets/` so forks can reskin or adapt the game without changing engine rules.

## Toolchain & host baseline

- **Blood toolchain:** `0.0.26`, pinned via [package.blood](../package.blood) and [package.lock](../package.lock). Keep both updated together during intentional upgrades.
- **Target platform:** macOS arm64 (Apple Silicon) with Apple Clang through Blood's official native host (`ui` and `image` packages).
- **Pre-alpha ABI note:** Blood is pre-alpha. Changes to the language or `ui` ABI require retesting against the new toolchain pin before adoption.

## Core invariants

1. **Single-owner deterministic world.** `World` has one owner. Pass read borrows by default, `mut` for exclusive state updates, and `move` for ownership transfers. Avoid per-tick heap collections and shared mutable state.
2. **Bounded contiguous actors.** Keep fighters in a fixed-size array with stable slots per encounter (`CAPACITY = 4` enemies plus the hero) and stage textures in fixed `[Texture; MAX_STAGES]` arrays (`MAX_STAGES = 8`). Use value records for input (`Pad`), move definitions (`Move`), and combat state (`Actor`).
3. **Zero-allocation hot paths.** Simulation (`step`, `fight`) and warmed render frame assembly (`Screen.draw`) must pass `@budget(max_heap_allocs: 0, max_buffer_copies: 0)` tests. Measure release builds (`blood bench`) separately from display throughput.
4. **Fixed 60 Hz simulation step.** Advance using an integer nanosecond carry (`Timer.advance`) in sixtieths of a nanosecond. Cap elapsed time per poll at 100 ms (at most 6 catch-up ticks) to prevent spiral-of-death stalls.
5. **Effects at the boundary.** Declare `needs`, `provide`, and `fails` at the platform host boundary ([main.blood](../main.blood), asset loading in [render.blood](../render.blood), and CLI inspection in [inspect.blood](../inspect.blood)). Core simulation ([world.blood](../world.blood), [combat.blood](../combat.blood), [game.blood](../game.blood)) needs no clock, filesystem, or window.

## Input & presentation

- **Event polling:** Poll the AppKit host in [main.blood](../main.blood). Printable keys arrive via `EV_TEXT`/`EV_COMMIT`, named keys via `EV_KEY`, releases via `EV_KEY_UP`, and focus loss via `EV_BLUR`. Suppress OS auto-repeat (`MOD_REPEAT`) and latch attack/jump edges until consumed by a simulation tick.
- **Game flow:** `Mode` supports `Title`, `Story`, `Play`, `Pause`, `StageClear`, `Won`, and `Lost`. `Title` → `Story` → `Play` → (`StageClear` → `Play` per stage) → `Won`/`Lost` → instant `Play` retry.
- **GPU batching & preloading:** Preload all stage `sky`/`road` textures, `fighters.png` (6-row `800×432`, with `288`/`216` legacy fallback), `hud.png`, and optional `menus.png` / `story.png` once at startup. Draw using `ui.engine.image_inst` records in a pre-reserved, reusable framebuffer (`win.core.fb.images`).
- **Texture upload & filtering:** Decode straight-alpha RGBA PNGs once at startup with `image.png_decode`, validate dimensions, and resample 3× nearest-neighbor before uploading to keep pixel edges sharp under Metal's linear sampler. Keep transparent padding around sprite cells and reverse UVs for left-facing sprites.
- **Logical viewport & sorting:** Render a 480 × 270 logical scene with aspect-preserving letterboxing. Anchor sprites at the feet, keep ground shadows at the feet's ground projection during jumps, and depth-sort draw indices by foot `y` without reordering simulation slots.

## Headless agent inspection CLI

[inspect.blood](../inspect.blood) and [main.blood](../main.blood) expose zero-overhead diagnostic flags:
- `--validate-assets`: verifies PNG dimensions across all stages, 1px sprite cell border padding, and encounter/drop coordinate bounds (no window opened).
- `--contact-sheet [--out path]`: writes a checkerboard + grid + ground-line + `(36, 67)` anchor crosshair + reach-bar diagnostic PNG of `assets/fighters.png` (no window opened).
- `--playtest`: runs a deterministic bot across all stages headlessly and prints per-stage timing, HP, and score (no window opened).
- `--snapshot [--title | --scene <name>] [--stage N] [--wave W] [--out path]`: renders any screen, stage, boss HUD, or story card through headless Metal readback.
- `--smoke`: runs a short focused-window scripted input sequence.

## Module map

| File | Responsibility |
| --- | --- |
| [world.blood](../world.blood) | Logical dimensions, `MAX_STAGES`, fixed-timestep `Timer`, `Actor`/`Pad`/`World` types, jump elevation, belt clamping, camera follow. |
| [combat.blood](../combat.blood) | Move startup/active/recovery, combo buffering, air strikes, HP-cost `Special`, attack-token aggro cap, knockdown + i-frames, boss armor/Phase 2, player-first interruption. |
| [game.blood](../game.blood) | Top-level `Mode` flow, multi-stage `spawn_wave`, subwave reinforcements, flexible pickups, stage transitions, victory/defeat/restart. |
| [render.blood](../render.blood) | Startup PNG validation/upload, frame/row selection, foot-sorted batching, HUD, boss bar/warning, story/stage-clear cards, optional `menus.png`/`story.png` overrides. |
| [inspect.blood](../inspect.blood) | Headless CLI helpers: arg parsing, scene setup, `--validate-assets`, `--contact-sheet`, and `--playtest`. |
| [main.blood](../main.blood) | Host window/effects boundary, event routing, fixed-tick loop, CLI dispatch (`--snapshot`, `--smoke`, inspection flags). |
| [content.blood](../content.blood) | Sample game data: Breakwater palette (`UI_*`), copy, move frame data, fighter stats, 2-stage definitions, encounters, bosses, pickups, asset paths. |
| [art.blood](../art.blood) | Offline placeholder PNG generator (`beat.art.main`). Overwrites all six standard sheets under `assets/`. |
| [bench.blood](../bench.blood) | Repeatable fixed-step fight microbenchmark (`blood bench -k fight`). |
| [world_tests.blood](../world_tests.blood) | Timer carry/stall cap, belt & camera bounds, jump elevation & air steering. |
| [combat_tests.blood](../combat_tests.blood) | Frame windows, hit masks, hit stop, combo buffering, dodge, jumps, air attacks, attack tokens, knockdown/i-frames, Special, boss armor. |
| [game_tests.blood](../game_tests.blood) | Input routing, repeat suppression, blur pause, pickups, subwaves, restart, inspect helpers, zero-alloc 2-stage scripted full run. |
| [render_tests.blood](../render_tests.blood) | Letterboxing, frame batch reuse, menu/story sheet overrides, animation/row fallbacks, boss HUD & zero-alloc cards. |

## Scope philosophy

Target a 16.67 ms frame budget at 60 Hz with short, predictable loops instead of scene graphs, physics middleware, or a generic ECS. Genre defaults and the explicit opt-out protocol live in [docs/DESIGN_DIRECTION.md](DESIGN_DIRECTION.md); asset specifications and tuning units live in [docs/CONTENT.md](CONTENT.md).
