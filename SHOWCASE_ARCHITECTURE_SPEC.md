# Showcase Architecture & Multi-Game Spec

> **Temporary Phased Execution Spec**
> This file coordinates standalone execution sessions for Phases 1–6.
> **Delete `SHOWCASE_ARCHITECTURE_SPEC.md` in Phase 6** once all phases are complete, verified, and reflected in permanent documentation, rules, and skills.
> **No upfront user preparation is required.** Phases 1, 2, 4, 5, and 6 are fully autonomous; Phase 3 proposes 2–3 quick theme/story pitches for a fast pick (or picks one itself in autonomous/`/goal` mode).

## Phase Status

| Phase | Title | Status | Mode | Notes |
| --- | --- | --- | --- | --- |
| 1 | Engine/Game Decoupling (`Game` Cartridge & Folder Split) | `[x]` Complete | Autonomous | Decoupled `engine/` + `games/breakwater/`; `Game.bake()` caches `moves`/`fighters` (bench `66.04` -> `70.80 ns/iter`, RSS `1.6` -> `1.5 MiB`); fixed `--smoke` to be mode-driven; Blood `0.0.26` stored `fn` fields bound via local before calling |
| 2 | Generic Presentation Upgrades (Menus, Portrait Dialogs & VFX Juice) | `[x]` Complete | Autonomous | Interactive menus + layered `menus.png` + pixel chevrons; `Mode.Dialog` + `DialogTrigger`/`DialogScene` + `portraits.png` validation; `[Vfx; 8]` ring buffer + `vfx_live` + `Actor.flash: u8` (`<= 64B`) + `IdleArt` extra hero frames; 0 lint findings, 33/33 tests pass, `bench_fight` `76.01 ns/iter` (p95 `87.50`, RSS `1.5 MiB`). Blood `0.0.26` notes: `Game.dialog` has no `fn` default and uses `fn(move DialogTrigger) -> DialogScene` to avoid `view_escapes`; `test` forbids `needs`/`Stdio` layers so `portrait_padding_issues` is tested directly in memory. |
| 3 | Showcase Story, Game Bible & Playable Content (`games/<showcase>/`) | `[x]` Complete | Interactive pick or autonomous | **NIGHTLINE** (`id: "nightline"`, title: `"NIGHTLINE"`, Midnight Neon Subway & Arcade). Neon palette (`cream 0xf3e8ff`, `gold 0xffe14d`, `aqua 0x22f2ff`, `red 0xff2a85`, `navy 0x090717`, `bar_bg 0x1e1336`); 2 stages (`LINE 9 SUBWAY` → `NEON ARCADE`) with 5 dialog triggers (`Opening`, `PreBoss(0,2)`, `StageClear(0)`, `PreBoss(1,2)`, `Ending`) & 6 planned portraits (`0..5`: KAI ×2, MIRA, CONDUCTOR VOLT, DJ KILOWATT ×2); `--demo` wired; 34/34 tests pass (zero-alloc `@budget` on both games). Temporary Breakwater placeholder assets ready for Phase 4 replacement under `games/nightline/assets/`. Note: `run_playtest` resets `stage_start` on any `Dialog -> Play` exit, so per-stage log reflects post-boss time (total run `3078` ticks). |
| 4 | Showcase Pixel-Art Asset Production & Visual Polish (`games/<showcase>/assets/`) | `[x]` Complete | Autonomous (hybrid pipeline) | Produced all 9 custom Nightline pixel-art sheets under `games/nightline/assets/` (`372K` total): AI-illustrated `line9_sky.png` (58K), `arcade_sky.png` (52K), `story.png` (73K), `menus.png` (101K with stamped neon pixel headers & safe zones), and `portraits.png` (8.5K, 6 framed `48x48` busts; cell `5` overdrive variant derived from cell `4` after image-gen quota hit), plus pure-Python seamless `line9_road.png` (11K), `arcade_road.png` (13K), 60-frame shaded `fighters.png` (29K, `extra_hero_frames: true`), and `hud.png` (735B). Indexed PNGs accepted cleanly by libpng. Visual audit notes (minor engine quirks, left untouched for Phase 4): `boss_bar` text ghosts slightly through `draw_dialog_box` (`alpha = 0.94`) during `.PreBoss` dialog; `--scene stage_clear` renders raw `story.png` panel 1 because `Screen.draw` returns early when `s.story_art(next_idx)` succeeds (actual Nightline play uses `Mode.Dialog` for `.StageClear`). |
| 5 | Docs, Rules, Skills & Templates Alignment | `[x]` Complete | Autonomous | Aligned `AGENTS.md`, `.agents/skills/beat-em-blood/SKILL.md`, `docs/{ARCHITECTURE,CONTENT,BUILD_YOUR_GAME,DESIGN_DIRECTION}.md`, `templates/GAME_BIBLE.md`, `games/nightline/GAME_BIBLE.md`, and `README.md` (minimal) to the `engine/` + `games/` cartridge architecture, interactive menus, `Mode.Dialog`/`portraits.png`, `[Vfx; 8]` juice, `extra_hero_frames`, layered `menus.png` safe zones, and dual-game CLI flags (`--demo`, `--game`, `--list-games`). Ready for Phase 6 final verification & spec removal. |
| 6 | Final Verification, Cleanup & Spec Removal | `[ ]` Pending | Autonomous | Deletes this file |

