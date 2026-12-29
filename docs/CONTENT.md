# Making a game with beat-em-blood

Replace PNGs and relaunch to change the art. Edit `games/<id>/content.blood` and rebuild to change the story, dialogs, palette, moves, fighters, pickups, stages, or bosses. **Breakwater** (`games/breakwater/`) is the default raw engine demo; **Nightline** (`games/nightline/`, `./beat --demo`) is the full-featured reference showcase. For the full fork workflow, see [docs/BUILD_YOUR_GAME.md](BUILD_YOUR_GAME.md) and [docs/DESIGN_DIRECTION.md](DESIGN_DIRECTION.md).

## `Game` cartridge contract

Each game exports `pub fn game() -> beat.engine.Game` (defined in [engine/spec.blood](../engine/spec.blood)) and calls `.bake()` to cache its move and fighter tables for zero-allocation hot paths:

| Field | Type | Purpose |
| --- | --- | --- |
| `id`, `title` | `str` | CLI `--game <id>` identifier and window/title header. |
| `copy` | `CopyText` | UI strings: `district`, `intro`, `opening_line_1`, `opening_line_2`, `ending`, `defeat`, `hero_label`, `pause_header`, `victory_header`, `defeat_header`, `title_foe_skin` (default `2`). |
| `palette` | `Palette` | Hex accent colors: `cream`, `gold`, `aqua`, `red`, `navy`, `bar_bg`, `white`. |
| `rules` | `Rules` | Timing, jump, aggro, armor, Special, pickup, and recovery tuning (defaults below). |
| `assets` | `AssetPaths` | `cast`, `ui_sheet`, optional `walk`, `menus`, `story`, `portraits` (empty string disables), and `extra_hero_frames: bool`. |
| `allies` | `Vec<Hero>` | Up to three additional playable heroes. Defaults to `[]` for a solo story. |
| `reselect_each_stage` | `bool` | Offer a choice at every stage with multiple heroes. Defaults to `false` for starts and new unlocks only. |
| `stages` | `i32` | Stage count between `1` and `MAX_STAGES = 8`. |
| `move_data` | `fn(Strike) -> Move` | Frame data and reach per strike. |
| `fighter` | `fn(i32) -> Fighter` | HP, speed, attack strike, and rest ticks per skin (`0..4`). |
| `stage` | `fn(i32) -> Stage` | Stage name, district, `sky`/`road` paths, wave count, intro/clear text. |
| `encounter` | `fn(i32, i32) -> Encounter` | Per-wave crew, optional `reinforce` subwave, boss metadata, drops. |
| `dialog` | `fn(move DialogTrigger) -> DialogScene` | Optional portrait dialog beats; pass `beat.engine.no_dialog` to disable. |

Keep visible text uppercase ASCII (`32..95`) to match `hud.png`, and keep lines `<= 40` characters so they fit comfortably on the `480 × 270` logical canvas.

## Playable heroes

The lead always uses `copy.hero_label` and the hero rows of `fighters.png`. Omit `allies` for a single-hero story. For two to four playable characters, add one to three entries to `Game`. [Breakwater](../games/breakwater/content.blood) starts with Reef and Piper, then Rivet joins at the Freight Yard. [Nightline](../games/nightline/content.blood) offers all three couriers from the start and enables `reselect_each_stage` for a handoff at the rooftop.

```blood
allies: [
    beat.engine.Hero { name: "PIPER", sheet: "games/breakwater/assets/piper.png", extra_frames: true },
    beat.engine.Hero { name: "RIVET", sheet: "games/breakwater/assets/rivet.png", extra_frames: true, unlock_stage: 1 }
],
```

