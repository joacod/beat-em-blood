# Build Your Game

An agent-first workflow for turning a fork of `beat-em-blood` into your own multi-stage beat ’em up.

## Step 1 — Write your Game Bible

Copy [templates/GAME_BIBLE.md](../templates/GAME_BIBLE.md) to `GAME_BIBLE.md` and fill in your pitch, palette, 1–2 line story beats, enemy triad, boss names, and stage plan. Read [docs/DESIGN_DIRECTION.md](DESIGN_DIRECTION.md) first so your roster, pacing, and story stay tight and arcade-paced.

## Step 2 — Build the Stage 1 Vertical Slice

Breakwater's Stage 0 (`stage(0)` in [content.blood](../content.blood)) is your runnable vertical-slice scaffold: `Title` → `Story` → Wave 0 → Wave 1 (with reinforcement subwave) → Wave 2 (Boss) → `StageClear` → `Won`/`Lost` → Retry.

1. Edit [content.blood](../content.blood): update `TITLE`, `UI_*` palette, opening/ending copy, `fighter(skin)` tuning, and `stage(0)` / `encounter(0, 0..2)`. Set `STAGES = 1` temporarily while iterating on Stage 1 if desired.
2. Replace PNGs under `assets/` matching the contracts in [docs/CONTENT.md](CONTENT.md) (keep anchor `(36, 67)` and transparent cell border padding). Do **not** run `blood run beat.art.main` over custom art.

## Step 3 — Pass the Vertical Slice Exit Gate

Before building Stages 2+, rebuild and verify Stage 1 end-to-end:

```sh
blood --frozen test --release
blood --frozen build -o beat
./beat --validate-assets
./beat --contact-sheet --out contact_sheet.png
./beat --playtest
./beat --snapshot --scene title --out s_title.png
./beat --snapshot --scene story --out s_story.png
./beat --snapshot --scene play --stage 0 --wave 0 --out s_play.png
./beat --snapshot --scene play --stage 0 --wave 2 --out s_boss.png
./beat --snapshot --scene pause --stage 0 --wave 0 --out s_pause.png
./beat --snapshot --scene stage_clear --stage 0 --out s_clear.png
./beat --snapshot --scene won --out s_won.png
./beat --snapshot --scene lost --out s_lost.png
```

Exit gate checklist:
- [ ] `--validate-assets` passes (exact dimensions, clean cell border padding, all spawns/drops in `[BACK, FRONT]`).
- [ ] `contact_sheet.png` inspected: feet sit on the green ground line and magenta `(36, 67)` anchor, strikes match yellow reach bars, no clipped limbs.
- [ ] Every captured screen inspected for readability, palette contrast, and zero truncated text.
- [ ] `--playtest` completes cleanly via ordinary inputs.
- [ ] Human 5-minute feel check: pacing, dodge/jump clearance, knockdown recovery, Special escape, and boss Phase 2 all feel fair and punchy.

Remove temporary `s_*.png` and `contact_sheet.png` captures when done. Once Stage 1 passes the gate, keep it as **Stage 1 of your real game**.

## Step 4 — Expand to Stages 2..N & Finish

1. Raise `STAGES` (up to `MAX_STAGES = 8`) and add matching `stage(i)` + `encounter(i, w)` entries and stage `sky`/`road` PNGs.
2. Optionally add `assets/menus.png` (480 × 1080) and `assets/story.png` (480 × `270 * STAGES`).
3. Run the full verification gate:

```sh
blood --frozen check
blood --frozen lint
blood --frozen test --release
blood --frozen build -o beat
./beat --validate-assets
./beat --playtest
./beat --smoke
```

## Optional Audio Pass (Future)

Audio is intentionally excluded from the core zero-allocation simulation. When you are ready to add SFX/music in a fork, emit a tiny `u32` event bitmask from simulation ticks and play preloaded WAVs at the host boundary (`main.blood`) with a silent fallback when files are missing.
