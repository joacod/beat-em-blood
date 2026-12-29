---
name: beat-em-blood
description: Build or reskin a game with beat-em-blood, or change Breakwater combat, encounters, input, animation, Metal rendering or simulation performance. Use for engine and game work in this repository.
---

# Beat Em Blood

Start with the relevant path below. All source paths are relative to the repository root. Follow [AGENTS.md](../../../AGENTS.md) for the pinned Blood workflow and finish checks.

## Make a game or change a fight

Read [the content guide](../../../docs/CONTENT.md) for the sheet layout, tuning units and encounter coordinates. Prefer PNG replacements and edits to `content.blood` when the existing rules fit.

- **Encounters and pickups.** Check `encounter` for every index below `WAVES`. Its fallback returns the last crew, so raising the count alone repeats a fight. Check spawn positions against the moving camera and the player's entry point. Exercise the gate, pickups, final win and retry in `game_tests.blood`.
- **Combat.** Trace `move_data` through `control`, `pursue` and `connects` in `combat.blood`. Enemy approach range depends on reach. A new strike also needs a `Strike` variant, a way to trigger it and a pose in `render.blood`. Test the ticks immediately outside and inside the active interval, lane and facing misses, and one hit per target per swing. Preserve player-first interruption unless the requested rule changes it.
- **Crowd size.** Enemy indices identify victims in a bit mask and influence AI spacing. Sort draw indices by foot depth while keeping simulation slots stable. A capacity change also affects the crew and world arrays, `Screen.crowd`, the mask width and benchmark setup.
- **Input and flow.** Trace host events through `route` and `key` in `main.blood`, then `step` in `game.blood`. Hold movement across ticks. Consume each attack press once, including when several ticks run in one poll. Test repeat suppression, key release and blur. Check both the title and pause prompts if controls change.

## Change rendering or assets

Check the dimensions in `screen` and source rectangles in `render.blood`. Preserve foot anchors, mirrored UVs and clipping. Keep loading and texture uploads outside `Screen.draw`. Release newly owned textures in `Screen.close`. Protect custom PNGs from the placeholder generator.

- `render_tests.blood` checks frame selection and batches with dummy textures. Verify actual PNGs with a rebuilt executable. Run `./beat --snapshot` for gameplay or `./beat --snapshot --title` for the title. Each overwrites `preview.png`. Inspect or save the first capture before taking another.
- For native input or window changes, run `./beat --smoke` with the window focused. It posts a short scripted sequence. If controls or spawn distances change, check whether the sequence still reaches a target before interpreting a failure.

## Check timing and performance

Keep elapsed time at the host boundary. Exercise the integer accumulator and stall cap in `world_tests.blood`. For full runs, drive `step` with ordinary inputs as in `complete_run`. Preserve the zero-allocation and zero-buffer-copy test budgets for simulation and warmed frame assembly.

For simulation changes, compare `blood bench -k fight --samples 7` before and after on the same machine. Report tick cost separately from smoke-test frame submissions. Neither measures displayed FPS.
