# Version Differences

Overgeared is built for **Minecraft 1.20.1**, **1.21.1** and **26.3**, each on two loaders. The core gameplay is the same: knapping, anvils, the minigame, quality, blueprints, heating and quenching, polishing, casting, alloying and fletching. This page lists what's different.

26.3 is built from the 1.21.1 code, so unless a row says otherwise, 🟪 26.3 behaves like 🟩 1.21.1.

## At a glance

| | 🟦 1.20.1 | 🟩 1.21.1 | 🟪 26.3 |
|---|---|---|---|
| Loaders | **Forge** 47.4+ and **Fabric** (Loader 0.15+, API 0.92.1) | **NeoForge** 21.1+ and **Fabric** (Loader 0.17.2+, API 0.116.17) | **NeoForge** 26.3.0.101+ and **Fabric** (Loader 0.20+, API 0.165.2) |
| Java | 17 | 21 | 25 |
| Mod version string | `1.7.0` | `1.21.1-1.7.0` | `26.3-1.7.2` |
| Item data storage | NBT tags | Data components | Data components |
| Recipe folder | `data/*/recipes/` | `data/*/recipe/` | `data/*/recipe/` |
| Recipe ingredients | `{"item": "…"}` / `{"tag": "…"}` | `{"item": "…"}` / `{"tag": "…"}` | Plain strings: `"minecraft:stick"` / `"#c:ingots/steel"` |
| Common tags | Forge: `forge:ingots/steel`. Fabric: `c:steel_ingots` | `c:ingots/steel` | `c:ingots/steel` |
| Recipe viewers | JEI | JEI **and EMI** | JEI |
| Config format | Forge: TOML. Fabric: **JSON** | TOML on both loaders | TOML on both loaders |
| In-game config screen | Forge only | None (edit the file) | None (edit the file) |
| Copper tools and armor | Overgeared's own (`overgeared:copper_*`) | Overgeared's own (`overgeared:copper_*`) | **Vanilla** (`minecraft:copper_*`) |
| Spears | – | – | ✅ Stone, copper, iron, golden, **steel** and diamond |
| Guide book | – | – | ✅ |

---

## Gameplay differences

### Forging controls
- **🟦 1.20.1:** You always sneak and right-click to start and cancel forging.
- **🟩 1.21.1 and 🟪 26.3:** New option `requireCrouchForForgingGrinding` (default `true`). When it's `false`, a plain right-click starts forging and right-clicking somewhere other than the anvil cancels it. The same option controls sneaking for grindstone polishing.

### Heated items
- **All versions:** The tooltip shows a *"Cools in Xs"* countdown.
- **🟩 1.21.1 and 🟪 26.3:** Heated items also cool while **stored in containers**, except block entities in `coolingBlockEntityBlacklist` (Furnace and Blast Furnace by default). Players in Creative mode don't burn.

### Diamond gear
- **All versions:** The vanilla `minecraft:diamond_*` crafting recipes are disabled. You make diamond tools and armor by upgrading steel gear at a smithing table.
- **🟦 1.20.1:** The upgrades replace the vanilla recipes under the `minecraft:diamond_*` IDs.
- **🟩 1.21.1 and 🟪 26.3:** The upgrades are **separate** recipes (`overgeared:steel_*_to_diamond_*`).
- **🟪 26.3:** The Steel Spear upgrades to the Diamond Spear the same way.

### Copper gear (🟪 26.3)
- Vanilla 26.3 has its own copper tools, armor and nugget, so Overgeared's `overgeared:copper_*` versions were removed. Copper forging and casting make the vanilla items.
- Old `overgeared:copper_*` items turn into the vanilla ones when you load an existing world.
- Copper tools can mine iron ore (stone < copper < iron).
- Vanilla's copper blast-furnace recipes are disabled because they conflicted with heated copper.

### Spears (🟪 26.3)
- **Stone Spear Heads** are knapped. **Copper, iron, golden and steel spear heads** are forged or cast, and melt back into nuggets.
- A spear head and a stick make the spear (shapeless).
- The new **Steel Spear** upgrades to the Diamond Spear at the smithing table.
- `spear` is a default blueprint type (`availableToolTypes`) and casting type (`castingToolTypes`, 10 nuggets).

