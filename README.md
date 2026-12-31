# Loot Variance Mod

A MelonLoader mod for **The Long Dark** that makes finding gear more exciting and unpredictable.

## Features

### Condition Variance
Items found in containers and lying around the world (floors, shelves, tables) spawn with a much wider durability spread — from nearly destroyed to nearly brand new. Configurable min/max range.

### Story Mode Items in Survival
Unique named weapons, tools and gear from the story episodes (Barb's Rifle, the Trader's and Curator's Rifles, the Survival Knife, the Spelunker's Lamp, etc.) can now appear in containers during a Survival run.
- Rolled the first time you search a container; higher chance inside safes
- Each story item appears at most once per playthrough, even across saves and reloads
- Per-area limit (default 1) so a single region doesn't hand out the whole set
- Never in trash cans, fridges, stoves, toilets, mailboxes, first aid kits or cash registers
- Rifles, bows, the shotgun and the Down Bedroll never turn up in small containers (drawers, gloveboxes, briefcases, lunchboxes, toolboxes)
- Toggle weapons / tools / clothing independently
- **The story items require the Tales From the Far Territory DLC.** None of them exist in the base game, including the Survival Knife and Barb's, the Trader's and the Curator's Rifles.
- **Without the DLC**, rare finds from the base game are used instead, with the same chances, limits and toggles: Bear Spear, Hunting Rifle, Revolver, Survival Bow, Distress Pistol; Hunting Knife, Hatchet, Quality Tools, Magnifying Lens, Storm Lantern, Flashlight; Ballistic Vest, Military Coat, Expedition Parka, Cowichan Sweater, Combat Boots, Gauntlets
- **Not included:** Grey Mother's Boots, Jeremiah's Knife and Astrid's / Will's outfits — the game can't keep them in a Survival save, so they would disappear on reload. The Episode 5 shotgun isn't available in Survival.

### Bonus Ammo
When you are low on ammo for a weapon you carry, containers may occasionally produce a few extra rounds as a lucky find. Extra rounds go straight into your existing stack (rifles, revolvers, bows, shotgun). Rounds stored as ammo boxes count toward the low-ammo threshold.

### Survivor Cache
Rare chance to open a chest or wardrobe and find a hidden stash of survival supplies left by a previous survivor — mostly food, medicine and matches, sometimes warm clothing, rarely a tool. Every cache has a random mix of 3–5 items in varied condition.
- Separate chance sliders for chests and wardrobes
- Configurable item count range

## Installation

