---
name: beat-em-blood
description: Build or reskin games with beat-em-blood (Breakwater, Nightline, or custom game packs), or change engine combat, encounters, menus, dialogs, VFX, input, animation, Metal rendering or simulation performance. Use for engine and game work in this repository.
---

# Beat Em Blood

Start with the relevant path below. All source paths are relative to the repository root. Follow [AGENTS.md](../../../AGENTS.md) for the pinned Blood workflow and finish checks.

## Make a game or fork

Study `games/nightline/` (`games/nightline/GAME_BIBLE.md`, `games/nightline/content.blood`, `games/nightline/assets/`) as the worked reference showcase alongside [templates/GAME_BIBLE.md](../../../templates/GAME_BIBLE.md), [docs/BUILD_YOUR_GAME.md](../../../docs/BUILD_YOUR_GAME.md), and [docs/DESIGN_DIRECTION.md](../../../docs/DESIGN_DIRECTION.md):
1. Copy `templates/GAME_BIBLE.md` (or the entire `games/nightline/` / `games/breakwater/` folder) under `games/<id>/`, lock scope, palette, roster, dialog beats, safe zones, and stage plan.
2. Rename the namespace to `beat.games.<id>`, register `<id>` in `main.blood` (`select_game` and `--list-games`), and add a zero-alloc test in `games_tests.blood`.
3. Build and polish Stage 1 as a runnable vertical slice using PNG replacements and edits to `games/<id>/content.blood`.
4. Pass the Vertical Slice Exit Gate before adding Stages 2..N.

**Genre guardrails:** Preserve the opinionated defaults in [docs/DESIGN_DIRECTION.md](../../../docs/DESIGN_DIRECTION.md) (belt plane, 60 Hz zero-alloc sim, attack tokens, telegraphed wind-ups, player-first interruption, knockdown/wake-up i-frames, flow-first skippable portrait dialogs, frictionless interactive menus). Only deviate when explicitly requested; log every deviation under `## Engine Deviations` in `GAME_BIBLE.md` and update `docs/ARCHITECTURE.md` and tests.

## Change fights, stages or input

Read [docs/CONTENT.md](../../../docs/CONTENT.md) for the `Game` cartridge contract (`engine/spec.blood`), `Stage`/`Encounter`/`DialogScene` schemas, sheet layout, and tuning constants. Keep `engine/` completely free of `beat.games.*` references.

- **Cartridge & data.** Define `CopyText`, `Palette`, `Rules`, `AssetPaths`, `move_data`, `fighter`, `stage`, `encounter`, and `dialog: fn(move DialogTrigger) -> DialogScene` in `games/<id>/content.blood` and call `.bake()` so `move_info` / `fighter_info` use cached arrays.
- **Stages & encounters.** Keep `g.stages <= MAX_STAGES`. Match `stage(i)` and `encounter(i, w)` for every wave below `stage(i).waves`. Check `crew`, optional `reinforce` subwave, `boss_name`/`boss_taunt`, and `drops` coordinates against `[18, WIDTH - 18]` and `[BACK, FRONT]`.
- **Combat & VFX.** Trace `move_info` / `fighter_info` through `control`, `pursue`, `connects`, and `damage` in `engine/combat.blood`. Preserve attack-token capping (`g.rules.max_attackers`), off-screen mercy, knockdown + wake-up i-frames, boss armor/Phase 2, `Special` HP clamping (`>= 1` HP), the fixed `[Vfx; 8]` ring buffer (`emit_vfx`, `VfxKind`: `Spark`/`Dust`/`Thud`), and `Actor.flash`. Test boundaries and zero-alloc `complete_run` / `complete_game_run` in `engine/combat_tests.blood`, `engine/game_tests.blood`, and `games_tests.blood`.
- **Crowd size.** Enemy indices identify victims in a bit mask and influence AI spacing. Sort draw indices by foot depth while keeping simulation slots stable.
- **Input and flow.** Trace host events through `route` and `key` in `main.blood`, then `menu_input`/`toggle`/`step` in `engine/game.blood`. `Mode` flows `Title` → `Story`/`Dialog` → `Play` → (`Dialog`/`StageClear` → `Play`) → (`Dialog` →) `Won`/`Lost`, plus `Pause`, `MenuSub` (`None`, `StageSelect`, `Controls`), and `quit_requested`. Check title, pause, and dialog prompts if controls change.

## Change rendering, assets or inspect visually

Edit `engine/render.blood` and `engine/inspect.blood`. Preserve foot anchors `(36, 67)`, transparent cell border padding (1–2 px), mirrored UVs, and clipping. Keep loading and texture uploads outside `Screen.draw` and release newly owned textures in `Screen.close`. Optional assets: layered `menus.png` (`480×1080`, live menus drawn on top), `story.png` (`480 × 270 * stages`), `portraits.png` (`288×48`, 6 cells of `48×48`, `>= 1 px` transparent border padding), and optional hero row-3 extra cells `7..9` (`AssetPaths.extra_hero_frames`, `IdleArt`). **`beat.art.main` writes strictly to `games/breakwater/assets/`.**

Use `--demo` (Nightline) or `--game <id>` with any inspection flag (`./beat` defaults to `breakwater`):
- `./beat --list-games` prints registered game IDs and titles.
- `./beat --validate-assets` checks PNG dimensions, cell border alpha padding (cast and `portraits.png`), and spawn/drop bounds across all stages.
- `./beat --contact-sheet --out contact.png` renders a diagnostic grid with `(36, 67)` anchors and attack reach bars for visual audit via `read_file`.
- `./beat --playtest` clears all stages headlessly with a deterministic bot and prints per-stage timing and HP.
- `./beat --snapshot --scene <title|story|dialog|boss_intro|play|pause|stage_clear|won|lost> --stage N --wave W --out out.png` captures any screen via headless Metal readback.
- `./beat --smoke` posts a short scripted input sequence in a focused native window.

## Check timing and performance

Keep elapsed time at the host boundary. Preserve `@budget(max_heap_allocs: 0, max_buffer_copies: 0)` for `complete_run` / `complete_game_run` and warmed `Screen.draw`. Keep runtime HUD string interpolations short (`<= 23` bytes) so they stay inline. For simulation changes, compare `blood bench -k fight --samples 7` (`engine/bench.blood`) before and after on the same machine.