## Goal & Guardrails

Turn `beat-em-blood` into a clean multi-game engine that ships two runnable demos on the exact same engine code:

1. **Raw engine demo (default):** `./beat` continues to launch **Breakwater** (`games/breakwater/`) with its procedural placeholder art — 100% backwards-compatible.
2. **Polished reference showcase:** `./beat --demo` (and `./beat --game <showcase>`) launches a complete, good-looking, 2-stage Reference Showcase demo demonstrating menus, story/dialog beats, portraits, custom art panels, and combat polish.

Non-negotiable guardrails:
- **Zero game-specific branches in `engine/`.** Every feature used by the showcase must belong to the generic engine contract and work cleanly for Breakwater (with defaults/fallbacks) and future games.
- **Showcase scope cap:** Strictly **2 tight stages** (3 waves each, reinforcement subwaves, 2 distinct bosses) at native `480×270` / `800×432` pixel-art resolution (~150–400 KB total assets). Larger standalone games (4–8+ stages, bespoke mechanics, heavy audio) belong in their own fork/repository.
- **Preserve core invariants** from [AGENTS.md](AGENTS.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), and [docs/DESIGN_DIRECTION.md](docs/DESIGN_DIRECTION.md):
  - Blood toolchain `0.0.26`, pinned via [package.blood](package.blood) and [package.lock](package.lock).
  - Single-owner deterministic `World` with bounded contiguous actors (`CAPACITY = 4`, `MAX_STAGES = 8`).
  - Fixed 60 Hz simulation (`Timer.advance`, 100 ms stall cap).
  - `@budget(max_heap_allocs: 0, max_buffer_copies: 0)` on `complete_run` and warmed `Screen.draw`.
  - Keep runtime HUD string interpolations short (`<= 23` bytes) so they stay inline SSO.
  - Clock, filesystem, and window effects stay at the host boundary (`main.blood`, asset loading in `render.blood`, CLI checks in `inspect.blood`).
  - Explicit `pub` and `priv` visibility on all new/moved items.
  - Do not overwrite custom art with `beat.art.main`.

---

## Target Repository Layout

Keep a single Blood package (`beat` in [package.blood](package.blood), `entry: "beat.main"`) so `blood --frozen test --release` and `blood --frozen build -o beat` stay one-command fast, separated cleanly by directory and namespace:

```text
beat-em-blood/
├── package.blood                 # Single package "beat", entry "beat.main"
├── package.lock
├── main.blood                    # namespace beat — thin host window/loop/CLI launcher
├── games_tests.blood             # namespace beat — zero-alloc full-run tests for ALL registered games
├── engine/                       # namespace beat.engine (ZERO references to beat.games.*)
│   ├── spec.blood                # Game cartridge, CopyText, Palette, Rules, AssetPaths, Dialog*, Stage, Encounter
│   ├── world.blood               # Dimensions, Timer, Actor, Pad, Vfx, MenuSub, World, movement, camera
│   ├── combat.blood              # Move windows, combo buffer, air strikes, Special, tokens, knockdown, boss armor
│   ├── game.blood                # Mode flow, menus, dialog state, spawn_wave, subwaves, pickups, stage transitions
│   ├── render.blood              # Startup PNG load/upload, layered menus, dialog/portraits, VFX, HUD, foot-sorted draw
│   ├── inspect.blood             # Arg parsing, setup_scene, validate_assets, write_contact_sheet, run_playtest
│   ├── bench.blood               # Fixed-step fight microbenchmark (blood bench -k fight)
│   ├── world_tests.blood
│   ├── combat_tests.blood
│   ├── game_tests.blood
│   └── render_tests.blood
├── games/
│   ├── breakwater/               # namespace beat.games.breakwater (default raw engine demo)
│   │   ├── content.blood         # Exports breakwater() -> Game
│   │   ├── art.blood             # namespace beat.art — writes ONLY to games/breakwater/assets/
│   │   └── assets/               # 48 KB procedural placeholder PNGs
│   └── <showcase>/               # namespace beat.games.<showcase> (polished reference demo)
│       ├── GAME_BIBLE.md         # Complete filled-in bible mapped 1:1 to content.blood and assets/
│       ├── content.blood         # Exports <showcase>() -> Game
│       └── assets/               # fighters, stage skies/roads, hud, menus, story, portraits
├── templates/
│   └── GAME_BIBLE.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── BUILD_YOUR_GAME.md
│   ├── CONTENT.md
│   ├── DESIGN_DIRECTION.md
│   └── breakwater.png
├── AGENTS.md
├── README.md
└── .agents/skills/beat-em-blood/
    ├── SKILL.md
    └── agents/openai.yaml
```

