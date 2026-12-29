# Game Bible — `<Game Title>`

> Copy this file to `GAME_BIBLE.md` at your fork's root before changing art or code. Keep it short (1–2 pages) so both you and coding agents stay aligned. Follow [docs/DESIGN_DIRECTION.md](docs/DESIGN_DIRECTION.md) unless you record an explicit deviation below.

## 1. Pitch & Core Pillars

- **One-sentence pitch:**
- **Tone / references:**
- **Three core pillars:**
  1.
  2.
  3.

## 2. Art Direction & Palette

- **Setting mood (day / dusk / night / indoor):**
- **Sprite style notes:** (must match `assets/fighters.png` anchor `(36, 67)` and 1–2 px transparent border padding)
- **UI palette (`content.blood`):**
  - `UI_CREAM`: `0x`
  - `UI_GOLD`: `0x`
  - `UI_AQUA`: `0x`
  - `UI_RED`: `0x`
  - `UI_NAVY`: `0x`
  - `UI_BAR_BG`: `0x`
  - `UI_WHITE`: `0x`

## 3. Story Beats (keep each line <= 40 characters)

- **Title tagline (`INTRO`):**
- **Opening beat (`OPENING_LINE_1` / `OPENING_LINE_2`):**
  - Line 1:
  - Line 2:
- **Ending line (`ENDING`):**
- **Defeat line (`DEFEAT`):**

## 4. Hero & Enemy Roster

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

## 6. Optional Custom Art Panels

- [ ] `assets/menus.png` (480 × 1080 — Title, Pause, Victory, Defeat)
- [ ] `assets/story.png` (480 × `270 * STAGES` — Opening + Intermission panels)

## 7. Scope Cuts

List features explicitly **out of scope** for this fork (e.g., multiplayer, weapons, grabs, shops):
-

## Engine Deviations

*(Leave empty if keeping all defaults from [docs/DESIGN_DIRECTION.md](docs/DESIGN_DIRECTION.md). Otherwise log every intentional rule change, why it is needed, and which engine/test files change.)*
- None.