- `unlock_stage` is the first playable stage index, starting at `0`. Omit it for a starter. Give every ally a later index to begin with only the lead. Each ally remains available from that stage onward. Stage Select uses the destination stage. Play Again returns to the starting roster. There is no saved unlock state.
- Selection appears before the opening and after a stage-clear card or dialog when the roster expands. The engine skips it if only the lead is available. Use Left/Right to cycle through available heroes and Enter/Z to confirm. Esc goes back, or keeps the current fighter between stages. Restart Stage keeps the chosen hero.
- Keep names, including `hero_label`, to 1–9 uppercase HUD characters. Slot `0` is the lead and slots `1..3` follow list order. Every choice uses fighter `0` for HP, speed, moves, hit timing, reach, and depth. Switching preserves the score and applies the usual stage heal once.
- Each ally needs an **800 × 144** PNG. Copy the layout of rows `0` and `3` of the main sheet into rows `0` and `1` respectively. Supply original art for every pose using the same foot anchor and transparent padding. Set `extra_frames: true` only when the last three cells contain alternate idle, victory, and ready poses.
- For a speaking player, use `DialogBeat { hero: true, portrait: 0, line1: "LET'S GO!" }`. The selected name replaces the speaker. The lead uses the beat's portrait and each ally uses its own `Hero.portrait` index (`-1` by default for no portrait). Other beats keep their authored speakers.
- Allies inherit `Game.dialog` unless you supply a complete script with the same signature, such as `dialog: .Some(juno_dialog)` on `Hero`. An empty scene in that script uses the usual empty-scene behavior. Nightline shares each radio call and gives the active courier a distinct reply. The crew appears together in panel 0, so the same art works for all three. The outgoing courier speaks through the stage-clear scene before any switch.

To check a specific reply, run `./beat --demo --snapshot --scene dialog --hero 1 --beat 1 --out juno.png`. Both indices start at zero. Try `--scene intermission --stage 0`, `--scene boss_intro --stage 1 --wave 2` or `--scene ending --stage 1` for later exchanges.

Preview with `./beat --snapshot --scene heroes --stage 1 --hero 2 --out select.png`, or use `--scene play` to check the HUD. A locked or unavailable snapshot choice falls back to the lead. Inspect the entire ally sheet with `./beat --contact-sheet --hero 2 --out rivet.png`. To regenerate only Breakwater's two ally sheets, run `blood --frozen run beat.art.main -- --allies`. Back up custom versions of `piper.png` and `rivet.png` first.

## Stages and encounters

Set `stages` (between `1` and `MAX_STAGES = 8`) and return a `stage(index)` entry for each stage starting at `0`. Each `Stage` specifies `name`, `district`, `sky` and `road` PNG paths (relative to the repository root), `waves` count (`>= 1`), `intro_title`, `intro_line`, and `clear_line`.

Each wave covers 480 horizontal units. Return an `encounter(stage_index, wave_index)` entry for every wave below `stage(stage_index).waves`.

- Place feet and drops between `y = 168` (`BACK`) and `y = 248` (`FRONT`), and `x` between `18` and `462`. Each wave section starts at world `x = wave_index * 480`.
- Fill up to four crew slots (`[Spawn; 4]`). Skin `0` is empty. Skins: `1` grunt, `2` heavy, `3` flanker, `4` boss. Set `boss: true` on a boss spawn to enable light-hit armor, Phase 2 escalation below 50% HP, and the wide bottom boss HUD bar. Set `hp > 0` to override default `fighter(skin).hp`.
- Set `has_reinforce: true` and fill `reinforce: [Spawn; 4]` to spawn a second subwave inside the same locked arena once the initial crew is cleared.
- Set `boss_name` and `boss_taunt` to display the boss `WARNING` banner and HUD name on entry.
- Configure up to two optional `drops: [Drop; 2]` per wave (`live: true`, `heal: true` for heal pickup or `false` for score pickup). Heal pickups stay on the ground while the player has full health.
- Between waves, the next crew appears when the hero walks 55 units into the next section. Between stages, transitioning out of `StageClear` / `.StageClear` dialog heals the hero by `rules.stage_heal` and resets camera/position to the next stage.

## Fighters, moves and combat tuning

Use `fighter(skin)` for HP, movement speed, enemy attack strike, and rest ticks. Use `move_data(strike)` for attack timing and impact (60 ticks per second).