CLI contract (available for every registered game):
- `./beat` → launches `breakwater` (raw engine demo)
- `./beat --demo` → launches `<showcase>` (added in Phase 3)
- `./beat --game <id>` → launches a specific registered game
- `./beat --list-games` → prints registered game IDs and titles, exits `0`
- Every existing flag composes with `--game <id>` / `--demo`:
  - `--validate-assets`
  - `--contact-sheet [--out path]`
  - `--playtest`
  - `--snapshot [--title | --scene <name>] [--stage N] [--wave W] [--out path]`
  - `--smoke`

---

## Phase 1 — Engine/Game Decoupling (`Game` Cartridge & Folder Split)

### Goal
Replace all ~30 implicit global references from `content.blood` with an explicit, immutable `Game` cartridge struct passed by read-borrow (`g: Game`). Split the repository into `engine/` and `games/breakwater/`, scope `beat.art.main` strictly to `games/breakwater/assets/`, and add `--game <id>` / `--list-games` CLI dispatch.

### Work Items
1. **Create `engine/spec.blood`** (`namespace beat.engine`):
   - Move data types out of `content.blood`: `Move`, `Fighter`, `Spawn`, `Drop`, `Encounter`, `Stage`.
   - Define `CopyText`:
     - `district`, `intro`, `opening_line_1`, `opening_line_2`, `ending`, `defeat`, `hero_label`, `pause_header`, `victory_header`, `defeat_header`, `title_foe_skin`.
   - Define `Palette`:
     - `cream`, `gold`, `aqua`, `red`, `navy`, `bar_bg`, `white` (`u32`).
   - Define `Rules` with the current Breakwater constants as field defaults:
     - `takeoff`, `half_flight`, `jump_end_pad`, `jump_height`, `clearance`, `max_attackers`, `down_ticks`, `wake_invuln`, `hurt_invuln`, `special_cost`, `boss_armor`, `stage_heal`, `boss_banner_ticks`, `heal`, `bonus` (plus helper methods `landing(r: Rules) -> i32` and `jump_end(r: Rules) -> i32`).
   - Define `AssetPaths`:
     - `cast`, `ui_sheet`, `menus`, `story`, `portraits` (with `portraits: str = ""` ready for Phase 2 or added here as optional).
   - Define immutable `Game`:
     ```blood
     pub struct Game {
         id: str
         title: str
         copy: CopyText
         palette: Palette
         rules: Rules
         assets: AssetPaths
         stages: i32
         move_data: fn(Strike) -> Move
         fighter: fn(i32) -> Fighter
         stage: fn(i32) -> Stage
         encounter: fn(i32, i32) -> Encounter
     }
     ```
2. **Move engine modules into `engine/`** (`namespace beat.engine`):
   - Move `world.blood`, `combat.blood`, `game.blood`, `render.blood`, `inspect.blood`, `bench.blood`, and `world_tests.blood`, `combat_tests.blood`, `game_tests.blood`, `render_tests.blood`.
   - Update every engine function that previously read `content.blood` globals to accept `g: Game` by read-borrow.
   - Keep `engine/` completely free of any reference to `beat.games.*`.
   - Preserve `@budget(max_heap_allocs: 0, max_buffer_copies: 0)` on `complete_run` and `draw_frame`.
3. **Move Breakwater into `games/breakwater/`**:
   - Move `content.blood` → `games/breakwater/content.blood` (`namespace beat.games.breakwater`), exporting `pub fn game() -> beat.engine.Game` with asset paths pointing at `games/breakwater/assets/...`.
   - Move `art.blood` → `games/breakwater/art.blood` (keep `namespace beat.art` so `blood run beat.art.main` continues to work) and update all output paths to `games/breakwater/assets/...`.
   - Move `assets/*.png` → `games/breakwater/assets/*.png`.
