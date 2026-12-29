# Making a game with beat-em-blood

Replace PNGs and relaunch to change the art. Edit [content.blood](../content.blood) and rebuild to change the story, palette, moves, fighters, pickups, stages, or bosses. For the full fork workflow, see [docs/BUILD_YOUR_GAME.md](BUILD_YOUR_GAME.md) and [docs/DESIGN_DIRECTION.md](DESIGN_DIRECTION.md).

## Stages and encounters

Set `STAGES` (between `1` and `MAX_STAGES = 8`) and provide a `stage(index)` entry for each stage starting at `0`. Each stage specifies its own `name`, `district`, `sky` and `road` PNG paths, `waves` count (`>= 1`), `intro_title`, `intro_line`, and `clear_line`.

Each wave covers 480 horizontal units. Provide an `encounter(stage_index, wave_index)` entry for every wave below `stage(stage_index).waves`.

- Place feet and drops between `y = 168` (`BACK`) and `y = 248` (`FRONT`), and `x` between `18` and `462`. Each wave section starts at world `x = wave_index * 480`.
- Fill up to four crew slots (`[Spawn; 4]`). Skin `0` is empty. Skins: `1` grunt, `2` heavy, `3` flanker, `4` boss. Set `boss: true` on a boss spawn to enable light-hit armor, Phase 2 escalation below 50% HP, and the wide bottom boss HUD bar. Set `hp > 0` to override default `fighter(skin).hp`.
- Set `has_reinforce: true` and fill `reinforce: [Spawn; 4]` to spawn a second subwave inside the same locked arena once the initial crew is cleared.
- Set `boss_name` and `boss_taunt` to display the boss `WARNING` banner and HUD name on entry.
- Configure up to two optional `drops: [Drop; 2]` per wave (`live: true`, `heal: true` for aid kit or `false` for score coin). Kits stay on the ground while the player has full health.
- Between waves, the next crew appears when the hero walks 55 units into the next section. Between stages, `StageClear` heals the hero by `STAGE_HEAL` and resets camera/position to the next stage.

## Fighters, moves and combat tuning

Use `fighter(skin)` for HP, movement speed, enemy attack strike, and rest ticks. Use `move_data` for attack timing and impact (60 ticks per second).

| Field | Meaning |
| --- | --- |
| `wind`, `active`, `end` | A hit can land from age `wind` through `wind + active - 1`. The fighter recovers at age `end`. |
| `reach`, `depth` | Forward range and lane tolerance, measured between foot anchors. |
| `step`, `force` | Attacker lunge at startup completion and initial target knockback in pixels per tick. |
| `damage`, `stun`, `freeze` | Health lost, target stun ticks and shared hit-stop ticks. |
| `knockdown` | Sends non-KO targets into `Pose.Down` with ground + wake-up invulnerability. |
| `both_sides` | Checks `|dx| <= reach` in both directions (used by `Special`). |
| `next` | Follow-up punch available from age `wind + active + 2` until recovery. |

Genre fairness constants in `content.blood`:
- `MAX_ATTACKERS`: attack-token cap limiting simultaneous active enemy attacks (default `2`).
- `DOWN_TICKS` / `WAKE_INVULN` / `HURT_INVULN`: knockdown duration and brief invulnerability windows (default `34` / `26` / `12`).
- `SPECIAL_COST`: HP cost for pressing `C` (`Special`, clamped so it never self-KOs below 1 HP).
- `BOSS_ARMOR`: number of non-knockdown light hits a boss absorbs without staggering before recovering armor on knockdown wakeup.
- `STAGE_HEAL` / `BOSS_BANNER_TICKS`: inter-stage recovery and boss warning duration.

Jump timing and arc height live in `content.blood` (`TAKEOFF`, `HALF_FLIGHT`, `LANDING`, `JUMP_END`, `JUMP_HEIGHT`, `CLEARANCE`). Pressing punch or kick in mid-air triggers `AirPunch` or `AirKick` (one strike per jump, cancelled on landing).

## Story, UI copy and palette

All game-specific labels (`TITLE`, `DISTRICT`, `INTRO`, `OPENING_LINE_1`, `OPENING_LINE_2`, `ENDING`, `DEFEAT`, `HERO_LABEL`, `PAUSE_HEADER`, `VICTORY_HEADER`, `DEFEAT_HEADER`, `TITLE_FOE_SKIN`) and UI accent hex colors (`UI_CREAM`, `UI_GOLD`, `UI_AQUA`, `UI_RED`, `UI_NAVY`, `UI_BAR_BG`, `UI_WHITE`) live in [content.blood](../content.blood). Keep lines short (<= 40 characters) so they fit comfortably on the 480 × 270 logical canvas.

## Art

Paths are relative to the game directory. Keep exact sheet dimensions, cell layout, straight alpha, and **at least 1–2 px of transparent border padding** around every sprite cell (run `./beat --validate-assets` to verify).

| File under `assets/` | Pixels | Layout |
| --- | --- | --- |
| `fighters.png` | 800 × 432 | Six rows of ten 80 × 72 cells: hero (`0`), grunt (`1`), heavy (`2`), hero jump/special row (`3`), flanker (`4`), boss (`5`). Legacy 800 × 288 and 800 × 216 sheets still load with fallback poses/rows. |
| Stage `sky` (e.g. `harbor.png`, `yard_sky.png`) | 720 × 270 | Distant panorama viewed through a scrolling 480-pixel window. |
| Stage `road` (e.g. `pier.png`, `yard_road.png`) | 480 × 270 | Horizontally repeating street. Leave areas transparent to reveal the panorama. |
| `hud.png` | 128 × 64 | Bitmap font, fill swatch and pickups. |
| `menus.png` | 480 × 1080 | Optional. Stack four 480 × 270 panels vertically: title, pause, victory, defeat. Omit to use generated menus. |
| `story.png` | 480 × `270 * STAGES` | Optional. Stack one 480 × 270 panel per stage (row 0 = opening, row `i` = stage `i` intermission/intro). Omit to use generated cards. |

Draw fighters facing right with the foot anchor at `(36, 67)` in each cell. The engine mirrors them for left-facing poses. Columns `0..9` are: idle, walk A, walk B, wind-up, jab, cross, finisher, kick, hurt, KO/down. On row `3` (hero specials/jumps), columns `0..6` are: takeoff/landing crouch, rise, apex, fall, air punch, air kick, special.

The HUD uses 16 columns of 8 × 10 cells indexed by ASCII code minus 32. Draw each 5 × 7 glyph at offset `(1, 1)`. The supplied font covers uppercase `A–Z`, digits `0–9`, space, and `-+!./:,'?()`. At `y = 52`, place a white 10 × 10 swatch at `x = 0`, a 12 × 10 kit at `x = 16`, and a 12 × 10 coin at `x = 32`.

**Back up custom art before regenerating placeholders.** `blood run beat.art.main` runs [art.blood](../art.blood) and overwrites the six standard sheets (`fighters.png`, `harbor.png`, `pier.png`, `yard_sky.png`, `yard_road.png`, `hud.png`).