1. Install [MelonLoader](https://melonwiki.xyz/) for The Long Dark
2. Install [ModSettings](https://github.com/DigitalzombieTLD/ModSettings) (required dependency)
3. Drop `LootVarianceMod.dll` into your `Mods/` folder

## Configuration

All options are adjustable in-game via the **Options → Mods → Loot Variance** menu.

The list of story items already found is kept per save in `UserData/LootVarianceMod/<save>.txt`; the mod never modifies your save files.

## Requirements

- The Long Dark 2.59 or newer (checked on 2.61)
- MelonLoader 0.7+ (tested on 0.7.3)
- ModSettings 2.2+

## Building from Source

```
dotnet build --configuration Release -p:GameDir="D:\Games\TheLongDark"
```

The project builds against the assemblies of your installed game, so run the game once with MelonLoader and put `ModSettings.dll` in `Mods/` first. After a game update, rebuild to see whether any method the mod uses was removed.

Output: `bin/Release/net6.0/LootVarianceMod.dll`

## Changelog

### v1.2.7
- Fixed: after quitting to the main menu from the pause menu, a new game started without restarting The Long Dark got no survivor caches, and no story items, in containers from the places visited before

### v1.2.6
- Added: the Survivor Cache and Bonus Ammo settings and the "Max Story Items per Area" option are now translated into all supported languages
- Fixed: the mod menu was always in English when the game was set to French, Spanish or Portuguese
- Fixed: the Low-Ammo Threshold description gave the wrong default (5 instead of 10)

### v1.2.5
- Added: rare finds from the base game for players without the Tales From the Far Territory DLC. None of the story items exist in the base game, so without the DLC the feature never produced anything (thanks brandtgefahr)
- Fixed: pry bars ignored the min/max condition settings and were always found at their vanilla condition (thanks qqqbbb)
- Fixed: the periodic bonus ammo check could run while an area was still loading, before the inventory was restored, and hand out ammo you didn't need
- Fixed: the `lvm_cache` console command failed most of the time because it still rolled the cache chance
- Changed: an unavailable item is logged once per session, with a clearer message
- Changed: the project now builds against the installed game instead of the 2.51 assemblies
- Docs: corrected which items need the DLC; fixed the ModSettings link
- Checked on game version 2.61

### v1.2.4
- Fixed: compatibility with game update **2.59**. The update removed `GearItem.LoadGearItemPrefab(string)`, which the mod used to load/validate item prefabs. This produced `Method not found: 'Il2Cpp.GearItem Il2Cpp.GearItem.LoadGearItemPrefab(System.String)'` warnings and stopped survivor caches, story items and bonus ammo from spawning (thanks Varkom)
- Changed: gear is now loaded and validated through the game's own `GearItem.InstantiateGearItem(string)` path (the same one the save system uses to restore gear). Names are validated once and cached, so an unknown name (DLC / episode gear the player doesn't own) is probed and logged only once instead of on every container

### v1.2.3
- Fixed: condition variance now also applies to items lying in the world (floors, shelves, tables), not only to container loot — the game rolls those through `RollSeededGearConditionAndWeight`, which the mod didn't patch (thanks qqqbbb)
- Fixed: when starting a new game, the list of story items already found could stop being saved if the first container was opened before the game's first save, so found story items could spawn again after reloading

### v1.2.2
- Fixed: story items still didn't spawn after quitting to the main menu and starting a new game in the same session (1.2.1 only fixed part of this). The mod now reliably detects a new game and starts a fresh list of found items for it (thanks qqqbbb)

### v1.2.1
- Fixed: starting a new game in the same session reused the previous game's list of found story items, so story items could stop spawning entirely (thanks qqqbbb)
- Fixed: story items no longer spawn in first aid kits, medicine cabinets or cash registers (thanks qqqbbb)
- Changed: rifles, bows, the shotgun and the Down Bedroll no longer spawn in small containers (drawers, gloveboxes, briefcases, lunchboxes, toolboxes); knives, revolvers and lamps still can
- Fixed: bonus ammo kept coming every couple of minutes even with plenty of rounds — the game stores loose rounds as an ammo box, which the mod now counts
- Fixed: the container bonus-ammo roll now happens when you first open a container instead of on area load, when the inventory isn't fully restored yet
- Fixed: survivor caches no longer appear in cash registers; the 5 kg climbing rope was removed from the cache pool

### v1.2.0
- Fixed: story items vanished after saving and reloading — they are now spawned through the game's own `InstantiateGearItem` path (the one saves use to restore gear) and stripped of mission-object data
- Fixed: invisible models on the pickup screen when taking a story item (e.g. Cougar Claw Knife) from a container
- Fixed: survivor caches used item names that don't exist in the game, so caches were filled from the few valid ones (mostly hacksaws). New weighted pool: mostly food, medicine and matches; tools are rare
- Fixed: the mod placed items in the main menu background scene, which used up story items for the session (thanks qqqbbb)
- Fixed: bonus ammo created a separate stack every time — it now merges into the existing stack
- Changed: story items are rolled when you first search a container instead of on area load, and each one appears at most once per playthrough (persisted per save)
- Changed: story items never spawn in trash cans, fridges, stoves, toilets or mailboxes
- Removed: Grey Mother's Boots from the pool (can't be kept in a Survival save)
- Added: "Max Story Items per Area" setting (default 1)
- Added: shotgun support for bonus ammo; survivor cache contents in the log; `lvm_scan` console command

### v1.1.5
- Fixed: story items and survivor cache could spam multiple rolls onto composite world objects (e.g. vehicles, which are made of several sub-containers sharing one name/position) that share a container name and near-identical position
- Fixed: a story item's container key no longer breaks across zone reloads, so the same container isn't treated as "new" and re-rolled every time you re-enter an area
- Changed: each story item now spawns at most once per game session — including after it breaks or is lost, so you can no longer end up with two of the same story item at once. It becomes available again on your next session.

### v1.1.4
- Fixed: story items could fail to spawn on installs without the Tales From the Far Territory DLC — the mod now skips DLC-exclusive items and picks another available one instead of giving up
- Docs: noted which story items require the Tales From the Far Territory DLC

### v1.1.3
- Fixed: duplicate story items and survivor cache items appearing across zone transitions
- Fixed: all story weapons now drop independently — one of each rifle, revolver, and bow
- Fixed: story item can drop again if the previous one was broken or lost
- Removed: Jeremiah's Knife (inaccessible in game files)
- Removed: Accelerant and Flares from survivor cache pool (caused item spam)

### v1.1.2
- Fixed: dead object references accumulated in memory across zone transitions
- Fixed: prefab cache not cleared on new game load
- Optimized: gear prefabs cached after first load — fewer Unity asset lookups per container open
- Optimized: container keys use string interning to reduce allocations

### v1.1.1
- Fixed: spawned weapons/items could remain visible in the main menu scene after exiting a session
- Fixed: bonus ammo could spam dozens of stacks on zone load — now spawns at most once per zone
- Fixed: bonus ammo and story items now go directly into containers/inventory instead of being placed in the world (no more floating items or items clipping into geometry)
- Fixed: story items could appear as duplicates across save/load cycles

### v1.1.0
- Added **Survivor Cache** — rare hidden stash inside chests and wardrobes
- Added separate chance sliders for chests vs wardrobes
- Added missing Bonus Ammo settings (enable toggle, chance %, threshold)
- Fixed: bonus ammo threshold and chance were hardcoded, ignoring the settings UI
- Fixed: survivor cache item count undefined behavior when min > max
- Refactored: ammo candidate logic deduplicated

### v1.0.3
- Initial public release
- Condition variance, story items, bonus ammo

## Author

NicoriciN89
