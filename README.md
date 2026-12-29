# beat-em-blood

A native, single-player belt-scrolling beat 'em up engine written in Blood. The included game **Breakwater** takes you through three fights on a pier at sunset. All game logic, rendering commands and placeholder art tools are Blood source. Blood's official UI package supplies the AppKit window and Metal backend.

![A kick landing at the docks](docs/breakwater.png)

## Play

From the project root on this Mac, run `./beat`. The executable looks for `assets/` in the working directory. The binary is a local build and is ignored by Git.

For a fresh checkout, use an Apple Silicon Mac with macOS 15 or newer and Xcode Command Line Tools 16.3 or newer. Install [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26) using the [official installer](https://github.com/anomalyco/blood/blob/v0.0.26/tools/install/install.sh) with `--version 0.0.26`. Then run these commands from the root.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood pkg fetch
blood --frozen build -o beat
./beat
```

| Input | Action |
| --- | --- |
| Enter | Start, pause, resume or play again |
| WASD or arrows | Walk along the pier and change lanes |
| J | Punch. Tap again during the attack to chain a cross and finisher |
| K | Kick with longer reach and more knockback |
| Escape | Pause or resume |

Face your opponents and line up your feet with theirs. A **!** warns that a strike is coming. Step out of the lane or interrupt it. Collect the coin for 500 points and the first aid kit for up to 30 HP. After clearing a group, walk right when **GO** appears. The camera only advances. Losing window focus pauses the fight.

## Build another game

Start with [content.blood](content.blood). Edit names, story text, move values, fighter stats, item values, spawn positions and the encounter count here. Rebuild after changing Blood data. The sample uses one hero and up to four enemies at once. Each section is 480 units across. Fighters use foot positions, with playable depth between 168 and 248. An empty spawn has skin 0. Enemy skins 1 and 2 select distinct stats and attack timings.

Moves count time in 60 Hz ticks. The active interval starts at `wind` and excludes `wind + active`. Recovery ends at `end`. Reach measures forward distance between anchors, depth measures lane tolerance, and force sets initial displacement in pixels per tick. A swing records the slots it has hit. The next move can start two ticks after the active interval if a follow-up is defined. An attack press stays buffered for up to 12 unfrozen ticks.

### Replace art without rebuilding

Replace these PNGs and relaunch. Keep the pixel dimensions and cell layout. All coordinates start at the top left. Use straight RGBA and transparent padding. The renderer validates the sheets at startup and mirrors right-facing characters automatically.

| Path | Size | Layout |
| --- | --- | --- |
| `assets/fighters.png` | 800 × 216 | Ten 80 × 72 cells per row. Player, regular enemy, heavy enemy. Each foot anchor is (36, 67) within its cell. |
| `assets/harbor.png` | 720 × 270 | Distant panorama. A 480-pixel window moves slowly across it. |
| `assets/pier.png` | 480 × 270 | Horizontally repeating foreground. Keep the area above the street transparent where the sky should show. |
| `assets/hud.png` | 128 × 64 | Bitmap font, solid swatch, health and score icons. |
| `assets/menus.png` | 480 × 1080 | Optional. Four full-screen 480 × 270 panels stacked vertically for title, pause, victory and defeat. Include prompts in the art. Without this file the engine draws its built-in menus. |

Character columns in order are idle, walk A, walk B, wind-up, jab, cross, finisher, kick, hurt and KO. Keep hit timing in the move data. The animation selector in [render.blood](render.blood) maps poses onto those columns.

The HUD uses a 16-column grid of 8 × 10 cells indexed by ASCII code minus 32. Glyphs are 5 × 7 pixels inset by (1, 1). The sample includes uppercase A–Z, digits, space and `-+!./`. At y = 52, place a white 10 × 10 swatch at x = 0, a 12 × 10 kit at x = 16 and a 12 × 10 coin at x = 32. The sample title fits ten characters at its default scale.

`blood run beat.art.main` **overwrites the four standard PNGs** with the built-in procedural placeholders. Back up custom art first. The tool is separate from gameplay and never runs on launch.

## Verification

```sh
blood --frozen check
blood --frozen lint
blood --frozen test --release
blood bench -k fight --samples 7
./beat --snapshot
./beat --snapshot --title
./beat --smoke
```

Each snapshot writes a Metal readback to `preview.png`, replacing the last one. The smoke test opens a real window for three seconds, posts start, movement and kick events, checks progress and exits. Keep it focused. It counts frame submissions and scheduled ticks. The benchmark measures simulation only.

See the [staged specification](BEAT_EM_UP_ENGINE_SPEC.md) for design tradeoffs, the toolchain baseline and measured results. Blood is pre-alpha, so keep the compiler pin and package lock together when upgrading.
