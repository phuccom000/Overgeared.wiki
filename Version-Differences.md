# Version Differences

Overgeared is built for **Minecraft 1.20.1** and **Minecraft 1.21.1**, each on two loaders. The core gameplay is the same: knapping, anvils, the minigame, quality, blueprints, heating and quenching, polishing, casting, alloying and fletching. This page lists what's different.

## At a glance

| | 🟦 1.20.1 | 🟩 1.21.1 |
|---|---|---|
| Loaders | **Forge** 47.4+ and **Fabric** (Loader 0.15+, API 0.92.1) | **NeoForge** 21.1+ and **Fabric** (Loader 0.17.2+, API 0.116.17) |
| Java | 17 | 21 |
| Mod version string | `1.7.0` | `1.21.1-1.7.0` |
| Item data storage | NBT tags | Data components |
| Recipe folder | `data/*/recipes/` | `data/*/recipe/` |
| Common tags | `forge:` | `c:` |
| Recipe viewers | JEI | JEI **and EMI** |
| Config format | Forge: TOML. Fabric: **JSON** | TOML on both loaders |
| In-game config screen | Forge only | None (edit the file) |

---

## Gameplay differences

### Forging controls
- **🟦 1.20.1:** You always sneak and right-click to start and cancel forging.
- **🟩 1.21.1:** New option `requireCrouchForForgingGrinding` (default `true`). When it's `false`, a plain right-click starts forging and right-clicking somewhere other than the anvil cancels it. The same option controls sneaking for grindstone polishing.

### Heated items
- **🟦 1.20.1:** The tooltip shows a *"Cools in Xs"* countdown.
- **🟩 1.21.1:** No countdown. Heated items also cool while **stored in containers**, except block entities in `coolingBlockEntityBlacklist` (Furnace and Blast Furnace by default). Players in Creative mode don't burn.

### Diamond gear
- **🟦 1.20.1:** The vanilla `minecraft:diamond_*` recipes are **replaced** with smithing-table upgrades from steel. Upgrading is the only way to make diamond tools and armor.
- **🟩 1.21.1:** The upgrades are added as **separate** recipes (`overgeared:steel_*_to_diamond_*`). The vanilla `minecraft:diamond_*` recipes aren't overridden by the mod's data.

### Vanilla arrows
- **🟩 1.21.1** replaces the vanilla `minecraft:arrow` crafting recipe with a Fletching Station recipe (flint, stick and feather make 4 arrows, plus tipped and lingering variants).
- **🟦 1.20.1** leaves the vanilla arrow recipe alone. The fletching station only adds new arrows.

### Casting
- **🟦 1.20.1:** You can add materials to a cast by putting the cast and materials together in a **crafting grid** (`overgeared:crafting_initial_cast`), or by right-clicking.
- **🟩 1.21.1:** Add materials by right-clicking only. No grid recipe ships by default.
- **🟩 1.21.1:** Casts are named after their type (*"Clay Sword Cast"*), and unfired casts show *"Fire in a furnace before use"*.

### Mob drop quality
- **🟦 1.20.1:** Includes the equipment a mob was holding or wearing.
- **🟩 1.21.1:** Covers entity loot tables, and needs `enableLootQuality` to be on.

### Anvil distance
- **🟩 1.21.1:** Setting `maxAnvilDistance` to `0` turns the distance check off.

### Arrows and potions
- **🟩 1.21.1** adds names for the 1.21 potion effects on arrows: *Wind Charging*, *Weaving*, *Oozing* and *Infestation*.

---

## Configuration differences

| Key | 🟦 1.20.1 | 🟩 1.21.1 |
|---|---|---|
| `enableCreativeTabItems` | ✅ (`true`) | ❌ removed |
| `requireCrouchForForgingGrinding` | ❌ | ✅ (`true`) |
| `coolingBlockEntityBlacklist` | ❌ | ✅ |
| `qualityBreakBlacklist` | ✅ | ❌ (use the `broken_blacklist` datapack folder) |
| `materialTypes` | ✅ | ❌ removed |
| `perfectMaxUse` default | `40` | `50` |
| `materialSetting` tags | `#forge:…` | `#c:…` |
| Knapping chance keys | Labeled as datapack **fallbacks** | Plain values |
| File names | Forge: `overgeared-common.toml` / `-client.toml`. Fabric: `overgeared-server.json` / `-client.json` | `overgeared-common.toml` / `overgeared-client.toml` (both loaders, reloaded when saved) |

See [[Configuration]] for every key.

---

## Datapack and recipe format differences

| | 🟦 1.20.1 | 🟩 1.21.1 |
|---|---|---|
| Recipe folder | `recipes/` | `recipe/` |
| Advancement folder | `advancements/` | `advancement/` |
| Result stack | `{"item": "…"}` | `{"id": "…"}` |
| Forging `need_quenching` default | `true`, except armor results (`false`) | `true` for everything |
| Forging `result_failed` default | Same as `result` | Empty |
| Forging `group` field | Supported | Not used |
| Fletching ingredients | Nested inside `"material": {tip, shaft, feather}` | Top-level `tip`, `shaft`, `feather`, plus an optional `potion` |
| Fletching potion results | `"tag"` field on the result | `tipped_tag` / `lingering_tag` fields |
| `crafting_initial_cast` recipe file | Included | Serializer only, no recipe file |
| Extra cooking types | `nbt_add_smelting`, `nbt_add_blasting`, `nbt_add_campfire_cooking` | `campfire_heating` |
| `vs_mass` folder | Included (Valkyrien Skies) | – |

Data folders that work the same in both: `quality_attributes`, `rock_interactions`, `knapping_resources`, `blueprint_tooltypes`, `casting_tooltypes`, `material_settings`, `durability_blacklist`, `grinding_blacklist` and `broken_blacklist`.

See [[Datapacks and Recipes]] for examples.

---

## Compatibility differences

| Mod | 🟦 1.20.1 | 🟩 1.21.1 |
|---|---|---|
| JEI | Forge and Fabric | NeoForge and Fabric |
| EMI | – | NeoForge and Fabric |
| Curios | Forge | – |
| Accessories | Forge and Fabric | – |
| Valkyrien Skies | Forge and Fabric | – |
| Sable | – | NeoForge and Fabric |
| Polymorph | – | NeoForge |
| Advanced Loot Info | – | NeoForge |

See [[Mod Compatibility]].

---

## Loader differences within a version

### 🟦 1.20.1: Forge vs Fabric
| | Forge | Fabric |
|---|---|---|
| Config | TOML and the in-game config screen (with blacklist editor) | JSON file only |
| Curios | ✅ | – |
| Loot quality | Global loot modifier | Loot function |
| Everything else | Same | Same |

### 🟩 1.21.1: NeoForge vs Fabric
| | NeoForge | Fabric |
|---|---|---|
| Config | Shared TOML | Shared TOML |
| Polymorph, Advanced Loot Info | ✅ | – |
| Loot quality | Global loot modifier | Loot table mixin |
| Everything else | Same | Same |

## Worlds and saves

Item data moved from NBT to data components between versions. Overgeared doesn't include a converter between its 1.20.1 and 1.21.1 data, so **back up your world before upgrading**. Forged items may lose their quality, blueprint progress or cast contents.
