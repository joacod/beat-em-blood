# Engine Architecture

`beat-em-blood` is an offline, single-player belt-scrolling beat ’em up engine for Apple Silicon Macs written in [Blood](https://blood-lang.org/). It ships two runnable games on the same engine code:

- **Breakwater** (`games/breakwater/`, default `./beat`) — raw two-stage sample game with procedural placeholder art.
- **Nightline** (`games/nightline/`, `./beat --demo`) — polished two-stage reference showcase demonstrating interactive menus, portrait dialog beats, layered art panels, and custom pixel art.

Keep `engine/` (`namespace beat.engine`) completely free of `beat.games.*` references; place game-specific data, bibles, and artwork under `games/<id>/`.

## Toolchain & host baseline

- **Blood toolchain:** `0.0.26`, pinned via [package.blood](../package.blood) and [package.lock](../package.lock). Keep both updated together during intentional upgrades.
- **Target platform:** macOS arm64 (Apple Silicon) with Apple Clang through Blood's official native host (`ui` and `image` packages).
- **Pre-alpha ABI note:** Blood is pre-alpha. Changes to the language or `ui` ABI require retesting against the new toolchain pin before adoption.

## `Game` cartridge & core invariants

1. **Immutable `Game` cartridge.** [engine/spec.blood](../engine/spec.blood) defines `Game`, carrying `CopyText`, `Palette`, `Rules`, `AssetPaths`, stage count, and non-capturing `fn` fields (`move_data`, `fighter`, `stage`, `encounter`, `dialog: fn(move DialogTrigger) -> DialogScene`). Pass `g: Game` by read-borrow. `Game.bake()` caches `[Move; 11]` and `[Fighter; 5]` at construction so hot-path lookups (`move_info`, `fighter_info`) stay branch-light and zero-allocation.
2. **Single-owner deterministic world.** `World` has one owner. Pass read borrows by default, `mut` for exclusive state updates, and `move` for ownership transfers. Avoid per-tick heap collections and shared mutable state.
3. **Bounded contiguous state.** Keep fighters in a fixed-size array with stable slots per encounter (`CAPACITY = 4` enemies plus the hero), stage textures in fixed `[Texture; MAX_STAGES]` arrays (`MAX_STAGES = 8`), and transient visual effects in a fixed `[Vfx; 8]` ring buffer (`vfx_head`, `vfx_live`). Use value records for input (`Pad`), move definitions (`Move`), and combat state (`Actor`).
4. **Zero-allocation hot paths.** Simulation (`step`, `fight`), full scripted runs (`complete_run`, `complete_game_run`), and warmed render frame assembly (`Screen.draw`) must pass `@budget(max_heap_allocs: 0, max_buffer_copies: 0)` tests. Measure release builds (`blood bench`) separately from display throughput.
5. **Fixed 60 Hz simulation step.** Advance using an integer nanosecond carry (`Timer.advance`) in sixtieths of a nanosecond. Cap elapsed time per poll at 100 ms (at most 6 catch-up ticks) to prevent spiral-of-death stalls.
6. **Effects at the boundary.** Declare `needs`, `provide`, and `fails` at the platform host boundary ([main.blood](../main.blood), asset loading in [engine/render.blood](../engine/render.blood), and CLI inspection in [engine/inspect.blood](../engine/inspect.blood)). Core simulation ([engine/spec.blood](../engine/spec.blood), [engine/world.blood](../engine/world.blood), [engine/combat.blood](../engine/combat.blood), [engine/game.blood](../engine/game.blood)) needs no clock, filesystem, or window.

## Input, flow & presentation

- **Event polling & routing:** Poll the AppKit host in [main.blood](../main.blood). Printable keys arrive via `EV_TEXT`/`EV_COMMIT`, named keys via `EV_KEY`, releases via `EV_KEY_UP`, and focus loss via `EV_BLUR`. Suppress OS auto-repeat (`MOD_REPEAT`) and latch attack/jump edges until consumed by a simulation tick. Route non-`Play` events to `menu_input` in [engine/game.blood](../engine/game.blood).
- **Game flow** follows `Title` → `Story`/`Dialog` → `Play` → (`Dialog`/`StageClear` → `Play` per stage) → (`Dialog` →) `Won`/`Lost` → retry or `Title`. Optional `Mode.HeroSelect` runs before a start or retry and at stage boundaries according to the [roster rules](CONTENT.md#playable-heroes). `pick_origin` records where to return and `selected_stage` sets eligibility. The choice commits before spawning and healing.
- **Hero identity** lives in `World.hero_index`, separate from `Actor.skin`, which stays at zero for the player. `Game.allies` supplies up to three additional names, unlock stages, optional portraits and animation sheets. The renderer preloads their two-row textures once and uses the same frame numbers, mirroring and foot anchors. Combat never reads the roster.
- **Dialogue selection** goes through `Game.dialog_info(trigger, hero_index)` for scene entry, advancement and drawing. It uses the active ally's optional `Hero.dialog` script or the shared `Game.dialog`, then fills in names and portraits for beats marked `hero: true`. Stage-clear dialogue completes before the new stage's roster choice.
- **Interactive menus:** `MenuSub` tracks `None`, `StageSelect`, and `Controls`. `Title` offers `START GAME`, `STAGE SELECT` (when `g.stages > 1`), `CONTROLS`, and `QUIT` (sets `quit_requested = true` for clean exit). `Pause` offers `RESUME`, `RESTART STAGE`, `CONTROLS`, and `TITLE SCREEN`. `Won`/`Lost` offer `PLAY AGAIN` and `TITLE SCREEN`.
- **Layered `menus.png`:** When present, each `480 × 270` panel renders as a background layer first; live menu cursor, labels, controls overlay, and score always render on top (never short-circuited).
- **Portrait dialogs:** `Mode.Dialog` plays a `DialogScene` (up to 4 `DialogBeat`s) for `DialogTrigger` values `.Opening`, `.StageClear { stage }`, `.PreBoss { stage, wave }`, and `.Ending`, with optional `portraits.png` (`288 × 48`, 6 cells of `48 × 48`). `Enter`/`Z` advances; `Esc` skips immediately. Empty scenes (`count == 0`) fall back to generated story/stage-clear cards or direct `Play`/`Won`.
- **Visual feedback & VFX juice:** A zero-alloc `[Vfx; 8]` ring buffer renders `Spark` (hit impact), `Dust` (jump takeoff), and `Thud` (ground bounce). Actors use `Actor.flash` for hurt/armor tints, bosses pulse gold in Phase 2 (`hp * 2 <= max_hp`), KO'd actors blink and fade out, and `WARNING` / `GO` indicators animate. Optional hero row-3 cells `7..9` (`AssetPaths.extra_hero_frames` + `IdleArt`) provide alt idle, victory, and title-ready poses.
- **GPU batching & preloading:** Preload all stage `sky`/`road` textures, `fighters.png` (6-row `800 × 432`, with `288`/`216` legacy fallback), `hud.png`, and optional `walk.png`, `menus.png`, `story.png`, and `portraits.png` once at startup. Decode straight-alpha RGBA PNGs with `image.png_decode`, validate dimensions, and resample 3× nearest-neighbor before uploading to keep pixel edges sharp under Metal's linear sampler. Release all owned textures in `Screen.close`.
- **Walking and camera motion.** Ground steering advances `Actor.stride` by the larger absolute axis displacement after clamping. The optional [walk sheet](CONTENT.md#art) uses that distance to time foot contacts independently of camera motion. The shared camera follows forward within the unlocked bounds, advancing at most six pixels per simulation tick and easing into its target. Opening a gate extends those bounds without moving the camera directly.
- **Logical viewport & sorting:** Render a `480 × 270` logical scene with aspect-preserving letterboxing into `win.core.fb.images`. Anchor sprites at the feet `(36, 67)`, keep ground shadows at the feet's ground projection during jumps, mirror UVs for left-facing sprites, and depth-sort draw indices by foot `y` without reordering simulation slots.

## Headless agent inspection CLI

[engine/inspect.blood](../engine/inspect.blood) and [main.blood](../main.blood) expose zero-overhead diagnostic flags:

- `--list-games`: prints registered game IDs and titles, then exits `0`.
- `--demo`: selects the reference showcase (`nightline`).
- `--game <id>`: selects any registered game (`breakwater`, `nightline`, or custom additions); composes with every flag below:
  - `--validate-assets` checks roster metadata, PNG dimensions, cell padding for the cast, allies and portraits, and encounter/drop bounds.
  - `--contact-sheet [--hero N] [--out path]` draws the grid, ground line, `(36, 67)` anchor and reach bars over the cast sheet (default) or an ally sheet.
  - `--playtest`: runs a deterministic bot across all stages headlessly and prints per-stage timing, HP, and score (no window opened).
  - `--snapshot [--title | --scene <title|heroes|story|dialog|intermission|boss_intro|ending|play|pause|stage_clear|won|lost>] [--stage N] [--wave W] [--hero N] [--beat N] [--out path]` renders the selected scene through headless Metal readback. Dialogue beats use zero-based indices.
  - `--smoke`: runs a short focused-window scripted input sequence.

## Module map

| File | Responsibility |
| --- | --- |
| [main.blood](../main.blood) | Host window/effects boundary, game registry (`select_game`, `--list-games`, `--demo`, `--game`), event routing, fixed-tick loop, CLI dispatch. |
| [games_tests.blood](../games_tests.blood) | Registry lookup and zero-alloc `complete_game_run` regression tests for every registered game. |
| [engine/spec.blood](../engine/spec.blood) | `Game` cartridge, `CopyText`, `Palette`, `Rules`, `AssetPaths`, `DialogTrigger`/`DialogBeat`/`DialogScene`, `no_dialog`, `Game.bake()`. |
| [engine/world.blood](../engine/world.blood) | Logical dimensions, `MAX_STAGES`, `Timer`, `Actor`/`Pad`/`Vfx`/`MenuSub`/`World` types, `emit_vfx`, jump elevation, belt clamping, camera follow. |
| [engine/combat.blood](../engine/combat.blood) | Move startup/active/recovery, combo buffering, air strikes, HP-cost `Special`, attack-token aggro cap, knockdown + i-frames, boss armor/Phase 2, VFX/flash emission. |
| [engine/game.blood](../engine/game.blood) | Top-level `Mode` flow, `menu_input`, `Dialog` advancement/skip, multi-stage `spawn_wave`, subwave reinforcements, pickups, stage transitions, restart. |
| [engine/render.blood](../engine/render.blood) | Startup PNG validation/upload, layered menus, portrait dialog box, VFX, hit/Phase 2/KO tints, optional hero row-3 poses, foot-sorted batching, HUD, boss bar/warning. |
| [engine/inspect.blood](../engine/inspect.blood) | Headless CLI helpers: arg parsing, `setup_scene`, `validate_assets`, `portrait_padding_issues`, `write_contact_sheet`, `run_playtest`. |
| [engine/bench.blood](../engine/bench.blood) | Repeatable fixed-step fight microbenchmark (`blood bench -k fight`). |
| [engine/world_tests.blood](../engine/world_tests.blood) | Timer carry/stall cap, belt & camera bounds, jump elevation & air steering. |
| [engine/combat_tests.blood](../engine/combat_tests.blood) | Frame windows, hit masks, hit stop, combo buffering, dodge, jumps, air attacks, attack tokens, knockdown/i-frames, Special, boss armor, VFX/flash. |
| [engine/game_tests.blood](../engine/game_tests.blood) | Input/menu routing, repeat suppression, blur pause, dialog flow/skip/fallback, pickups, subwaves, restart, inspect helpers, zero-alloc scripted full run. |
| [engine/render_tests.blood](../engine/render_tests.blood) | Letterboxing, frame batch reuse, layered menu/story/portrait overrides, animation/row/extra-frame fallbacks, tint/alpha helpers, zero-alloc cards & dialogs. |
| [games/breakwater/content.blood](../games/breakwater/content.blood) | Default sample game cartridge (`breakwater`). |
| [games/breakwater/art.blood](../games/breakwater/art.blood) | Offline placeholder PNG generator (`beat.art.main`). Overwrites only `games/breakwater/assets/`. |
| [games/nightline/content.blood](../games/nightline/content.blood) | Reference showcase cartridge (`nightline`) with three playable couriers, individual replies, custom palette and 11 pixel-art sheets. |
| [games/nightline/GAME_BIBLE.md](../games/nightline/GAME_BIBLE.md) | Completed Game Bible mapped 1:1 to `games/nightline/content.blood` and `games/nightline/assets/`. |

## Scope philosophy

Target a 16.67 ms frame budget at 60 Hz with short, predictable loops instead of scene graphs, physics middleware, or a generic ECS. Genre defaults and the explicit opt-out protocol live in [docs/DESIGN_DIRECTION.md](DESIGN_DIRECTION.md); asset specifications and tuning units live in [docs/CONTENT.md](CONTENT.md).
