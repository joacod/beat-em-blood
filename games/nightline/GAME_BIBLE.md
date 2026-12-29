# Game Bible — `NIGHTLINE`

> **Reference Showcase Template:** You (and coding agents) can copy the entire `games/nightline/` directory as a starting point for a new game pack. Rename the namespace to `beat.games.<your_id>`, update this bible alongside `content.blood` and `assets/`, and register the game in `main.blood`. Follow [docs/DESIGN_DIRECTION.md](../../docs/DESIGN_DIRECTION.md) unless you record an explicit deviation below.

## 1. Pitch & Core Pillars

- **One-sentence pitch:** Midnight neon cyber-street brawler where couriers **Kai, Juno and Dex** battle the Static Syndicate from a blacked-out subway line up to a rooftop arcade strip to reboot the city's underground grid.
- **Tone / references:** Electric midnight arcade (*Streets of Rage 2/4*, *River City Girls*) — crisp high-contrast neon against deep indigo night, sharply contrasting Breakwater's dusk harbor.
- **Three core pillars:**
  1. **High-contrast midnight neon readability:** Fighters, telegraphs, and pickups pop immediately against deep indigo environments.
  2. **Snappy combo rhythm & crowd-control spacing:** Tighter attack recovery and slightly lower Special cost reward aggressive but fair belt-lane footwork.
  3. **Flow-first skippable portrait banter:** Punchy two-beat radio and boss exchanges build world flavor while `ESC` skips instantly to preserve arcade pace.

## 2. Art Direction & Palette

- **Setting mood:** Midnight indoor subway platform (Stage 1) transitioning to a rain-slick neon rooftop arcade strip (Stage 2).
- **Sprite style notes:** `800×432` sheet (`6` rows × `10` cells of `80×72`), foot anchor `(36, 67)`, `>= 1–2 px` transparent border padding in every cell. Row `3` holds hero jump, air strikes, and Special (`0..6`) plus optional extra hero pose frames in cells `7` (idle alt), `8` (victory pose), and `9` (title ready stance).
- **UI palette (`games/nightline/content.blood`):**
  - `cream`: `0xf3e8ff` (cool lavender-white UI text)
  - `gold`: `0xffe14d` (arcade yellow-gold score, combos, selection, Phase 2)
  - `aqua`: `0x22f2ff` (electric cyan HP bar & borders)
  - `red`: `0xff2a85` (hot neon magenta enemy/boss bars & warnings)
  - `navy`: `0x090717` (deep midnight indigo panels & shadows)
  - `bar_bg`: `0x1e1336` (dark violet bar trough & active row fill)
  - `white`: `0xffffff` (pure white dialog text & spark core)

## 3. Story Beats & Dialog Beats

All visible text uses uppercase ASCII (`32..95`) to match the `hud.png` bitmap font. Every dialog and story line is `<= 40` characters.

- **District (`district`):** `L I N E   0 9`
- **Title tagline (`intro`):** `REBOOT THE GRID BEFORE MIDNIGHT`
- **Opening card fallback (`opening_line_1` / `opening_line_2`):**
  - Line 1: `STATIC SYNDICATE CUT THE LINE 9 POWER.`
  - Line 2: `BRAWL TO NEON ARCADE AND TRIP THE GRID.`
- **Ending line (`ending`):** `THE MIDNIGHT GRID IS BACK ONLINE`
- **Defeat line (`defeat`):** `STATIC HOLDS THE NIGHTLINE`
- **HUD & menu headers:** `hero_label: "KAI"`, `pause_header: "PAUSED"`, `victory_header: "GRID RESTORED"`, `defeat_header: "SIGNAL LOST"`, `title_foe_skin: 2`

### Dialog Beats (`games/nightline/content.blood`)

Choose who takes point before the opening and again after the subway. The current courier finishes the regroup exchange before the player can switch. Each scene plays the first line pair and only the selected courier's reply. Panel 0 shows the crew, panel 1 shows the rooftop for regroup and ending, and the boss calls play over the live fight.

