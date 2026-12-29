# Beat 'em up engine specification

Build one playable, offline, single-player belt scroller on Apple Silicon. The sample game, **Breakwater**, sends a fighter across an industrial pier through successive street fights. The player can approach along two axes, chain punches, use a heavier kick, collect supplies and reach a terminal win or defeat state. Keep the entire game, art tooling and engine in Blood. Use the official native host.

## Findings and decisions

The baseline is [Blood 0.0.26](https://github.com/anomalyco/blood/tree/v0.0.26) and its [skill](https://github.com/anomalyco/blood/blob/v0.0.26/skills/blood/SKILL.md). Pin the compiler and lock packages together. The host is macOS arm64 with Apple Clang. Blood is pre-alpha. Changes to the UI ABI or language require retesting against a new pin.

* [Ownership](https://github.com/anomalyco/blood/blob/v0.0.26/docs/guide/ownership.md) gives read borrows by default, exclusive mutation through `mut`, and transfer through `move`. Keep one owner of the world. Use a bounded, contiguous set of fighters with stable slots per encounter. Use value records for input, moves and hit state. Avoid per-tick collections and sharing.
* [Effects](https://github.com/anomalyco/blood/blob/v0.0.26/docs/guide/effects.md) let the platform boundary request services with `needs`, install layers with `provide` and propagate typed errors with `fails`. Pass elapsed nanoseconds to the scheduler. Gameplay needs no clock, filesystem or window.
* The compiler checks incrementally, then builds a native executable through LLVM and Clang. [Performance guidance](https://github.com/anomalyco/blood/blob/v0.0.26/docs/guide/perf.md) recommends measuring release builds and keeping allocation budgets on test wrappers. Default Apple Silicon code generation targets M1. Use native CPU tuning for local measurements. Check arithmetic even in release builds.
* [Window](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/ui/window/shell.blood) exposes event polling and frame submission. Follow the polling pattern in apps/bterm. On macOS the [AppKit shell](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/ui/mac/shell_mac.m) sends printable presses as text, named keys as keys, releases as key-up and blur on focus loss. Ignore auto-repeat. Advance on elapsed time independent of display rate.
* Use [image instances](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/ui/gpu/abi.blood) in a reusable frame buffer. The [Metal shader](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/ui/mac/shaders.metal.inc) accepts normalized UVs, clipping and premultiplied tint, and samples linearly. Reverse U for facing. Keep padding around sprite cells. [pkg/image](https://github.com/anomalyco/blood/tree/v0.0.26/pkg/image) decodes straight RGBA suitable for upload. Decode and validate once per launch. Use a 480 by 270 logical scene, aspect-preserving viewport and foot anchors. No per-frame CPU framebuffer upload.

## Stages and acceptance

1. **Timing and movement.** Create a pinned Blood package. Count 60 simulation steps per second using integer nanosecond carry, bound catch-up to six ticks, and latch input edges until consumed. Implement belt limits, horizontal camera bounds and stable player/enemy slots. Test clock partitioning, stalls and travel.
2. **Combat and opponents.** Add startup, active and recovery frames, buffered three-hit chains, heavy strike, facing, lane checks, per-target hit masks, hit stop, stun, knockback and KO. Give opponents visible wind-up and recovery. Test timings, whiffs, repeat hits, cancellation, damage and defeat in headless simulations.
3. **Native playable fight.** Poll a real window, upload original placeholder sheets and scrolling layers, sort by foot depth and draw animated poses and health. Verify with native compilation and Metal readback. Keep GPU handles outside simulation and release on shutdown.
4. **Complete run and content.** Add title, pause, retry, successive gated fights, recovery and score items, victory and defeat. Put story, stats, moves, spawn layout and art references in a content module. Exercise a full run via ordinary game inputs. Verify focus changes and menu transitions.
5. **Performance and handoff.** Run tests, check, lint and build. Measure a repeatable simulation workload, verify hot-path allocation behavior, inspect native output and document controls, asset dimensions and reskin steps. Distinguish simulation timings from display throughput.

## Scope

Target a 16.67 ms frame at 60 Hz. Favor short, predictable loops over scene graphs, physics middleware or a generic ECS. One local player and a small bounded crowd suffice. Multiplayer, audio, level editors and platform ports are outside this first playable build.

## Implementation record

All five stages have a working increment in this checkout.

| Stage | Code and evidence |
| --- | --- |
| Timing and movement | [world.blood](world.blood) and [world_tests.blood](world_tests.blood) cover exact tick carry, catch-up, belt and camera bounds. The loop in [main.blood](main.blood) reads the monotonic clock and consumes input on fixed ticks. |
| Combat | [combat.blood](combat.blood) resolves player hits first, allowing interruption. [combat_tests.blood](combat_tests.blood) covers timing boundaries, multiple targets, hit stop, combo buffering, dodge and KO. |
| Presentation | [render.blood](render.blood) builds clipped, foot-sorted image instances from PNGs created by [art.blood](art.blood). [render_tests.blood](render_tests.blood) exercises animation, letterboxing, menu overrides and frame buffer reuse. [Gameplay capture](docs/breakwater.png) came from Metal readback. |
| Complete run | [game.blood](game.blood) owns flow and encounter gates. [content.blood](content.blood) holds typed game data. [game_tests.blood](game_tests.blood) exercises input routing, pause, loss, items, retry and an input-only win. |
| Handoff | The [README](README.md) covers play, the [content guide](docs/CONTENT.md) covers assets and tuning, and [AGENTS.md](AGENTS.md) lists verification steps. [bench.blood](bench.blood) supplies a repeatable fight workload. |

### Local measurements

Tested with Blood 0.0.26 on an Apple M2 running macOS 27.3.1 with Apple Clang 21.0.0. The installed compiler completed a frozen check, lint with zero findings, 11 passing release tests and a native arm64 build. The executable links AppKit and Metal through the official host.

* The final three-second native smoke run counted 179 frame submissions, 177 scheduled simulation ticks and 600 points. It includes the initial title and event dispatch. Submissions do not measure actual scanout, frame latency or GPU headroom.
* Two seven-sample runs of the optimized four-opponent benchmark gave medians of 41.10 and 29.62 ns per iteration. The final run reported 32.09 ns at p95. One iteration is a fixed step, including a reset every 120 steps. This narrow CPU microbenchmark excludes the clock, event loop, asset loading, command encoding and presentation. Results vary with scheduling and CPU state.
* Blood's zero heap allocation and zero buffer copy test budgets passed for the scripted full win and selected warmed frame batches. The budget excludes window polling, texture uploads, platform driver work and PNG capture.
* The sample uses a single repeating street and a continuous distant panorama. It targets keyboard play on macOS. The held-key behavior and visual output were checked using automated events and captures. Extended human playtesting and other platforms remain unverified.