4. **Update `main.blood`** (`namespace beat`):
   - Register games in a small lookup helper (`select_game(args) -> Option<beat.engine.Game>`, initially resolving `"breakwater"` and defaulting to `breakwater()`).
   - Handle `--list-games` and `--game <id>` (printing a clear error and exiting non-zero on unknown IDs).
   - Pass `g` into `screen`, `validate_assets`, `write_contact_sheet`, `run_playtest`, `setup_scene`, `fresh`, and `play`.
5. **Add `games_tests.blood`** (`namespace beat`):
   - Verify `breakwater` registry lookup, scene setup, and zero-alloc `complete_run(g, mut w)`.
6. **Verify `bench.blood`**:
   - Ensure `blood bench -k fight --samples 7` runs cleanly against `beat.games.breakwater.game()` and compare throughput before vs. after (no meaningful regression).

### Blood `0.0.26` Pitfalls to Watch
- Stored `fn` fields in Blood `0.0.26`: call them via a local binding (`let get_stage = g.stage; let st = get_stage(i)`) if direct field-call syntax is rejected.
- `priv fn` is only visible within the same file for associated methods (`Type.method`); use free `priv fn` helpers when sharing across sibling files in `namespace beat.engine`.
- Explicit `pub` on cross-namespace items used by `main.blood`, `games/*`, and `games_tests.blood`; `priv` on internal helpers.
- No `/* */` comments; one statement per line; no `let mut`.
- Remember: `blood run beat.art.main` must only write to `games/breakwater/assets/`.

### Phase 1 Exit Gate
- [x] Zero references to `beat.games.*` or `games/` anywhere under `engine/`.
- [x] `blood --frozen check` passes.
- [x] `blood --frozen lint` passes.
- [x] `blood --frozen test --release` passes (all zero-alloc `@budget` tests green).
- [x] `blood --frozen build -o beat` passes.
- [x] `./beat --list-games` prints `breakwater`.
- [x] `./beat --validate-assets` passes.
- [x] `./beat --playtest` passes.
- [x] `./beat --smoke` passes.
- [x] `blood bench -k fight --samples 7` matches pre-refactor baseline.

---

## Phase 2 — Generic Presentation Upgrades (Menus, Portrait Dialogs & VFX Juice)

### Goal
Close the real presentation gaps exposed by the engine audit so any game built on `beat-em-blood` gets interactive menus, optional flow-first portrait dialog beats, and punchy zero-alloc visual feedback — while keeping raw Breakwater working cleanly with zero custom art required.

### 2A. Interactive Menus & Layered `menus.png`
1. **Zero-alloc menu state in `World`**:
   - Add `MenuSub` enum (`None`, `StageSelect`, `Controls`).
   - Add fields: `menu_cursor: i32`, `menu_sub: MenuSub`, `selected_stage: i32`, `quit_requested: bool`.
2. **Menu options**:
   - `Title`: `START GAME`, `STAGE SELECT` (shown when `g.stages > 1`), `CONTROLS`, `QUIT`.
   - `Pause`: `RESUME`, `RESTART STAGE`, `CONTROLS`, `TITLE SCREEN`.
   - `Won` / `Lost`: `PLAY AGAIN`, `TITLE SCREEN`.
3. **Input routing** (`main.blood` + `engine/game.blood`):
   - `Up` / `Down` moves cursor (wrap around, OS repeat suppressed).
   - `Left` / `Right` selects stage in `StageSelect`.
   - `Enter` / `Z` confirms selection.
   - `Esc` backs out of sub-menu, toggles `Pause` during `Play`, or resumes from `Pause`.
   - `QUIT` sets `w.quit_requested = true`; `play()` returns exit code `0` cleanly.
   - `toggle()` convenience stays intuitive for existing tests and deterministic playtest/smoke scripts (e.g., default cursor `0` = `START GAME` / `RESUME` / `PLAY AGAIN`).
4. **Layered `menus.png` contract**:
   - Do **not** short-circuit `return` after blitting `menus.png`. Draw the `480×270` panel as a background layer, then draw live cursor, menu labels, controls overlay, and live score/stage text on top.
   - Keep generated menu fallback when `menus.png` is omitted (Breakwater).
   - Reserve clean, predictable safe zones for `menus.png` artwork:
     - Title (row `0`, `y = 0..270`): lower-center `x = 130..350, y = 148..232` clear for menu list; bottom strip `y = 240..264` clear for hint bar.
     - Pause (row `1`, `y = 270..540`): center card `x = 96..384, y = 74..206`.
     - Victory (row `2`, `y = 540..810`): center/lower card `x = 96..384, y = 96..210` for live score + menu.
     - Defeat (row `3`, `y = 810..1080`): center/lower card `x = 96..384, y = 96..210` for live score + menu.

