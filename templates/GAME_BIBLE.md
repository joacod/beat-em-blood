# Game Bible — `<Game Title>`

> Copy this file to `games/<id>/GAME_BIBLE.md` before changing art or code. See [games/nightline/GAME_BIBLE.md](../games/nightline/GAME_BIBLE.md) for a completed reference example. Keep it short (1–2 pages) so both you and coding agents stay aligned. Follow [docs/DESIGN_DIRECTION.md](../docs/DESIGN_DIRECTION.md) unless you record an explicit deviation below.

## 1. Pitch & Core Pillars

- **Game ID / Title (`id` / `title`):**
- **One-sentence pitch:**
- **Tone / references:**
- **Three core pillars:**
  1.
  2.
  3.

## 2. Art Direction & Palette

- **Setting mood (day / dusk / night / indoor):**
- **Sprite style notes:** (`fighters.png` `800×432`, anchor `(36, 67)`, 1–2 px transparent border padding; optional row-3 hero extra frames `7..9` with `extra_hero_frames: true`)
- **UI palette (`Palette` in `games/<id>/content.blood`):**
  - `cream`: `0x`
  - `gold`: `0x`
  - `aqua`: `0x`
  - `red`: `0x`
  - `navy`: `0x`
  - `bar_bg`: `0x`
  - `white`: `0x`

## 3. Story Beats & Dialog Beats (keep each line <= 40 characters, uppercase ASCII)

- **District (`district`):**
- **Title tagline (`intro`):**
- **Opening card fallback (`opening_line_1` / `opening_line_2`):**
  - Line 1:
  - Line 2:
- **Ending line (`ending`):**
- **Defeat line (`defeat`):**
- **Headers:** `hero_label`, `pause_header`, `victory_header`, `defeat_header`, `title_foe_skin`

### Dialog Beats (`dialog: fn(move DialogTrigger) -> DialogScene`)

| Trigger | Panel | Beat | Speaker | Portrait | Line 1 (`<= 40` chars) | Line 2 (`<= 40` chars) |
| --- | --- | --- | --- | --- | --- | --- |
| `.Opening` | `0` | `0` | | | | |
| `.PreBoss { stage: 0, wave: 2 }` | `-1` | `0` | | | | |
| `.StageClear { stage: 0 }` | `1` | `0` | | | | |
| `.Ending` | `1` | `0` | | | | |

### `portraits.png` Roster Mapping (`288×48`, 6 cells of `48×48`, `>= 1 px` border padding)

| Cell | Character / Expression | Visual Notes |
| --- | --- | --- |
| `0` | | |
| `1` | | |
| `2` | | |
| `3` | | |
| `4` | | |
| `5` | | |

## 4. Hero & Enemy Roster

For [optional playable allies](../docs/CONTENT.md#playable-heroes), list each name, first available stage index, two-row sheet and portrait. Decide whether to offer a switch on every stage or only when someone joins. All playable heroes share skin `0` in combat.

| Role | Skin | Name / Visual silhouette | HP / Speed | Signature move |
| --- | --- | --- | --- | --- |
| Hero | `0` | | | Jab/Cross/Finish, Kick, Air, Special |
| Grunt | `1` | | | |
| Heavy | `2` | | | |
| Flanker | `3` | | | |
| Stage 1 Boss | `4` | | | |
| Final Boss | `4` | | | |

## 5. Stage Plan

### Stage 1 — Vertical Slice (`index 0`)
- **Stage name / district:**
- **Backdrop (`sky` / `road`):**
- **Intro title / line:**
- **Clear line:**
- **Wave 0:** arena name, crew, pickups
- **Wave 1:** arena name, crew, optional `reinforce`, pickups
- **Wave 2 (Boss):** arena name, boss name + taunt, escort, pickups

### Stage 2+ (`index 1..N`, up to `MAX_STAGES = 8`)
- Repeat the Stage 1 outline for each additional stage.

## 6. Optional Custom Art Panels & Safe Zones

- [ ] `games/<id>/assets/menus.png` (`480 × 1080` — Title, Pause, Victory, Defeat background panels with layered live UI safe zones):
  - Title (row `0`, `y = 0..270`): keep lower-center `x = 130..350, y = 148..232` clear for menu list; bottom strip `y = 240..264` clear for hint bar.
  - Pause (row `1`, `y = 270..540`): keep center card `x = 96..384, y = 74..206` clear for live pause box.
  - Victory (row `2`, `y = 540..810`): keep center/lower card `x = 96..384, y = 96..210` clear for live score & end menu.
  - Defeat (row `3`, `y = 810..1080`): keep center/lower card `x = 96..384, y = 96..210` clear for live score & end menu.
- [ ] `games/<id>/assets/story.png` (`480 × 270 * stages` — keep bottom band `y = 186..254` calm/dark behind dialog boxes)
- [ ] `games/<id>/assets/portraits.png` (`288 × 48` — 6 cells of `48 × 48`, `>= 1 px` transparent border padding)

## 7. Scope Cuts

List features explicitly **out of scope** for this fork (e.g., multiplayer, weapons, grabs, shops):
-

## Engine Deviations

*(Leave empty if keeping all defaults from [docs/DESIGN_DIRECTION.md](../docs/DESIGN_DIRECTION.md). Otherwise log every intentional rule change, why it is needed, and which engine/test files change.)*
- None.
