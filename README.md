# Emberfall Vale — an open-world micro-epic

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/ZQiuhan/emberfall-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/ZQiuhan/emberfall-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An open-world adventure: relight five guarded Ember Shrines across a 3600×2600 vale of village, lake, forest, frost fields and ruins, with quests, shops, leveling and a dawn finale — one offline HTML file.

## Run it

```sh
open game/index.html   # or: node main.ts  (writes out/ dossier for the grader)
```

A complete open-world adventure in **one self-contained HTML file**. No build step,
no downloads, no external assets, fonts, or network calls. Open `game/index.html` in any
modern browser (desktop or mobile) and play — it works fully offline.

## Packaging check

`node main.ts` first runs an Emberfall-specific pre-flight check before copying
anything: it verifies `game/index.html` exists and is non-empty, that
`screenshots/` holds 3–4 JPEG/PNG captures, and that each capture is non-empty
and within the 256 KiB dossier cap. All problems are reported together; on a
complete entry it prints the game size, screenshot total, and cover image, then
hands off to the standard make.fun packaging (`MAKEFUN_OUTPUT_DIR` overrides the
output directory outside the grader).

## The quest

The five Ember Shrines have gone dark and night is swallowing the vale. Roam a
3600×2600 world — village, meadows, pine forest, lake shore, frost fields and old
ruins, joined by roads — help the villagers, fend off wolves and wraiths, and
relight every shrine to bring back the dawn.

## What's inside

- **Open world**: 5 named shrines with wraith guardians, a village with 5 NPCs,
  a lake you can wade through, hidden treasure chests in the far corners
- **Ride Ember**: your horse waits in the village paddock — press E beside her to
  ride (Shift gallops at over twice walking speed, sword still works mounted),
  E again to dismount, and G to whistle her to you from anywhere in the vale
- **Quests**: gather moonherbs for Mira the Baker, cull wolves for Captain Rue,
  plus the main shrine quest — tracked in the quest panel, with objective markers
  on the minimap; progress counts even before you accept a quest
- **Combat**: directional 3-hit sword combo with soft lock-on, hit-stop, screen
  shake and knockback; wolves crouch before they lunge, boars charge, wraith
  guardians blink away and spit cold bolts — dash (invincible) through it all.
  Each shrine must be earned: slay its guardian before it can be lit, and the
  last shrine has twin guardians
- **Progression**: level-ups offer a choice of three blessings; gold buys
  potions, a sharper blade and trail boots at Mira's and Rue's shops (B);
  12 hidden ember shards reward explorers
- **Living world**: night thins as shrines relight until a full dawn finale with
  a results screen; rain makes predators bolder; biome-styled forests (frost,
  emberwood, dead ruins), cloud shadows, fireflies, chimney smoke, additive
  flame glow, particles and floating damage numbers
- **Navigation**: compass pointing to the nearest dark shrine, live minimap,
  full map (M)
- **Sound**: fully synthesized WebAudio — layered effects, wind/rain ambience and
  a generative pentatonic score that brightens as shrines relight; no audio files
- **Save/load** via localStorage, pause, and touch controls (joystick + buttons)
  on mobile

## Controls

| Key | Action |
| --- | --- |
| WASD / arrows | Move |
| Shift | Sprint / gallop |
| Space | Dash (uses stamina) |
| F | Sword attack (3-hit combo) |
| E | Talk / gather / open chest / light shrine / ride or dismount Ember |
| G | Whistle for Ember the horse |
| Q | Drink potion |
| B | Shop (near Mira / Captain Rue) |
| R | Rest at the village inn (5 gold) |
| M | Map |
| P / Esc | Pause |

Screenshots: headless Chromium captures of the real game (`index.html?shot=cover|frost|village|map`, 1280×800).
---

<sub>Entered on [make.fun](https://make.fun/?ref=x1wvgdqy&utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