| Scene | Speaker (portrait) | First line | Second line |
| --- | --- | --- | --- |
| Opening | MIRA (2) | STATIC CUT POWER TO LINE 9! | THEY'RE WIPING THE ARCADE SERVERS! |
| | KAI (0) | NOT ON MY SHIFT. I'LL TAKE POINT. | MIRA, TALK ME THROUGH TO THE ROOF. |
| | JUNO (1) | MY HIGH SCORE IS ON THAT SERVER! | I'VE GOT THE LEAD. KEEP UP! |
| | DEX (5) | I'LL CLEAR THE PLATFORM. | YOU TWO GET THOSE PEOPLE OUT. |
| Volt | CONDUCTOR VOLT (3) | NO TICKET, NO PASSAGE, COURIER. | KILOWATT OWNS EVERY TRACK TONIGHT. |
| | KAI (0) | GOOD THING I WALKED DOWN HERE. | STEP OFF THE PLATFORM, VOLT! |
| | JUNO (1) | CHECK THE REPLAY, VOLT. | I JUMPED THE TURNSTILE. |
| | DEX (5) | THAT TRAIN'S FULL OF PEOPLE. | OPEN THE DOORS, VOLT. |
| Regroup | MIRA (2) | LINE 9 RELAYS ARE BACK ONLINE! | REGROUP ON THE NEON ARCADE ROOF. |
| | KAI (0) | ONE MORE CLIMB TO THE ROOFTOP DECK. | KEEP THE CABINETS WARM FOR ME. |
| | JUNO (1) | LAST ONE UP BUYS THE TOKENS. | AND NO TAKING THE LIFT! |
| | DEX (5) | LAST TRAIN'S CLEAR. EVERYONE'S SAFE. | MEET YOU BY THE BREAKER. |
| Kilowatt | DJ KILOWATT (4) | WELCOME TO THE MAIN STAGE, KID. | THIS WHOLE DISTRICT DROPS AT MIDNIGHT! |
| | KAI (0) | YOUR SET IS OVER, KILOWATT. | TIME TO PULL YOUR PLUG! |
| | JUNO (1) | YOU WANT YOUR NAME IN LIGHTS? | BEAT MY SCORE LIKE EVERYONE ELSE. |
| | DEX (5) | SEE THOSE WINDOWS ACROSS THE TRACKS? | THAT'S MY BLOCK. THE LIGHTS STAY ON. |
| Ending | MIRA (2) | ROOFTOP BREAKER TRIPPED! WE ARE LIVE! | EVERY SCREEN ON LINE 9 JUST LIT UP. |
| | KAI (0) | MIDNIGHT CIRCUIT IS OPEN FOR BUSINESS. | NEXT ROUND IS ON THE HOUSE. |
| | JUNO (1) | THERE IT IS. JUN. TOP OF THE BOARD. | WHO'S GOT A TOKEN? |
| | DEX (5) | I CAN SEE MY KITCHEN LIGHT FROM HERE. | BETTER GET HOME BEFORE DINNER'S COLD. |

### `portraits.png` Roster Mapping (`288×48`, 6 cells of `48×48`, `>= 1 px` border padding)

| Cell | Character / Expression | Visual Notes |
| --- | --- | --- |
| `0` | `KAI` (Determined) | Courier-brawler, cyan visor-band, popped midnight jacket collar |
| `1` | `JUNO` | Orange ponytail, yellow bomber jacket, confident grin |
| `2` | `MIRA` (Comms Dispatch) | Arcade tech with glowing amber headset and neon rim light |
| `3` | `CONDUCTOR VOLT` | Stage 1 Boss — armored transit enforcer, electric visor |
| `4` | `DJ KILOWATT` | Final Boss — neon shades, sound-rigged syndicate kingpin |
| `5` | `DEX` | White hair, black headband, red hood and a steady gaze |

## 4. Hero & Enemy Roster

All three couriers share the same moves, HP, speed and hitboxes. Kai knows the routes, Juno wants to save her high score, and Dex is looking out for the riders and his neighborhood. Mira stays on comms.