| Field | Meaning |
| --- | --- |
| `wind`, `active`, `end` | A hit can land from age `wind` through `wind + active - 1`. The fighter recovers at age `end`. |
| `reach`, `depth` | Forward range and lane tolerance, measured between foot anchors. |
| `step`, `force` | Attacker lunge at startup completion and initial target knockback in pixels per tick. |
| `damage`, `stun`, `freeze` | Health lost, target stun ticks and shared hit-stop ticks. |
| `knockdown` | Sends non-KO targets into `Pose.Down` with ground + wake-up invulnerability. |
| `both_sides` | Checks `|dx| <= reach` in both directions (used by `Special`). |
| `next` | Follow-up punch available from age `wind + active + 2` until recovery. |

`Rules` defaults in [engine/spec.blood](../engine/spec.blood) (override any field in your game cartridge):

| Field | Default | Meaning |
| --- | --- | --- |
| `takeoff`, `half_flight`, `jump_end_pad` | `2`, `16`, `3` | Jump arc timing (`Rules.landing()` = `takeoff + 2 * half_flight`, `Rules.jump_end()` = `landing + jump_end_pad`). |
| `jump_height`, `clearance` | `44`, `32` | Peak jump elevation and hit-avoidance clearance. |
| `max_attackers` | `2` | Attack-token cap limiting simultaneous active enemy attacks. |
| `down_ticks`, `wake_invuln`, `hurt_invuln` | `34`, `26`, `12` | Knockdown duration and invulnerability windows. |
| `special_cost` | `10` | HP cost for `Special` (clamped so it never self-KOs below 1 HP). |
| `boss_armor` | `2` | Non-knockdown light hits a boss absorbs before staggering (restored on knockdown wakeup). |
| `stage_heal`, `boss_banner_ticks` | `40`, `90` | Inter-stage recovery and boss `WARNING` banner duration. |
| `heal`, `bonus` | `30`, `500` | Pickup heal amount and bonus score value. |

Pressing punch or kick in mid-air triggers `AirPunch` or `AirKick` (one strike per jump, cancelled on landing).

## Portrait dialogs (`DialogScene`)

Wire `dialog: fn(move DialogTrigger) -> DialogScene` on `Game` (or use `beat.engine.no_dialog`). Triggers:

- `.Opening` (after pressing `START GAME` on `Title`)
- `.PreBoss { stage, wave }` (once upon entering a wave with non-empty `boss_name`)
- `.StageClear { stage }` (after clearing a non-final stage)
- `.Ending` (after clearing the final stage, before `Won`)

Each `DialogScene` holds `count: i32`, optional `panel: i32` (row into `story.png`, or `-1` for live gameplay / dark backdrop), and `beats: [DialogBeat; 4]`. Each `DialogBeat` has `speaker`, `portrait` (`0..5` into `portraits.png`, or `-1`), `line1`, and `line2` (`<= 40` chars each). During `Mode.Dialog`, `Enter`/`Z` advances to the next beat and `Esc` skips the entire sequence. Empty scenes (`count == 0`) fall back cleanly to generated cards (`Opening` / `StageClear`) or skip straight into `Play` / `Won`.

## Art

Paths in `AssetPaths` and `Stage` are relative to the repository root (for example, `games/nightline/assets/...`). Keep exact sheet dimensions, cell layout, straight alpha, and **at least 1–2 px of transparent border padding** around every sprite and portrait cell (run `./beat --game <id> --validate-assets` to verify).

| File under `games/<id>/assets/` | Pixels | Layout |
| --- | --- | --- |
| `fighters.png` | 800 × 432 | Six rows of ten 80 × 72 cells: hero (`0`), grunt (`1`), heavy (`2`), hero jump/special/extra row (`3`), flanker (`4`), boss (`5`). Legacy 800 × 288 and 800 × 216 sheets still load with fallback poses/rows. |
| `walk.png` | 800 × `144 * (5 + allies.len())` | Optional. Two rows per fighter in skin order (lead, grunt, heavy, flanker, boss), followed by allies in list order. |
| Stage `sky` | 720 × 270 | Distant panorama viewed through a scrolling 480-pixel window. |
| Stage `road` | 480 × 270 | Horizontally repeating street. Leave areas transparent to reveal the panorama. |
| `hud.png` | 128 × 64 | Bitmap font, fill swatch and pickups. |
| `menus.png` | 480 × 1080 | Optional. Stack four 480 × 270 background panels vertically: title, pause, victory, defeat. Live menus draw on top (see safe zones below). |
| `story.png` | 480 × `270 * stages` | Optional. Stack one 480 × 270 panel per stage (row 0 = opening, row `i` = stage `i` intermission/intro). |
| `portraits.png` | 288 × 48 | Optional. Six 48 × 48 portrait cells (`0..5`), each with `>= 1 px` transparent border padding. Omit or leave `AssetPaths.portraits = ""` to disable. |

