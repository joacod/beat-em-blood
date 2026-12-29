# Making a game with beat-em-blood

Replace PNGs and relaunch to change the art. Edit [content.blood](../content.blood) and rebuild to change the story, moves, fighters, pickups or encounter layout.

## Encounters

Each encounter covers 480 horizontal units. Set `WAVES` to the number of encounters and provide an `encounter(index)` entry for each, starting at zero. Give each one a name, a crew and local positions for the first aid kit and coin.

- Place feet and pickups between y = 168 and y = 248. Each section starts at world x = `index * 480`. For example, x = 100 in the second section is world x = 580.
- Fill up to four crew slots. An empty `Spawn {}` uses skin 0. Skin 1 selects the regular enemy and skin 2 selects the heavy. The hero uses row 0 of the same sheet.
- The next crew appears when the hero walks 55 units into its section. The camera only advances. Put pickups where the player can reach them after the crew appears.
- Tune the kit and coin with `HEAL` and `BONUS`. Kits stay on the ground while the player has full health.

## Fighters and moves

Use `fighter(skin)` for health, movement speed, enemy attacks and rest time. Use `move_data` for attack timing and impact. The simulation runs at 60 ticks per second.

| Field | Meaning |
| --- | --- |
| `wind`, `active`, `end` | A hit can land from age `wind` through `wind + active - 1`. The fighter recovers at age `end`. |
| `reach`, `depth` | Forward range and lane tolerance, measured between foot anchors. |
| `step`, `force` | Attacker lunge at startup completion and initial target knockback in pixels per tick. |
| `damage`, `stun`, `freeze` | Health lost, target stun ticks and shared hit-stop ticks. |
| `next` | Follow-up punch available from age `wind + active + 2` until recovery. |

An attack press stays buffered for up to 12 unfrozen ticks. A swing can hit several enemies, each only once. Keep timing in the move data. [The renderer](../render.blood) selects a pose from the current move and its age.

Jump timing and arc height live in `content.blood` (`TAKEOFF`, `HALF_FLIGHT`, `LANDING`, `JUMP_END`, `JUMP_HEIGHT`, `CLEARANCE`). Pressing punch or kick in mid-air triggers `AirPunch` or `AirKick` (one strike per jump, cancelled on landing).

## Art

Paths are relative to the game directory. Keep the sheet dimensions and cell layout. Coordinates start at the top left. Use straight alpha for transparent PNGs and leave transparent padding around sprites.

| File under `assets/` | Pixels | Layout |
| --- | --- | --- |
| `fighters.png` | 800 × 288 | Four rows of ten 80 × 72 cells: hero, regular enemy, heavy enemy, and an optional fourth row of six hero jump poses. Older 800 × 216 three-row sheets still load using fallback poses. |
| `harbor.png` | 720 × 270 | Distant panorama viewed through a scrolling 480-pixel window. |
| `pier.png` | 480 × 270 | Horizontally repeating street. Leave areas transparent to reveal the panorama. |
| `hud.png` | 128 × 64 | Bitmap font, fill swatch and pickups. |
| `menus.png` | 480 × 1080 | Optional. Stack four 480 × 270 panels vertically in title, pause, victory and defeat order. Include the prompts. Omit the file to use built-in menus. |

Draw fighters facing right with the foot anchor at (36, 67) in each cell. The engine mirrors them for left-facing poses. From left to right the columns are idle, walk A, walk B, wind-up, jab, cross, finisher, kick, hurt and KO. On row 4, the six hero jump columns from left to right are takeoff/landing crouch, rise, apex, fall, air punch and air kick.

The HUD uses 16 columns of 8 × 10 cells indexed by ASCII code minus 32. Draw each 5 × 7 glyph at offset (1, 1). The supplied font covers uppercase A–Z, digits, space and `-+!./`. The default title scale fits ten characters. At y = 52 place a white 10 × 10 swatch at x = 0, a 12 × 10 kit at x = 16 and a 12 × 10 coin at x = 32.

**Back up custom art before regenerating placeholders.** `blood run beat.art.main` runs [art.blood](../art.blood) and overwrites all four standard sheets.