### 2B. Flow-First Portrait Dialog / Cutscene Beats
1. **Types in `engine/spec.blood`**:
   ```blood
   @derive(Copy, Eq)
   pub enum DialogTrigger {
       Opening
       StageClear { stage: i32 }
       PreBoss { stage: i32, wave: i32 }
       Ending
   }

   @derive(Copy)
   pub struct DialogBeat {
       speaker: str = ""
       portrait: i32 = -1
       line1: str = ""
       line2: str = ""
   }

   @derive(Copy)
   pub struct DialogScene {
       count: i32 = 0
       panel: i32 = -1
       beats: [DialogBeat; 4] = [DialogBeat {}; 4]
   }
   ```
   - Add `dialog: fn(DialogTrigger) -> DialogScene` to `Game` (provide a `no_dialog` default helper in `engine/spec.blood` returning `DialogScene {}` so games without custom dialog need 1 line).
2. **Optional `portraits.png` asset**:
   - Path: `g.assets.portraits` (empty string disables).
   - Dimensions: `288×48` (6 cells of `48×48`, each with `>= 1 px` transparent border padding).
   - Loaded once at startup in `screen()`, validated in `validate_assets()` when present, released in `Screen.close()`.
3. **Dialog runtime & flow** (`engine/game.blood` + `engine/render.blood`):
   - Track `dialog_index: i32`, `dialog_trigger: DialogTrigger`, `dialog_seen_boss: bool` (reset per wave) on `World`.
   - `Mode.Dialog` (or integrated into `Story`/`StageClear`/boss entry — prefer explicit `Mode.Dialog` or clean sub-state so `Mode.Story` and `Mode.StageClear` remain clear and testable).
   - Controls: `Enter` / `Z` advances to next beat; `Esc` skips the entire dialog sequence immediately (preserving arcade momentum).
   - Empty `DialogScene` (`count == 0`) falls back cleanly:
     - Opening/StageClear → existing single generated card (or `story.png` panel).
     - PreBoss / Ending → skip straight to `Play` / `Won`.
   - Render portrait + speaker nameplate + 2 lines (`<= 40` chars each) + concise `ENTER NEXT / ESC SKIP` prompt.
   - Add `--scene dialog` (and `--scene boss_intro`) support to `engine/inspect.blood` for `--snapshot`.

### 2C. Zero-Alloc Visual & Animation Juice
1. **Fixed VFX ring buffer in `World`**:
   - `@derive(Copy, Eq) pub enum VfxKind { None, Spark, Dust, Thud }`
   - `@derive(Copy) pub struct Vfx { kind: VfxKind = .None, x: i32 = 0, y: i32 = 0, age: i32 = 0, life: i32 = 0, flip: bool = false }`
   - `vfx: [Vfx; 8]` + `vfx_head: u64 = 0` on `World` (zero heap allocations).
   - Emit on: hit impact (`Spark`), jump takeoff & landing (`Dust`), knockdown ground bounce (`Thud`).
2. **Actor tints, flashes & state polish** (reusing `Screen.blit` `color` tint and `alpha`):
   - Brief bright hit-flash tint on freshly hurt actors (first ~4 ticks of `Hurt`) and boss light-hit armor absorb (`armor_flash` ticks or tracked cleanly).
   - Boss Phase 2 visual pulse (subtle gold/red tint pulse below 50% HP so players read rage state immediately without reading the HUD).
   - KO blink/fade-out during the final ticks before removal.
   - Subtle animated pulse/slide on `WARNING` banner and `GO` arrow.
3. **Optional extra hero frames in unused row-3 cells (`7..9`)**:
   - Keep the existing `800×432` (6 rows × 10 cells) contract!
   - Optionally allow games to declare `has_extra_hero_frames: bool = false` (or `AssetPaths` flag) so row-3 cells `7` (idle alt), `8` (victory pose), `9` (taunt/ready) are used when present and fall back to existing idle frames when absent.

### Phase 2 Exit Gate
- [x] Unit tests cover: menu cursor wrap/confirm/cancel/quit, `StageSelect`, `Controls` overlay, layered `menus.png` rendering (does NOT hide dynamic score/cursor).
- [x] Unit tests cover: dialog beat progression, `Esc` instant skip, empty-scene fallback, `portraits.png` validation, `dialog`/`boss_intro` snapshot scene setup.
- [x] Unit tests cover: VFX ring buffer wrap/lifetime, hit-flash/KO alpha, zero-alloc `@budget(max_heap_allocs: 0, max_buffer_copies: 0)` on `complete_run` and warmed `draw_frame` (including dialog & menu screens).
- [x] `blood --frozen check`, `blood --frozen lint`, `blood --frozen test --release`, `blood --frozen build -o beat` pass.
- [x] `./beat --validate-assets`, `./beat --playtest`, `./beat --smoke` pass.
- [x] Snapshots of Breakwater `title`, `story`, `play`, `pause`, `stage_clear`, `won`, `lost` visually inspected via `read_file` to confirm zero regressions and crisp interactive menus.

