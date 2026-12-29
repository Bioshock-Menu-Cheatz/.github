<h1>Bioshock Menu Cheatz — tabs, config and setup</h1>

[![Download Bioshock Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Stats, resources and encounter data — offline, your save, your pace.**

A trainer menu for Bioshock: stats, resources, items and quality-of-life toggles for a single-player run. Built for the second playthrough and for testing a build without farming it first.

## Tab overview

| Tab | What it covers | Options |
|---|---|---|
| 👁️ Vision & info | Markers, distance, health and last-known state | 8 |
| 🧰 Trainer controls | Health, ammo, damage, spawn and movement | 8 |
| 📈 Progression | trainer menu specifics | 8 |
| 🎛️ Menu & profiles | Profiles, hotkeys, logs, panic key | 8 |

<details>
<summary><b>👁️ Vision & info</b> — 8 options</summary>

- Distance markers in metres with a configurable cap
- Player boxes with health and armour bars
- Name labels with team and enemy colour separation
- Vehicle and emplacement markers by type
- Draw distance slider instead of one fixed range
- Item rarity colours you define yourself
- Off-screen direction arrows for threats behind you
- Skeleton rendering with joint points

</details>

<details>
<summary><b>🧰 Trainer controls</b> — 8 options</summary>

- Experience and level adjustment
- Infinite ammo with a reserve-carryover option
- One-hit kill with a per-weapon toggle
- Unlock helper for abilities and perks
- God mode toggle with a damage-type breakdown
- Time-of-day and weather control
- Currency and resource editing
- Weight and carry-limit removal

</details>

<details>
<summary><b>📈 Progression</b> — 8 options</summary>

- Unlock helper for abilities and perks
- Crafting material amounts
- Reputation and faction values
- Experience and level adjustment
- Currency and resource editing
- Skill and attribute point allocation
- Per-save profile slots
- Save backup before the first edit

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Tabs with a search box across every module
- Multi-profile slots for different playstyles
- Log rotation so long sessions stay readable
- Font size and language hints for non-English Windows
- Log viewer with severity filtering
- Menu FPS counter with a toggle
- Applied-module log so you can see what was on at the time
- Clean exit with no background process left behind

</details>

## How it works

A second playthrough is where a single-player game either opens up or becomes a chore. The menu exists for that fork: skip the grind, test an idea, look at the numbers behind an encounter, and keep the parts that are actually interesting.

The menu is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is injected into Bioshock and no game file is replaced — which is why removal is a directory delete.

## Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Bioshock and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

**After the first launch:** open the config, set the tabs you actually use, save a profile. Every session after that restores the same layout instead of asking again.

## Files on disk

```text
bioshock-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 16 GB | 32 GB |
      | GPU | GTX 1660 Super / RX 5600 XT | RTX 3070 / RX 6800 XT |

## Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add to exclusions |
| Overlay invisible | Start the menu first, then the game |
| Aim overshoots | Raise smoothing, lower FOV, add deadzone |
| Frames drop | Lower vision range, turn off skeletons |
| Nothing after a patch | Check for a refreshed build |

## Keywords

bioshock menu cheatz, bioshock menu cheats, bioshock cheat menu, bioshock mod menu, bioshock menu, bioshock cheats, bioshock hacks, bioshock cheat panel, bioshock cheat download, bioshock menu download 2026, bioshock cheats 2026, bioshock trainer, bioshock trainer download, bioshock god mode, bioshock god mode download, bioshock infinite stamina

bioshock infinite stamina download, bioshock item spawner, bioshock item spawner download, bioshock stat editor, bioshock stat editor download, bioshock save editor, bioshock save editor download, bioshock esp, bioshock esp download, bioshock teleport, bioshock teleport download, bioshock no clip, bioshock no clip download, bioshock speed hack, bioshock speed hack download, bioshock mod menu download

bioshock cheat panel download, bioshock trainer menu, bioshock trainer menu download, bioshock external trainer, bioshock external trainer download, bioshock cheat features, bioshock menu tabs, bioshock cheat overlay, bioshock external overlay, bioshock cheat config, bioshock cheat profile, bioshock menu settings, bioshock cheat guide, bioshock cheat setup, bioshock cheat tutorial, bioshock cheat not working

bioshock cheat update, bioshock cheat reddit, bioshock cheat github, bioshock cheat working, bioshock menu cheatz download, bioshock best cheats, bioshock cheat pc, bioshock cheat windows 10, bioshock cheat windows 11, bioshock cheat system requirements

[![Download Bioshock Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)
