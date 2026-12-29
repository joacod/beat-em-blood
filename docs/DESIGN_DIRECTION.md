# Beat ’Em Up Design Direction

Opinionated genre principles distilled from classic arcade brawlers and modern revivals (*Streets of Rage 4*, *TMNT: Shredder’s Revenge*). Every fork starts with these defaults so the game feels sharp and readable without reinventing the wheel.

## Core genre principles

1. **Pacing like a rollercoaster.** Keep stages short and tight (roughly 3–10 minutes). Alternate locked-camera combat arenas with brief breathing stretches (`GO` walks, pickups, environmental shifts). Use reinforcement subwaves inside a lock to escalate tension without stretching empty corridors.
2. **Readable enemy archetype triad.**
   - *Grunt / Brawler (skin 1):* steady pace, low HP, easy to interrupt — teaches combos and positioning.
   - *Heavy / Bruiser (skin 2):* slow, higher HP, telegraphed slam — teaches spacing, jumping, and punish windows.
   - *Flanker / Rusher (skin 3):* fast, low HP, quick lunging strike — punishes tunnel vision and forces crowd awareness.
3. **Fair crowds via attack tokens.** Never let every enemy swing on the same frame. Cap active attackers (`MAX_ATTACKERS = 2`) while others orbit and flank. Keep off-screen enemies passive until they enter the viewport.
4. **Bosses are skill checks, not HP sponges.** Give each stage boss a distinct name, warning banner, wide HUD bar, short light-hit armor (`BOSS_ARMOR`), and a **Phase 2** speed/aggression shift below 50% HP. Reward dodging, jumps, kicks, and knockdowns instead of blind button mashing.
5. **Visceral impact and fair recovery.** Combine 3–5 ticks of hit-stop, micro screen shake, impact sparks, player-first interruption, knockdown + wake-up invulnerability (`DOWN_TICKS` + `WAKE_INVULN`), and one HP-cost crowd-control escape (`Special`).
6. **Flow-first storytelling.** Long text walls break arcade momentum. Tell the story through shifting stage backdrops, concise 1–2 line opening/intermission cards, boss one-liners, and optional skippable portrait dialog beats (`Mode.Dialog`, `DialogScene`, `portraits.png` — `Enter`/`Z` advances, `Esc` skips immediately). Optional illustrated panels (`story.png`) sit behind cards/dialogs with zero engine changes.
7. **Uncluttered HUD & frictionless menus.** Top-left: hero health, score, combo chain. Top-right: stage-wave tag and arena name. Bottom-center: boss bar only during boss fights. Interactive Title (`START GAME`, `STAGE SELECT` when multi-stage, `CONTROLS`, `QUIT`), Pause (`RESUME`, `RESTART STAGE`, `CONTROLS`, `TITLE SCREEN`), and Victory/Defeat (`PLAY AGAIN`, `TITLE SCREEN`) menus layer directly over optional `menus.png` artwork. Instant Retry on defeat.

## Creative freedom vs. opinionated defaults

| Flexible (customize freely in every fork) | Opinionated engine defaults (preserve) |
| --- | --- |
| Art style, pixel detail within sheet specs, `Palette` & `CopyText` | 2.5D belt-scrolling plane (`BACK`–`FRONT`) with foot anchors |
| Theme, setting, characters, enemy skins, boss identities | Fixed 60 Hz deterministic zero-allocation simulation |
| Story beats, stage count (1–8), `DialogScene` banter, ending tone | Attack-token aggro cap (`max_attackers`) + telegraphed `"!"` wind-ups |
| Custom `menus.png`, `story.png`, `portraits.png`, extra hero cells `7..9` | Player-first hit interruption + knockdown/wake-up i-frames |
| Move frame tuning, `Rules` balance, pickup placement | Flow-first skippable dialogs & frictionless interactive menus |

## Explicit Opt-Out Protocol

This engine is intentionally opinionated. If a fork **deliberately** breaks a genre invariant (for example: disabling attack tokens for a swarm mode, turning it into a 1v1 fighter, adding RPG stats, or adding weapon pickups), do not silently drift:

1. State the deviation clearly before editing engine rules.
2. Record it under `## Engine Deviations` in the fork's `GAME_BIBLE.md` with the reason and affected modules.
3. Update [docs/ARCHITECTURE.md](ARCHITECTURE.md) and the corresponding `*_tests.blood` suite to match the new contract.