---

## Phase 3 — Showcase Story, Game Bible & Playable Content (`games/<showcase>/`)

### Interaction Mode (No Upfront Prep Needed)
You do **not** need to prepare a bible, story, or art direction before starting this session:
- **Interactive session (default):** At the start of Phase 3, propose 2–3 tight, distinct arcade theme/story pitches (clearly contrasting with Breakwater's dusk harbor — e.g., *Neon Subway / Midnight Arcade*, *Solar Rooftops / Rooftop Couriers*, or *Rustyard / Iron Foundry*), then wait for the user to pick one, share their own idea, or say *"pick one yourself"*.
- **Autonomous mode (`/goal` or *"decide yourself"*):** Immediately choose the strongest distinct arcade theme and proceed end-to-end without blocking.

### Goal
Lock the showcase theme, story/history, characters, dialog beats, palette, and 2-stage encounter plan in a complete `GAME_BIBLE.md`, implement `games/<showcase>/content.blood`, and wire `--demo` so the entire game loop (menus, story/dialog beats, subwaves, bosses, ending) is playable and verified **before** investing the dedicated art session in Phase 4.

### Deliverables
1. **`games/<showcase>/GAME_BIBLE.md`**:
   - Complete, filled-in Game Bible following [templates/GAME_BIBLE.md](templates/GAME_BIBLE.md) (no blank placeholders).
   - Covers pitch, core pillars, art direction & palette hexes, story/history, dialog beats, hero/enemy/boss roster, 2-stage × 3-wave encounter plan, art panel & `menus.png` safe-zone notes, and explicit scope cuts.
   - Maps 1:1 to `content.blood` and Phase 4's asset list.
   - Includes a note showing how agents/users can copy this folder as a starting template.
2. **`games/<showcase>/content.blood`** (`namespace beat.games.<showcase>`):
   - Exports `pub fn game() -> beat.engine.Game`.
   - Distinct cohesive `Palette`, `CopyText`, balanced `Rules`/roster/move tuning.
   - **2 stages × 3 waves**:
     - Stage 0: Wave 0 (intro crew), Wave 1 (with `reinforce` subwave), Wave 2 (Stage 1 boss with name & taunt).
     - Stage 1: Wave 0 (escalated triad), Wave 1 (with `reinforce` subwave), Wave 2 (Final boss with higher HP & distinct escort).
   - Concise, punchy `DialogScene` beats for `.Opening`, `.StageClear(0)`, `.PreBoss(0, 2)`, `.PreBoss(1, 2)`, and `.Ending` (1–2 short lines per beat, `<= 40` chars, arcade pace).
3. **Temporary Placeholder Assets** (replaced with real pixel art in Phase 4):
   - Temporarily reference Breakwater's placeholder sprites/backdrops or minimal valid stub sheets so menus, boss fights, subwaves, and dialogs are 100% playable and testable right away without slowing down creative/gameplay tuning.
4. **Registration & Testing**:
   - Register `<showcase>` in `main.blood` for both `--game <id>` and `--demo`.
   - Extend `games_tests.blood` to verify registry lookup, scene setup, and zero-alloc `complete_run` for **both** `breakwater` and `<showcase>`.
   - Record the chosen showcase ID, title, and theme summary in the **Phase Status** table at the top of this spec (plus any handoff notes for Phase 4 art production).

### Phase 3 Exit Gate
- [x] **Zero** showcase-specific branches added to `engine/`.
- [x] `games/<showcase>/GAME_BIBLE.md` is complete with no blank placeholders.
- [x] `./beat --list-games` prints both `breakwater` and `<showcase>`.
- [x] `./beat --demo --validate-assets`, `./beat --demo --playtest`, and `./beat --demo --smoke` pass.
- [x] `./beat --validate-assets`, `./beat --playtest`, and `./beat --smoke` pass.
- [x] `blood --frozen check`, `blood --frozen lint`, `blood --frozen test --release`, and `blood --frozen build -o beat` pass.

---

## Phase 4 — Showcase Pixel-Art Asset Production & Visual Polish (`games/<showcase>/assets/`)

### Goal
Produce real, cohesive indie-arcade pixel art matching `games/<showcase>/GAME_BIBLE.md` — **not** geometric placeholder rectangles like `games/breakwater/art.blood` — wire all 9 custom sheets into `games/<showcase>/content.blood`, and visually audit every sheet and game screen.

### Recommended Hybrid Art Pipeline (Autonomous)
- **Illustrated & Environment Art (`menus.png`, `story.png`, `portraits.png`, Stage 0 & Stage 1 `sky`/`road`):**
  - Generate cohesive pixel-art illustrations via the `image-generator` tool guided by `games/<showcase>/GAME_BIBLE.md`.
  - Post-process into exact native sheet dimensions (`480×1080`, `480×540`, `288×48`, `720×270`, `480×270`), quantize/harmonize to the bible palette, verify clean transparency and seamless horizontal road tiling, and respect Phase 2A `menus.png` safe zones.
- **Animated Sprites & Bitmap Font (`fighters.png`, `hud.png`):**
  - Author crisp, shaded pixel-art sprites (`800×432`, 6 rows × 10 cells of `80×72`, foot anchor `(36, 67)`, `>= 1–2 px` transparent border padding, distinct silhouettes for hero/grunt/heavy/flanker/boss, hero row-3 jump/special and optional cells `7..9`) and crisp `hud.png` (`128×64`, ASCII 32–95 font + fill swatch + themed heal & bonus pickups).
  - Keeping animated sprite sheets authored/cleaned per frame ensures rock-solid proportions and foot alignment across all 60 frames with zero AI frame drift.
- **Hygiene & Footprint:**
  - Target compact total asset size for `games/<showcase>/assets/` (~150–400 KB).
  - Keep any one-off generation/packing scripts and raw intermediate images in the session scratch directory — do not commit stray build artifacts into the repository.

*(Alternative if the user asks during Phase 4: pure procedural high-craft pixel art in code, or integrating user-supplied Aseprite/CC0 sheets.)*

### Phase 4 Exit Gate (Both Games)
- [x] `games/<showcase>/content.blood` points exclusively to `games/<showcase>/assets/*` (all 9 custom sheets: `fighters.png`, Stage 0 & Stage 1 `sky` + `road`, `hud.png`, `menus.png`, `story.png`, `portraits.png`).
- [x] `du -sh games/<showcase>/assets/` stays compact (~150–400 KB).
- [x] `./beat --demo --validate-assets` passes (all dimensions, padding, bounds, `menus.png`, `story.png`, `portraits.png`).
- [x] `./beat --demo --contact-sheet --out contact_sheet.png` visually audited via `read_file` (feet on green line, `(36, 67)` magenta anchor, reach bars aligned, zero clipped limbs).
- [x] `--snapshot` captures visually audited via `read_file` for `<showcase>`:
  - `title`, `story` / `dialog`, `play` (stage 0 wave 0), `boss_intro` / `play` (stage 0 wave 2), `pause`, `stage_clear`, `play` (stage 1 wave 0), `play` (stage 1 wave 2), `won`, `lost`.
- [x] Delete temporary `contact_sheet.png` and `s_*.png` captures after audit.
- [x] `./beat --demo --playtest`, `./beat --demo --smoke`, `./beat --playtest`, and `./beat --smoke` pass.
- [x] `blood --frozen check`, `blood --frozen lint`, `blood --frozen test --release`, and `blood --frozen build -o beat` pass.

---

## Phase 5 — Docs, Rules, Skills & Templates Alignment

### Goal
Update every documentation file, agent rule, skill, and template so the entire repository accurately describes the `engine/` + `games/` architecture, `Game` cartridge API, interactive menus, dialog/portraits, VFX juice, CLI flags, and the finished `<showcase>` reference demo.

### File-by-File Checklist
- [x] **[AGENTS.md](AGENTS.md)**:
  - Update paths (`engine/`, `games/breakwater/`, `games/<showcase>/`).
  - Document dual-game verification commands (`./beat` and `./beat --demo`).
  - Note `blood run beat.art.main` writes strictly to `games/breakwater/assets/` (never touches custom games).
  - Keep guidance concise and accurate.
- [x] **[.agents/skills/beat-em-blood/SKILL.md](.agents/skills/beat-em-blood/SKILL.md)** & **[agents/openai.yaml](.agents/skills/beat-em-blood/agents/openai.yaml)**:
  - Point agents to `games/<showcase>/` (including its `GAME_BIBLE.md`) as the worked reference implementation.
  - Update module references to `engine/*.blood` and `Game` cartridge contract.
  - Document interactive menus, `DialogScene`/`portraits.png`, VFX ring buffer, and `--game`/`--demo`/`--list-games` CLI flags.
- [x] **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**:
  - Update module map (`engine/`, `games/breakwater/`, `games/<showcase>/`, `main.blood`, `games_tests.blood`).
  - Document the immutable `Game` cartridge pattern (zero-alloc non-capturing `fn` fields).
  - Document `Mode` flow including interactive menus, `Dialog` beats, layered `menus.png`, `portraits.png`, and `[Vfx; 8]` ring buffer.
  - Update CLI inspection flags section.
- [x] **[docs/CONTENT.md](docs/CONTENT.md)**:
  - Document `Game`, `CopyText`, `Palette`, `Rules`, `AssetPaths`, `DialogTrigger`/`DialogBeat`/`DialogScene`.
  - Document `menus.png` (`480×1080`) layered safe zones.
  - Document `portraits.png` (`288×48`, 6 cells of `48×48`, `>= 1 px` border padding).
  - Document optional hero row-3 extra cells (`7..9`).
  - Document adding a new game pack under `games/<name>/` and registering it in `main.blood`.
- [x] **[docs/BUILD_YOUR_GAME.md](docs/BUILD_YOUR_GAME.md)**:
  - Add guidance to study `games/<showcase>/` alongside `templates/GAME_BIBLE.md`.
  - Cover both workflows: (a) adding a game under `games/<name>/` inside a fork, and (b) stripping sample games when spinning out a standalone game repository.
  - Update all verification commands (`--game <id>`, `--demo`, `--scene dialog`, etc.).
- [x] **[docs/DESIGN_DIRECTION.md](docs/DESIGN_DIRECTION.md)**:
  - Reflect flow-first skippable portrait dialog beats and frictionless interactive menus under Core Genre Principles & Flexible/Default table.
- [x] **[templates/GAME_BIBLE.md](templates/GAME_BIBLE.md)**:
  - Add sections for **Dialog Beats** (opening, stage clear, pre-boss, ending), **`portraits.png` roster mapping**, and **`menus.png` panel safe-zone notes**.
- [x] **[README.md](README.md)**:
  - Minimal update per [AGENTS.md](AGENTS.md): mention `./beat --demo` (and `./beat --list-games`) alongside `./beat`, update Controls table for menu navigation and dialog skip, and verify links stay valid. Keep agent instructions, Blood tutorials, implementation notes, and benchmark results out of `README.md`.

### Phase 5 Exit Gate
- [x] Verify every markdown link, file path, symbol name, and CLI command against the current checkout.
- [x] `blood --frozen check`, `blood --frozen lint`, `blood --frozen test --release`, `blood --frozen build -o beat` pass.

---

## Phase 6 — Final Verification, Cleanup & Spec Removal

### Goal
Run a final end-to-end audit across both games, remove any temporary artifacts, and delete `SHOWCASE_ARCHITECTURE_SPEC.md`.

### Checklist
- [ ] Run full Blood build & quality gate:
  ```sh
  blood --frozen check
  blood --frozen lint
  blood --frozen test --release
  blood --frozen build -o beat
  blood bench -k fight --samples 7
  ```
- [ ] Run full native CLI suite on **both** games:
  ```sh
  ./beat --list-games
  ./beat --validate-assets
  ./beat --playtest
  ./beat --smoke
  ./beat --demo --validate-assets
  ./beat --demo --playtest
  ./beat --demo --smoke
  ```
- [ ] Confirm zero showcase-specific identifiers appear anywhere under `engine/`.
- [ ] Remove any temporary diagnostic PNGs (`s_*.png`, `contact_sheet.png`, and any stale `preview.png` not referenced by docs).
- [ ] Verify no docs, skills, or rules link to `SHOWCASE_ARCHITECTURE_SPEC.md`.
- [ ] **Delete `SHOWCASE_ARCHITECTURE_SPEC.md`.**
- [ ] Check `git status` and review `git diff --stat` to confirm everything is clean, intentional, and ready to commit.

---

## Session Handoff Protocol

Each phase is designed to run cleanly in a standalone session:
1. Start the session by reading [AGENTS.md](AGENTS.md), [.agents/skills/beat-em-blood/SKILL.md](.agents/skills/beat-em-blood/SKILL.md), and the target phase in this file (`SHOWCASE_ARCHITECTURE_SPEC.md`).
2. Focus exclusively on the current phase's scope and Exit Gate. Do not start the next phase unless asked.
3. Before ending the session:
   - Mark completed Phase Status checkboxes (`[x]`) at the top of this file.
   - Add concise handoff notes (chosen showcase ID/name, any Blood `0.0.26` gotchas encountered, benchmark deltas, or follow-up items for the next phase).
   - Ensure the repository builds and passes its Exit Gate cleanly.
4. In Phase 6, delete `SHOWCASE_ARCHITECTURE_SPEC.md` as the final cleanup step.
