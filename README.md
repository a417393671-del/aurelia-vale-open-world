# aurelia-vale-open-world

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/a417393671-del/aurelia-vale-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/a417393671-del/aurelia-vale-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Aurelia Vale is a complete open-world adventure in one self-contained HTML file: a 6400×6400 procedural valley with four biomes, a living village, quests, combat, gathering, crafting and a day/night cycle.

## Run it

```sh
open game/index.html   # or: mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

# Aurelia Vale — An Open World Adventure

A polished, playable open-world browser game in a **single self-contained HTML file**.
No build step, no external assets, no CDN — just open `game/index.html` in any modern browser
(double-click it, or serve the folder with any static file server) and play, even offline.

## The world

You arrive in **Emberfall Village** at the heart of a 6400×6400 px hand-crafted-feeling
procedural valley with four distinct biomes:

- **Sunmeadow** — rolling grass, wildflowers, apple trees and slimes
- **Whisperwood Forest** — dense pines, wolves and glowing moonherbs
- **Suncrest Desert** — dunes, cacti and scorpions
- **Frostpeak Fields** — snowfields, snow-capped pines and wolf packs

…plus five lakes, dirt roads, a fountain plaza, crystal shrines at the four far corners
of the world, wandering rabbits, and a minimap that shows biomes, shrines, quest givers
and nearby enemies.

## Features

- **Living day/night cycle** (5-minute days) with dawn/dusk tinting, darkness pierced by
  lamp light, window glow, shrine crystals and your own lantern radius; stars and
  fireflies at night, petals by day
- **Dynamic weather** — clear skies, rain and drifting fog roll through on their own
- **Village of Emberfall** — 9 houses with smoking chimneys and lit windows, a fountain,
  street lamps, and 6 named NPCs who wander, chat and give quests
- **4 quests with tracking & rewards**
  1. *Timber for the Tavern* — Elder Mira needs 6 wood
  2. *Slime Trouble* — Bram the Smith wants 5 slimes squashed
  3. *Moonherb Remedy* — Lina the Herbalist needs 4 moonherbs
  4. *The Far Shrines* — Sage Ondine sends you to mine 2 shrine crystals
- **Combat** — sword swings with arc effects, knockback, damage numbers, screen shake;
  four enemy types (slimes, wolves, scorpions, night skeletons) with wander/chase/attack AI
- **Progression** — XP, levels, gold drops with magnet pickup, hearts, death & respawn
- **Gathering & crafting** — chop trees, mine rocks and crystals, pick moonherbs;
  craft potions, upgrade your sword through 4 tiers, and forge traveler armor
- **HUD** — health/stamina/XP bars, gold, inventory, quest tracker with distances,
  clock & weather, zone name, minimap with player arrow and view rectangle
- **Presentation** — canvas-drawn sprites with shadows and walk animation, depth sorting,
  particles, floating combat text, vignette, start & pause/help screens, subtle
  WebAudio sound effects (mutable), responsive to window resize, capped entity counts
  for a smooth 60 fps

## Controls

| Key | Action |
| --- | --- |
| W A S D / Arrow keys | Move |
| Shift | Sprint (uses stamina) |
| Space / J / Mouse click | Attack & harvest (click aims the swing) |
| E | Talk · gather · pick up |
| Q | Drink potion (+45 HP) |
| C | Crafting panel |
| M | Mute / unmute |
| P / Esc | Pause & help |

## Tips

- Follow the **!** and **?** markers above villagers; the quest tracker (top right)
  shows progress, and gold dots on the minimap mark quest givers.
- Night is dangerous — skeletons spawn after 18:45. The village lamps are safe,
  and resting in the village by day slowly restores health.
- Two moonherbs brew a potion; 5 wood + 3 stone upgrades your sword.
- The shrine crystals (blue diamonds on the minimap) sit at the world's far corners —
  pack potions before the trek.

---

<sub>Entered on [make.fun](https://make.fun/?ref=n2ey1qjh&utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