Draw fighters facing right with the foot anchor at `(36, 67)` in each cell. The engine mirrors them for left-facing poses. Columns `0..9` are: idle, walk A, walk B, wind-up, jab, cross, finisher, kick, hurt, KO/down. On row `3` (hero specials/jumps), columns `0..6` are: takeoff/landing crouch, rise, apex, fall, air punch, air kick, special. When `AssetPaths.extra_hero_frames` is `true`, columns `7..9` provide optional extra hero poses: idle alt (`7`), victory pose (`8`), and title ready stance (`9`); otherwise they fall back cleanly to standard idle (`0`).

Set `AssetPaths.walk` to use a 20-frame walk cycle with the same cells and anchors. Each row covers one step. Move the planted foot back three pixels per frame and switch feet at frames 0 and 10. The cycle repeats after 60 pixels of travel. Leave the path empty to use the original walk A/B poses. To rebuild only Nightline’s `walk.png` from its cast and ally sheets, run `blood --frozen run beat.nightline_art.main`. The joint positions in [walk.blood](../games/nightline/walk.blood) match the current artwork.

The HUD uses 16 columns of 8 × 10 cells indexed by ASCII code minus 32. Draw each 5 × 7 glyph at offset `(1, 1)`. The supplied font covers uppercase `A–Z`, digits `0–9`, space, and `-+!./:,'?()`. At `y = 52`, place a white 10 × 10 swatch at `x = 0`, a 12 × 10 heal pickup at `x = 16`, and a 12 × 10 bonus pickup at `x = 32`.

### Layered `menus.png` & `story.png` safe zones

Because interactive menus, cursors, controls overlays, and live scores draw on top of `menus.png`, keep these zones low-clutter:

- **Title (row `0`, `y = 0..270`):** lower-center `x = 130..350, y = 148..232` clear for the menu list; bottom strip `y = 240..264` clear for the hint bar.
- **Pause (row `1`, `y = 270..540`):** center card `x = 96..384, y = 74..206` clear for the live pause box (`x = 116..364, y = 110..202`).
- **Victory (row `2`, `y = 540..810`):** center/lower card `x = 96..384, y = 96..210` clear for live score and end menu (`x = 110..370, y = 122..206`).
- **Defeat (row `3`, `y = 810..1080`):** center/lower card `x = 96..384, y = 96..210` clear for live score and end menu (`x = 110..370, y = 122..206`).
- **`story.png` panels behind `Mode.Dialog`:** keep the bottom band `y = 186..254` dark/calm behind the dialog box.

## Adding a new game pack

1. Create `games/<id>/content.blood` (`namespace beat.games.<id>`) exporting `pub fn game() -> beat.engine.Game`, plus `games/<id>/GAME_BIBLE.md` and `games/<id>/assets/`.
2. Register `<id>` in `select_game` and `--list-games` inside [main.blood](../main.blood).
3. Add a zero-alloc `complete_game_run` test in [games_tests.blood](../games_tests.blood).
4. Verify with `./beat --game <id> --validate-assets`, `--playtest`, and `--smoke`.

**Back up custom Breakwater art before regenerating placeholders.** `blood run beat.art.main` runs [games/breakwater/art.blood](../games/breakwater/art.blood) and overwrites only the six standard placeholder sheets under `games/breakwater/assets/` (`fighters.png`, `harbor.png`, `pier.png`, `yard_sky.png`, `yard_road.png`, `hud.png`). It does not touch `games/nightline/assets/` or other game packs.
