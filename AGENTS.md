# Working on beat-em-blood

Keep the engine, games and art tools in Blood. **Breakwater** (`games/breakwater/`) is the default sample game with procedural placeholder art, and **Nightline** (`games/nightline/`, launched with `./beat --demo`) is the polished reference showcase. Keep `engine/` free of game-specific branches; prefer changing game data/assets or extending the generic `Game` cartridge contract.

## Start here

- For gameplay, content, rendering or performance work, use the repository skill [`$beat-em-blood`](.agents/skills/beat-em-blood/SKILL.md). Read that file directly if skill discovery is unavailable.
- For Blood source or package changes, read the official skill matching `toolchain` in [package.blood](package.blood). The standard installation puts it at `~/.blood/toolchains/v<version>/share/skill/SKILL.md`. The [upstream skill for 0.0.26](https://github.com/anomalyco/blood/blob/v0.0.26/skills/blood/SKILL.md) is a fallback.
- Before adding a reusable helper, check existing code, `blood pkg search <term>` and `blood map --sig 'std.*<term>*'`. Use `blood show --docs <symbol>` for current signatures. Prefer explicit `pub` and `priv` visibility.
- Keep clock, file and window effects at the boundaries. Pass input and elapsed time into deterministic gameplay. Borrow for reads, use `mut` for exclusive updates and `move` for ownership transfers.

## Verify the change

Run from the repository root. If needed, add `$HOME/.blood/bin` to `PATH`. Check `blood --version` against the manifest. Use `blood pkg fetch` to populate a missing package cache. Keep the toolchain pin and `package.lock` together during intentional upgrades.

Iterate with a focused test such as `blood --frozen test engine/combat_tests.blood` or `blood --frozen test games_tests.blood`. Add regression tests alongside the affected system. After Blood changes, run the following once. Tests alone may skip the entry point.

```sh
blood --frozen check
blood --frozen lint
blood --frozen test --release
blood --frozen build -o beat
```

Use the skill's native checks on both `./beat` (Breakwater) and `./beat --demo` (Nightline) for visual or input changes (for example `--validate-assets`, `--playtest`, and `--smoke`). For documentation alone, check links and commands against the current checkout. **`blood run beat.art.main` overwrites the six standard placeholder PNGs under `games/breakwater/assets/`** (`fighters.png`, `harbor.png`, `pier.png`, `yard_sky.png`, `yard_road.png`, `hud.png`). It does not touch `games/nightline/assets/` or other game packs, but back up custom Breakwater artwork before regenerating.

## Documentation scope

Leave [README.md](README.md) alone by default. Edit it only when explicitly requested or when a change makes its description, requirements, launch steps, controls or links inaccurate or incomplete. Make the smallest necessary correction. Keep agent instructions, Blood tutorials, implementation notes and benchmark results out of it.

Keep asset and tuning details in [docs/CONTENT.md](docs/CONTENT.md) and architectural decisions in the [architecture guide](docs/ARCHITECTURE.md). Update the relevant guide when its contract changes.