### Vanilla arrows
- **🟩 1.21.1 and 🟪 26.3** replace the vanilla `minecraft:arrow` crafting recipe with a Fletching Station recipe (flint, stick and feather make 4 arrows, plus tipped and lingering variants).
- **🟦 1.20.1** leaves the vanilla arrow recipe alone. The fletching station only adds new arrows.

### Casting
- **All versions:** Add materials to a cast by right-clicking, or by putting the cast and materials together in a **crafting grid** (`overgeared:crafting_cast`).
- **🟩 1.21.1 and 🟪 26.3:** Casts are named after their type (*"Clay Sword Cast"*), and unfired casts show *"Fire in a furnace before use"*.

### Mob drop quality
- **🟦 1.20.1:** Includes the equipment a mob was holding or wearing.
- **🟩 1.21.1 and 🟪 26.3:** Covers entity loot tables, and needs `enableLootQuality` to be on.

### Villagers and loot (🟪 26.3)
- Villager trades are **data-driven** (`data/overgeared/villager_trade/`, hooked in through the `minecraft:villager_trade` tags), and can still roll quality and blueprints.
- Steel ingots and the Diamond Upgrade Smithing Template can be found in **trial chamber vaults** (more often in ominous vaults) and **abandoned camp** chests.

### Guide book (🟪 26.3)
- Every player gets an **Overgeared guide book** the first time they join a world. `/overgeared guide` gives another copy, and `giveGuideBookOnFirstJoin` turns the automatic one off.

### Anvil distance
- **🟩 1.21.1 and 🟪 26.3:** Setting `maxAnvilDistance` to `0` turns the distance check off.

### Arrows and potions
- **🟩 1.21.1 and 🟪 26.3** add names for the 1.21 potion effects on arrows: *Wind Charging*, *Weaving*, *Oozing* and *Infestation*.

---

## Configuration differences

| Key | 🟦 1.20.1 | 🟩 1.21.1 | 🟪 26.3 |
|---|---|---|---|
| `enableCreativeTabItems` | ✅ (`true`) | ❌ removed | ❌ removed |
| `requireCrouchForForgingGrinding` | ❌ | ✅ (`true`) | ✅ (`true`) |
| `giveGuideBookOnFirstJoin` | ❌ | ❌ | ✅ (`true`) |
| `coolingBlockEntityBlacklist` | ❌ | ✅ | ✅ |
| `qualityBreakBlacklist` | ✅ | ✅ | ❌ (use the `broken_blacklist` datapack folder) |
| `materialTypes` | ✅ | ❌ removed | ❌ removed |
| `max_uses` / `enableAnvilToStone` (stone anvil) | ✅ | ❌ moved to the anvil tier file (`max_uses`, `fall_block`) | ✅ |
| `availableToolTypes` / `castingToolTypes` defaults | No `spear` | No `spear` | Include `spear` |
| `materialSetting` tags | Forge: `#forge:ingots/…`. Fabric: `#c:…_ingots` | `#c:ingots/…` | `#c:ingots/…` |
| Knapping chance keys | Labeled as datapack **fallbacks** | Plain values | Plain values |
| File names | Forge: `overgeared-common.toml` / `-client.toml`. Fabric: `overgeared-server.json` / `-client.json` | `overgeared-common.toml` / `overgeared-client.toml` (both loaders, reloaded when saved) | Same as 1.21.1 |

🟪 **26.3:** If you're bringing over an older config where you changed `availableToolTypes` or the tool durability list, your values are kept as they are. Add `spear` to both by hand to get spear blueprints and durability.

See [[Configuration]] for every key.

---

## Datapack and recipe format differences

