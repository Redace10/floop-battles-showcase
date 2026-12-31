# Floop Battles

> A **Battle Cats-style 2D lane-defense strategy game** built for Android in **Godot 4.8** and **GDScript**, featuring elemental counters, three-layer combat (Ground, Flying, Underground), 4 campaign chapters, gacha heroes, and multi-phase boss battles.

![Floop Battles Main Menu](images/main_menu.png)

> [!NOTE]
> This is the public showcase repository for **Floop Battles**. The full game source code and project files live in a private repository.

---

## Screenshots

### Lane Combat & Boss Battles
| Daylight Skirmish (`Stage 1-1 — Sunny Meadow`) | Citadel Boss Fight (`Stage 1-7 — Ooze Stronghold`) |
| :---: | :---: |
| ![Sunny Meadow Battle](images/battle_meadow.png) | ![Ooze Stronghold Boss Battle](images/battle_boss.png) |

### Campaign Map & Squad Management
| 4-Chapter World Map (`28 Stages`) | Upgrades & 8-Slot Team Builder |
| :---: | :---: |
| ![World Map](images/stage_map.png) | ![Upgrades and Team](images/upgrades_menu.png) |

### Gacha Summons & Bestiary
| Hero Legends Capsule (`19 Gacha Heroes`) | Hunter's Log (`20 Enemy & Boss Entries`) |
| :---: | :---: |
| ![Floop Gacha](images/gacha_menu.png) | ![Hunter's Log](images/hunters_log.png) |

---

## Overview

In **Floop Battles**, you command an army of **Floops** and summonable **Heroes** defending your base on the left against waves of invading **Bloops** and towering **Bosses** marching from the right. Manage a live in-battle wallet economy, build an 8-unit squad tailored to each stage's threats, exploit elemental weaknesses, and crush the enemy stronghold before yours falls.

---

## Key Features

### Campaign — 4 Chapters & 28 Stages
Progress across a visual world map with escalating wave scripts, mid-bosses, chapter final bosses, and Gem clear milestones:

| Chapter | Name | Focus |
| :---: | :--- | :--- |
| **1** | **Meadow Invasion** | Lane-defense fundamentals, wallet upgrades, and your first boss showdown. |
| **2** | **Elemental Trials** | Master the elemental wheel (`Fire > Leaf > Rock > Ice`) and a final boss that resists all elements except pure **Floop**. |
| **3** | **Tactician's Gauntlet** | Range vs. frontline timing against burst-pattern bosses with punish windows. |
| **4** | **Sky & Cavern** | Multi-layer warfare requiring **Flying** / **Anti-Air** and **Underground** counters. |

### Tactical Combat Systems
- **Elemental Advantage Wheel:** `Fire → Leaf → Rock → Ice → Fire`
  - Strong matchups deal **2.0× damage** and **2.0× knockback**; weak matchups deal **0.5×**.
  - Pure **Floop** and **Bloop** units stay neutral—essential when facing elemental-resistant sovereign bosses.
- **Three-Layer Battlefield:**
  - **Ground** — Core frontline brawlers, tanks, and ranged attackers.
  - **Flying** — Swoop over ground melee; only **Flying** or **Ranged Anti-Air** units can intercept them.
  - **Underground** — Burrow beneath the lane; require **Underground** fighters to stop them.
- **Knockback, Poise & Range Dynamics:** Per-unit knockback power/vulnerability, single-target vs. area attacks, projectile units, and custom hit VFX.
- **Signature Boss Mechanics:** 8 distinct bosses (*Toxic Ooze, Shadow Gargoyle, Venom Centipede, Crimson Behemoth, Six-Arm Titan, Iron Furnace Mech, Frost Leviathan,* and *Bloop Hydra*), including multi-hit **Rage Burst + cooldown** windows and anti-elemental shields.
- **Animated Sprite Sheets:** 4×3 frame-synced animations (walk, windup/impact attack frames, and knockback states).

### Roster, Gacha & Meta-Progression
- **38 Playable Units:** 3 Starters, 16 Cash-unlockable Floops, and **19 exclusive Gacha Heroes** across Common, Rare, and Super Rare tiers.
- **20 Enemy Types:** 12 regular Bloop variants + 8 campaign bosses.
- **8-Slot Loadout & Unit Upgrades:** Level units up to **Level 10** using Cash earned from battles; build custom squads per stage.
- **Hero Legends Capsule (Gacha):** Spend Gems on single pulls (30 Gems) or 5× multi-pulls (135 Gems); duplicate heroes grant **+1 Power Level** and bonus Cash.
- **Hunter's Log:** Unlockable enemy bestiary tracking encountered foes with tactical tips, lore, and daily-life quirks.
- **Energy, Audio & Persistence:** Regenerating stage energy (100 max), lifetime stats tracking, custom BGM (menu, battle, boss) + 13 combat/UI SFX, and automatic local save persistence.

---

## Architecture & Tech Stack

- **Engine:** Godot 4.8 (Standard) — Mobile renderer (`ETC2/ASTC` texture compression)
- **Language:** 100% **GDScript** (no C# / GDExtension dependencies)
- **Target Platform:** Android mobile landscape (**1280×720**, `canvas_items` scaling, touch-friendly HUD)
- **Data-Driven Content:** All unit stats, elemental rules, combat layers, sprite sheet configs, 28 stage wave definitions, and gacha drop tables are externalized in JSON (`data/units.json`, `data/stages.json`, `data/gacha.json`) rather than hardcoded in scenes.

---

## Project Status

Actively in development — core loop, 4-chapter campaign, gacha & upgrade systems, Hunter's Log, audio, and Android APK packaging are implemented, with ongoing boss animation polish and balance tuning.
