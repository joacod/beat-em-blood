# beat-em-blood

A native beat ’em up engine for Apple Silicon Macs, written in [Blood](https://blood-lang.org/). It includes **Breakwater** (the default two-stage waterfront game) and **Nightline** (a midnight-neon showcase demo launched with `./beat --demo`).

| Breakwater · Procedural placeholder art | Nightline · Custom pixel art |
| :---: | :---: |
| [![Breakwater gameplay at the docks](docs/breakwater.png)](docs/breakwater.png) | [![Kai fighting on Nightline’s neon arcade rooftop](docs/nightline.png)](docs/nightline.png) |

## Play

Requires macOS 15+, Xcode Command Line Tools 16.3+ and [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26). From the repository root, run

```sh
blood pkg fetch
blood --frozen build -o beat
./beat
```

For later runs, use `./beat` (Breakwater), `./beat --demo` (Nightline), or `./beat --game <id>` from the same directory. Run `./beat --list-games` to print available games.

| Key | Action |
| --- | --- |
| Arrows | Move, change lanes (steers in mid-air), or navigate menus |
| Enter | Start, confirm menu item, advance dialog, or pause |
| Z | Punch (tap repeatedly for a three-hit combo, or press in mid-air) / confirm menu or advance dialog |
| X | Kick enemies back (knockdown), or flying kick in mid-air |
| C | Special spin clearing both sides (costs HP, never KOs you) |
| Space | Jump over attacks |
| Esc | Pause, resume, go back, or skip dialog |

Line up your feet with an opponent’s to land a hit. When **!** appears, dodge or interrupt their attack. Follow **GO** to the next fight.

[Build your game](docs/BUILD_YOUR_GAME.md) · [Content guide](docs/CONTENT.md) · [Engine design](docs/ARCHITECTURE.md) · [MIT license](LICENSE)