| Role | Skin | Name / Visual silhouette | HP / Speed | Signature move |
| --- | --- | --- | --- | --- |
| Hero | `0` | **KAI** — Sleek courier jacket, glowing cyan cuffs & headband | `100` / `3` | Jab/Cross/Finish, Kick, AirPunch/AirKick, Special (`cost: 9`) |
| Hero | `0` | **JUNO** — Orange ponytail, yellow jacket and golden arcs | `100` / `3` | Same moves as Kai |
| Hero | `0` | **DEX** — White hair, sleeveless red hoodie and taped fists | `100` / `3` | Same moves as Kai |
| Grunt | `1` | **STATIC PUNK** — Pink mohawk, magenta visor and torn burgundy biker jacket | `34` / `2` | `Swing` (`rest: 23`) |
| Heavy | `2` | **AMP BRUISER** — Broad speaker vest, gold gauntlets and heavy boots | `72` / `1` | `Slam` (`rest: 29`) |
| Flanker | `3` | **SKATE RUNNER** — Teal hoodie, lime scarf, glowing visor and inline skates | `26` / `3` | `Flank` (`rest: 16`) |
| Stage 1 Boss | `4` | **CONDUCTOR VOLT** — Armored indigo trench coat, gold visor and electric gauntlets | `135` / `2` | `Slam` (`rest: 21`), boss armor & Phase 2 |
| Final Boss | `4` | **DJ KILOWATT** — Shares Volt’s combat sprite with gold and magenta equalizer trim | `175` / `2` | `Slam` (`rest: 21`), boss armor & Phase 2 |

### Combat & Rule Tuning (`content.blood`)

- **Rules overrides:** `special_cost: 9`, `stage_heal: 45`, `heal: 32`, `bonus: 600` (all other defaults from `beat.engine.Rules`).
- **Move tweaks:** Slightly snappier recovery and `+1` damage on hero moves vs. Breakwater baseline (`Jab` 10 / end 13, `Cross` 12 / end 15, `Finish` 20 / end 24, `Kick` 24 / wind 7 / end 27, `AirPunch` 11, `AirKick` 17, `Special` 23 / end 25). Enemies keep crisp telegraphs (`Swing` wind 20 / end 44, `Slam` wind 27 / end 51, `Flank` wind 14 / end 32).

## 5. Stage Plan (2 Stages × 3 Waves)

### Stage 1 — `LINE 9 SUBWAY` (`index 0`)
- **Stage name / district:** `LINE 9 SUBWAY` / `L I N E   0 9`
- **Backdrop:** `games/nightline/assets/line9_sky.png` (`720×270`) / `games/nightline/assets/line9_road.png` (`480×270`) — flickering platform arches, dead transit ticker boards, wet tiled floor with cyan/magenta puddle reflections.
- **Intro title / line:** `STAGE 1: LINE 9` / `STATIC SYNDICATE JAMMED THE LAST TRAIN.`
- **Clear line:** `LINE 9 CLEAR. HEAD TO NEON ARCADE.`
- **Wave 0 (`TURNSTILE HALL`):** Crew: Static Punk `(284, 218)`, Static Punk `(404, 184)`. Pickups: heal `(196, 234)`, bonus `(344, 178)`.
- **Wave 1 (`PLATFORM B`):** Crew: Static Punk `(316, 226)`, Skate Runner `(416, 182)`. Reinforce: Skate Runner `(440, 234)`, Amp Bruiser `(450, 190)`. Pickups: heal `(188, 178)`, bonus `(348, 232)`.
- **Wave 2 (`EXPRESS BAY` — Boss):** Boss `CONDUCTOR VOLT` `(skin 4, hp 135, x 388, y 204)` — `"LAST STOP ON LINE 9, KID!"`. Escort: Static Punk `(306, 234)`. Pickups: heal `(164, 184)`.

