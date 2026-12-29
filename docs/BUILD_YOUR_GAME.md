# Build Your Game

An agent-first workflow for building your own multi-stage beat ’em up on `beat-em-blood`.

## Step 1 — Study the showcase & write your Game Bible

Study **Nightline** ([games/nightline/GAME_BIBLE.md](../games/nightline/GAME_BIBLE.md), [games/nightline/content.blood](../games/nightline/content.blood), and `games/nightline/assets/`) as a completed two-stage reference showcasing interactive menus, portrait dialogs, and custom pixel art. Read [docs/DESIGN_DIRECTION.md](DESIGN_DIRECTION.md) first so your roster, pacing, and story stay tight and arcade-paced.

Copy [templates/GAME_BIBLE.md](../templates/GAME_BIBLE.md) to `games/<id>/GAME_BIBLE.md` and fill in your pitch, palette, story/dialog beats, portrait roster, enemy triad, boss names, safe zones, and stage plan.

Choose your repository workflow:

- **Workflow A — Add a game pack in a multi-game fork:** Copy `games/nightline/` (or `games/breakwater/`) to `games/<id>/`, rename the namespace to `beat.games.<id>`, register `<id>` in `select_game` and `--list-games` in [main.blood](../main.blood), and add a zero-alloc run test in [games_tests.blood](../games_tests.blood). Launch and inspect with `./beat --game <id>`.
- **Workflow B — Standalone game repository:** Point the default branch of `select_game` in [main.blood](../main.blood) to your game and strip unused sample folders under `games/` along with their references in [main.blood](../main.blood) and [games_tests.blood](../games_tests.blood).

## Step 2 — Build the Stage 1 Vertical Slice

Stage 0 (`stage(0)` in `games/<id>/content.blood`) is your runnable vertical-slice scaffold: `Title` → `Story`/`Dialog` → Wave 0 → Wave 1 (with reinforcement subwave) → Wave 2 (Boss + optional `PreBoss` dialog) → `StageClear`/`Dialog` → `Won`/`Lost` → Retry.

1. Edit `games/<id>/content.blood`: update `id`, `title`, `copy`, `palette`, `rules`, `fighter(skin)`, `move_data`, `dialog`, and `stage(0)` / `encounter(0, 0..2)`. Set `stages: 1` temporarily while iterating on Stage 1 if desired.
2. Replace PNGs under `games/<id>/assets/` matching the contracts in [docs/CONTENT.md](CONTENT.md) (keep anchor `(36, 67)` and transparent cell border padding). Do **not** run `blood run beat.art.main` over custom Breakwater art (`beat.art.main` writes strictly to `games/breakwater/assets/`).

## Step 3 — Pass the Vertical Slice Exit Gate

Before building Stages 2+, rebuild and verify Stage 1 end-to-end (replace `<id>` with your game ID, or pass `--demo` to inspect `nightline`):

```sh
blood --frozen test --release
blood --frozen build -o beat
./beat --game <id> --validate-assets
./beat --game <id> --contact-sheet --out contact_sheet.png
./beat --game <id> --playtest
./beat --game <id> --snapshot --scene title --out s_title.png
./beat --game <id> --snapshot --scene story --out s_story.png
./beat --game <id> --snapshot --scene dialog --out s_dialog.png
./beat --game <id> --snapshot --scene play --stage 0 --wave 0 --out s_play.png
./beat --game <id> --snapshot --scene boss_intro --stage 0 --wave 2 --out s_boss_intro.png
./beat --game <id> --snapshot --scene play --stage 0 --wave 2 --out s_boss.png
./beat --game <id> --snapshot --scene pause --stage 0 --wave 0 --out s_pause.png
./beat --game <id> --snapshot --scene stage_clear --stage 0 --out s_clear.png
./beat --game <id> --snapshot --scene won --out s_won.png
./beat --game <id> --snapshot --scene lost --out s_lost.png
```

Exit gate checklist:
- [ ] `--validate-assets` passes (exact dimensions, clean cell border padding on `fighters.png` and optional `portraits.png`, all spawns/drops in `[BACK, FRONT]`).
- [ ] `contact_sheet.png` inspected: feet sit on the green ground line and magenta `(36, 67)` anchor, strikes match yellow reach bars, no clipped limbs.
- [ ] Every captured screen inspected for readability, palette contrast, menu/dialog safe zones, and zero truncated text.
- [ ] `--playtest` completes cleanly via ordinary inputs.
- [ ] Human 5-minute feel check: pacing, dodge/jump clearance, knockdown recovery, Special escape, dialog skipping, and boss Phase 2 all feel fair and punchy.

Remove temporary `s_*.png` and `contact_sheet.png` captures when done. Once Stage 1 passes the gate, keep it as **Stage 1 of your real game**.

## Step 4 — Expand to Stages 2..N & Finish

1. Raise `stages` (up to `MAX_STAGES = 8`) and add matching `stage(i)` + `encounter(i, w)` entries and stage `sky`/`road` PNGs.
2. Optionally add `menus.png` (`480 × 1080`, following the layered safe zones in [docs/CONTENT.md](CONTENT.md)), `story.png` (`480 × 270 * stages`), `portraits.png` (`288 × 48`), and row-3 extra hero cells `7..9` (`extra_hero_frames: true`).
3. Run the full verification gate:

```sh
blood --frozen check
blood --frozen lint
blood --frozen test --release
blood --frozen build -o beat
./beat --game <id> --validate-assets
./beat --game <id> --playtest
./beat --game <id> --smoke
```

## Optional Audio Pass (Future)

Audio is intentionally excluded from the core zero-allocation simulation. When you are ready to add SFX/music in a fork, emit a tiny `u32` event bitmask from simulation ticks and play preloaded WAVs at the host boundary (`main.blood`) with a silent fallback when files are missing.
