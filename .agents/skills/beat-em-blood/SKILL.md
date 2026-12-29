---
name: beat-em-blood
description: Build or reskin a game with beat-em-blood, or change Breakwater combat, encounters, input, animation, Metal rendering or simulation performance. Use for engine and game work in this repository.
---

# Beat Em Blood

Start with the relevant path below. All source paths are relative to the repository root. Follow [AGENTS.md](../../../AGENTS.md) for the pinned Blood workflow and finish checks.

## Make a game or fork

Follow [docs/BUILD_YOUR_GAME.md](../../../docs/BUILD_YOUR_GAME.md) and [docs/DESIGN_DIRECTION.md](../../../docs/DESIGN_DIRECTION.md):
1. Copy `templates/GAME_BIBLE.md` to `GAME_BIBLE.md` and lock scope, palette, roster, story beats, and stage plan.
2. Build and polish Stage 1 as a runnable vertical slice using PNG replacements and edits to `content.blood`.
3. Pass the Vertical Slice Exit Gate before adding Stages 2..N.

**Genre guardrails:** Preserve the opinionated defaults in [docs/DESIGN_DIRECTION.md](../../../docs/DESIGN_DIRECTION.md) (belt plane, 60 Hz zero-alloc sim, attack tokens, telegraphed wind-ups, player-first interruption, knockdown/wake-up i-frames, flow-first story cards). Only deviate when explicitly requested; log every deviation under `## Engine Deviations` in `GAME_BIBLE.md` and update `docs/ARCHITECTURE.md` and tests.

## Change fights, stages or input

Read [docs/CONTENT.md](../../../docs/CONTENT.md) for the `Stage`/`Encounter` contract, sheet layout, and tuning constants.

- **Stages & encounters.** Keep `STAGES <= MAX_STAGES`. Match `stage(i)` and `encounter(i, w)` for every wave below `stage(i).waves`. Check `crew`, optional `reinforce` subwave, `boss_name`/`boss_taunt`, and `drops` coordinates against `[18, WIDTH - 18]` and `[BACK, FRONT]`.
- **Combat.** Trace `move_data` through `control`, `pursue`, `connects`, and `damage` in `combat.blood`. Preserve attack-token capping (`MAX_ATTACKERS`), off-screen mercy, knockdown + wake-up i-frames, boss armor/Phase 2, and `Special` HP clamping (`>= 1` HP). Test boundaries and zero-alloc `complete_run` in `combat_tests.blood` and `game_tests.blood`.
- **Crowd size.** Enemy indices identify victims in a bit mask and influence AI spacing. Sort draw indices by foot depth while keeping simulation slots stable.
- **Input and flow.** Trace host events through `route` and `key` in `main.blood`, then `toggle`/`step` in `game.blood`. `Mode` flows `Title` → `Story` → `Play` → (`StageClear` → `Play`) → `Won`/`Lost`. Check both the title and pause prompts if controls change.

## Change rendering, assets or inspect visually

Preserve foot anchors `(36, 67)`, transparent cell border padding (1–2 px), mirrored UVs, and clipping. Keep loading and texture uploads outside `Screen.draw` and release newly owned textures in `Screen.close`. Protect custom PNGs from `beat.art.main`.

- `./beat --validate-assets` checks PNG dimensions, cell border alpha padding, and spawn/drop bounds across all stages.
- `./beat --contact-sheet --out contact.png` renders a diagnostic grid with `(36, 67)` anchors and attack reach bars for visual audit via `read_file`.
- `./beat --playtest` clears all stages headlessly with a deterministic bot and prints per-stage timing and HP.
- `./beat --snapshot --scene <title|story|play|pause|stage_clear|won|lost> --stage N --wave W --out out.png` captures any screen via headless Metal readback.
- `./beat --smoke` posts a short scripted input sequence in a focused native window.

## Check timing and performance

Keep elapsed time at the host boundary. Preserve `@budget(max_heap_allocs: 0, max_buffer_copies: 0)` for `complete_run` and warmed `Screen.draw`. Keep runtime HUD string interpolations short (`<= 23` bytes) so they stay inline. For simulation changes, compare `blood bench -k fight --samples 7` before and after on the same machine.