### Stage 2 — `NEON ARCADE` (`index 1`)
- **Stage name / district:** `NEON ARCADE` / `A R C A D E   0 4`
- **Backdrop:** `games/nightline/assets/arcade_sky.png` (`720×270`) / `games/nightline/assets/arcade_road.png` (`480×270`) — glowing midnight skyline, rooftop marquee signs, rain-slick rooftop concrete & arcade strip lighting.
- **Intro title / line:** `STAGE 2: NEON ARCADE` / `KILOWATT RIGGED THE ROOFTOP GRID.`
- **Clear line:** `THE MIDNIGHT GRID IS BACK ONLINE.`
- **Wave 0 (`NEON ALLEY`):** Crew: Amp Bruiser `(350, 208)`, Skate Runner `(412, 180)`, Skate Runner `(430, 236)`. Pickups: heal `(188, 236)`, bonus `(316, 182)`.
- **Wave 1 (`CABINET ROW`):** Crew: Static Punk `(296, 184)`, Static Punk `(370, 236)`, Amp Bruiser `(434, 202)`. Reinforce: Skate Runner `(444, 178)`, Amp Bruiser `(452, 232)`. Pickups: heal `(186, 238)`, bonus `(352, 180)`.
- **Wave 2 (`ROOFTOP DECK` — Final Boss):** Boss `DJ KILOWATT` `(skin 4, hp 175, x 394, y 204)` — `"TURN OFF THE LIGHTS FOREVER!"`. Escort: Skate Runner `(316, 180)`. Pickups: heal `(164, 184)`.

## 6. Custom Art Panels & Safe Zones

All 11 custom sheets live in `games/nightline/assets/`:
- `fighters.png` (`800×432`, 6×10 cells of `80×72`, anchor `(36, 67)`, `extra_hero_frames: true`)
- `juno.png` and `dex.png` (`800×144` each, ground poses on row 0 and aerial, Special and extra poses on row 1)
- `hud.png` (`128×64`, ASCII 32–95 font + solid swatch + Cyber Med-Kit heal pickup + Golden Arcade Cyber-Coin bonus pickup)
- `line9_sky.png` (`720×270`) & `line9_road.png` (`480×270`, seamless horizontal tile)
- `arcade_sky.png` (`720×270`) & `arcade_road.png` (`480×270`, seamless horizontal tile)
- `menus.png` (`480×1080`, 4 stacked `480×270` background panels with layered live UI safe zones):
  - **Title (row 0, `y = 0..270`)** shows Juno, Kai and Dex from left to right above the NIGHTLINE logo and Line 09 tagline. Keep the lower center `x = 130..350, y = 148..232` clear for the interactive menu list and the bottom strip `y = 240..264` clear for the hint bar.
  - **Pause (row 1, `y = 270..540`):** keep center card `x = 96..384, y = 74..206` low-clutter for the live pause menu box.
  - **Victory (row 2, `y = 540..810`):** keep center/lower card `x = 96..384, y = 96..210` clear for live score & end menu.
  - **Defeat (row 3, `y = 810..1080`):** keep center/lower card `x = 96..384, y = 96..210` clear for live score & end menu.
- `story.png` (`480×540`, 2 stacked `480×270` panels):
  - **Panel 0 (`y = 0..270`):** Juno, Kai and Dex face the sparking Line 9 breaker together. Keep the bottom band `y = 186..254` dark behind the dialog box.
  - **Panel 1 (`y = 270..540`):** Restored Neon Arcade skyline / rooftop deck; keep bottom band `y = 186..254` dark/calm behind the dialog box.
- `portraits.png` (`288×48`, 6 cells of `48×48`, `>= 1 px` transparent border padding; see Section 3 mapping).

## 7. Scope Cuts

Explicitly **out of scope** for this reference showcase:
- More than 2 stages (larger 4–8+ stage campaigns belong in a dedicated fork/repository).
- Weapons, grabs/throws, interactive destructible props, shops, or RPG upgrades.
- Local/online multiplayer.
- Audio/music synthesis or streaming playback.
- Bespoke physics or simulation branches under `engine/`.

## Engine Deviations

- None.