| | 🟦 1.20.1 | 🟩 1.21.1 | 🟪 26.3 |
|---|---|---|---|
| Recipe folder | `recipes/` | `recipe/` | `recipe/` |
| Advancement folder | `advancements/` | `advancement/` | `advancement/` |
| Result stack | `{"item": "…"}` | `{"id": "…"}` | `{"id": "…"}` |
| Ingredients | `{"item": "…"}` or `{"tag": "…"}` | `{"item": "…"}` or `{"tag": "…"}` | `"minecraft:stick"` or `"#c:ingots/steel"` |
| Forging `need_quenching` default | `true`, except armor results (`false`) | `true` for everything | `true` for everything |
| Forging `result_failed` default | Same as `result` | Empty | Empty |
| Forging `group` field | Supported | Not used | Not used |
| Fletching ingredients | Nested inside `"material": {tip, shaft, feather}` | Top-level `tip`, `shaft`, `feather`, plus an optional `potion` | Same as 1.21.1 |
| Fletching potion results | `"tag"` field on the result | `tipped_tag` / `lingering_tag` fields | Same as 1.21.1 |
| Extra cooking types | `nbt_add_smelting`, `nbt_add_blasting`, `nbt_add_campfire_cooking` | `campfire_heating` | `campfire_heating` |
| Other recipe types | – | – | `dragon_breath_brewing`, `disabled` (turns a recipe off) |
| Villager trades | Code | Code | `villager_trade/` datapack folder |
| `vs_mass` folder | Included (Valkyrien Skies) | – | – |

Data folders that work the same in all versions: `quality_attributes`, `rock_interactions`, `knapping_resources`, `blueprint_tooltypes`, `casting_tooltypes`, `material_settings`, `durability_blacklist`, `grinding_blacklist` and `broken_blacklist`.

See [[Datapacks and Recipes]] for examples.

---

## Compatibility differences

| Mod | 🟦 1.20.1 | 🟩 1.21.1 | 🟪 26.3 |
|---|---|---|---|
| JEI | Forge and Fabric | NeoForge and Fabric | NeoForge and Fabric |
| EMI | – | NeoForge and Fabric | – |
| Curios | Forge | – | – |
| Accessories | Forge and Fabric | – | – |
| Valkyrien Skies | Forge and Fabric | – | – |
| Sable | – | NeoForge and Fabric | – |
| Polymorph | – | NeoForge | – |
| Advanced Loot Info | – | NeoForge | – |
| KubeJS | Forge and Fabric | NeoForge | – (use ModJS) |
| ModJS | – | – | NeoForge |
| Cinematic Interactions | – | – | Fabric |

🟪 **26.3:** EMI, KubeJS, Polymorph, Accessories, Sable, Advanced Loot Info and the forging recipe book are turned off until those mods support 26.3. On NeoForge, ModJS covers what KubeJS did.

See [[Mod Compatibility]].

---

## Loader differences within a version

### 🟦 1.20.1: Forge vs Fabric
| | Forge | Fabric |
|---|---|---|
| Config | TOML and the in-game config screen (with blacklist editor) | JSON file only |
| Curios | ✅ | – |
| Loot quality | Global loot modifier | Loot function |
| Common tags | `forge:ingots/steel` | `c:steel_ingots` |
| Everything else | Same | Same |

### 🟩 1.21.1: NeoForge vs Fabric
| | NeoForge | Fabric |
|---|---|---|
| Config | Shared TOML | Shared TOML |
| Polymorph, Advanced Loot Info | ✅ | – |
| Loot quality | Global loot modifier | Loot table mixin |
| Everything else | Same | Same |

### 🟪 26.3: NeoForge vs Fabric
| | NeoForge | Fabric |
|---|---|---|
| Config | Shared TOML | Shared TOML |
| Loot quality | Global loot modifier | Loot table mixin |
| Everything else | Same | Same |

## Worlds and saves

Item data moved from NBT to data components between 1.20.1 and 1.21.1. Overgeared doesn't include a converter between its 1.20.1 and 1.21.1 data, so **back up your world before upgrading**. Forged items may lose their quality, blueprint progress or cast contents.

🟪 **26.3:** When you load a world from an earlier version, old `overgeared:copper_*` tools, armor and nuggets turn into the vanilla copper items. Back up your world before upgrading anyway.
