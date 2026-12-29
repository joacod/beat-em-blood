# beat-em-blood

A native beat ’em up engine for Apple Silicon Macs, written in [Blood](https://blood-lang.org/). In **Breakwater**, the included single-player game, fight your way through three crews on a waterfront pier.

![Breakwater gameplay at the docks](docs/breakwater.png)

## Play

Requires macOS 15+, Xcode Command Line Tools 16.3+ and [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26). From the repository root, run

```sh
blood pkg fetch
blood --frozen build -o beat
./beat
```

For later runs, just use `./beat` from the same directory.

| Key | Action |
| --- | --- |
| Enter | Start or play again |
| Arrows | Move and change lanes (steers in mid-air) |
| Z | Punch. Tap repeatedly for a three-hit combo, or press in mid-air |
| X | Kick enemies back, or flying kick in mid-air |
| Space | Jump over attacks |
| Esc or Enter | Pause or resume |

Line up your feet with an opponent’s to land a hit. When **!** appears, dodge or interrupt their attack. Follow **GO** to the next fight.

[Make your own game](docs/CONTENT.md) · [Engine design](BEAT_EM_UP_ENGINE_SPEC.md) · [MIT license](LICENSE)
