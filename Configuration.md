# Configuration

## Config files

| Version / Loader | Server/common config | Client config | In-game editor |
|---|---|---|---|
| 🟦 1.20.1 **Forge** | `config/overgeared-common.toml` | `config/overgeared-client.toml` | ✅ Mods → Overgeared → Config (includes a blacklist editor) |
| 🟦 1.20.1 **Fabric** | `config/overgeared-server.json` | `config/overgeared-client.json` | ❌ Edit the file |
| 🟩 1.21.1 **NeoForge** | `config/overgeared-common.toml` | `config/overgeared-client.toml` | ❌ Edit the file |
| 🟩 1.21.1 **Fabric** | `config/overgeared-common.toml` | `config/overgeared-client.toml` | ❌ Edit the file |
| 🟪 26.3 **NeoForge** | `config/overgeared-common.toml` | `config/overgeared-client.toml` | ❌ Edit the file |
| 🟪 26.3 **Fabric** | `config/overgeared-common.toml` | `config/overgeared-client.toml` | ❌ Edit the file |

On 1.21.1 and 26.3 both loaders use the same TOML format, and the files are watched and reloaded when you save them. On 🟦 Fabric 1.20.1 the keys are the same, but the file is JSON.

The smithing anvil tiers have their own file, `config/overgeared-anvil-tiers.json`, on every version and loader. See [Anvil Tiers](#anvil-tiers) below.

Values marked **🟦**, **🟩** or **🟪** exist only in those versions (🟩🟪 means 1.21.1 and 26.3, 🟦🟩 means 1.20.1 and 1.21.1). Everything else is in all of them.

---

## General Configs
| Key | Default | Description |
|---|---|---|
| `enableModTooltips` | `true` | Show the mod's custom tooltips |
| `enableCreativeTabItems` 🟦 | `true` | Also add the mod's items to vanilla creative tabs |
| `requireCrouchForForgingGrinding` 🟩🟪 | `true` | Require sneaking to start or cancel forging and grindstone polishing |
| `giveGuideBookOnFirstJoin` 🟪 | `true` | Give each player the Overgeared guide book the first time they join a world (`/overgeared guide` gives another copy) |

## Anvil Conversion
| Key | Default | Description |
|---|---|---|
| `enableStoneToAnvil` | `true` | Sneak and right-click stone with a hammer to make a Stone Smithing Anvil |
| `enableAnvilToSmithing` | `true` | Sneak and right-click a vanilla anvil to make a Smithing Anvil |
| `enableBlueprintForging` | `true` | Require blueprints for higher quality |
| `enableTieredHammerForging` | `false` | Anvils only accept hammers of their tier (`hammer_tag` in the tier file) |

`enableTierA` and `enableTierB` are gone. Tier A and Tier B are now turned on with `enabled` in the [anvil tier file](#anvil-tiers), which takes its first values from these old options.

## Anvil Tiers
`config/overgeared-anvil-tiers.json` lists the smithing anvil tiers, lowest first. Each tier gets its own anvil block, so this file is read **once at startup** (restart after changing it) and **must be the same on the server and every client**. It's created with these defaults:

```json
[
  { "id": "stone", "enabled": true, "blueprint": false },
  { "id": "iron", "enabled": true, "blueprint": true },
  { "id": "tier_a", "aliases": ["above_a"], "enabled": false, "blueprint": true },
  { "id": "tier_b", "aliases": ["above_b"], "enabled": false, "blueprint": true }
]
```

| Field | Default | Description |
|---|---|---|
| `id` | required | Tier name (`a-z`, `0-9`, `_`). The anvil block is `overgeared:<id>_smithing_anvil`. |
| `aliases` | none | Other names forging recipes can use in `tier` |
| `enabled` | `true` | Show the anvil in the creative tab and recipe viewers, and allow building it from base blocks |
| `blueprint` | `true` (`false` for stone) | The anvil has a blueprint slot |
| `hammer_tag` | `overgeared:<id>_smithing_hammers` | Accepted hammers when `enableTieredHammerForging` is on |
| `base_tag` | `overgeared:<id>_anvil_bases` | Blocks that turn into this anvil |
| `max_uses` 🟩 | `0` (`64` for stone) | Crafts before the anvil breaks (`0` means never) |
| `fall_block` 🟩 | none (`minecraft:cobblestone` for stone) | Block the anvil turns into after falling (`""` means it lands as itself) |

`stone` and `iron` are always present (only disable them). Invalid entries are skipped and logged. New tiers need assets and data from a resource pack and datapack. See [Smithing Anvils](Smithing-Anvils#adding-a-tier).

## Stone Smithing Anvil 🟦🟪
On 🟩 1.21.1 these moved into the [anvil tier file](#anvil-tiers) as `max_uses` and `fall_block`, and are copied over from your old config the first time.

| Key | Default | Description |
|---|---|---|
| `max_uses` | `64` | Crafts before it breaks (`0` means it never breaks) |
| `enableAnvilToStone` | `true` | Turns into cobblestone after falling |

## Heated Items
| Key | Default | Description |
|---|---|---|
| `heatedItemCooldownTicks` | `1200` | Ticks before a heated item cools by itself |
| `coolingBlockEntityBlacklist` 🟩🟪 | `["minecraft:furnace", "minecraft:blast_furnace"]` | Block entities whose contents don't cool |

## Arrow Fletching Settings
| Key | Default | Description |
|---|---|---|
| `enableFletchingRecipes` | `true` | Fletching station, its recipes and its tab |
| `enableDragonBreathRecipe` | `true` | Brewing recipe for Dragon's Breath |
| `enableTipping` | `true` | Tip arrows by hand with potions |
| `enableUpgradeArrowTipping` | `true` | Allow tipping iron, steel and diamond arrows |
| `maxPotionTipping` | `8` | Arrows per potion bottle |

## Minigame Common Settings
| Key | Default | Description |
|---|---|---|
| `enableMinigame` | `true` | The forging minigame |
| `ingredientsDefineQuality` | `true` | Result quality can't be better than the best ingredient |
| `masterQualityChance` | `0.05` | Chance for a Perfect result to become Master |
| `masterFromIngredientChance` | `0.5` | Chance for a Master ingredient to give a Master result |
| `maxAnvilDistance` | `100` | Distance before the minigame resets (🟩🟪 `0` turns the check off) |
| `enableAuthorTooltips` | `true` | Add "Made by &lt;player&gt;" |
| `perfectQualityScore` | `0.9` | Minimum score for Perfect |
| `expertQualityScore` | `0.6` | Minimum score for Expert |
| `wellQualityScore` | `0.3` | Minimum score for Well |

### Minigame difficulty profiles
Each section has the keys `zoneStartingSize`, `zoneShrinkFactor`, `minPerfectZone`, `arrowSpeed`, `arrowSpeedIncrease` and `maxArrowSpeed`.

| Section | Starting zone | Shrink | Min perfect | Speed | +Speed per hit | Max speed |
|---|---|---|---|---|---|---|
| Default (No Blueprint) | 20 | 0.9 | 8 | 2.0 | 0.6 | 8.0 |
| Poorly Forged | 30 | 0.9 | 15 | 1.5 | 0.5 | 4.0 |
| Well Forged | 20 | 0.8 | 12 | 2.0 | 0.7 | 5.0 |
| Expertly Forged | 18 | 0.8 | 10 | 2.5 | 0.85 | 6.0 |
| Perfectly Forged | 15 | 0.8 | 10 | 3.0 | 1.0 | 7.0 |
| Masterwork | 12 | 0.7 | 8 | 3.5 | 1.2 | 8.0 |

## Durability & Grinding
| Key | Default | Description |
|---|---|---|
| `durability` | `1.0` | Global durability multiplier |
| `base_durability_blacklist` | flint and steel, … | Items or `#tags` skipped by the multiplier |
| `grindingToggle` | `true` | Repair durability on a grindstone |
| `grindingBlacklist` | elytra, wooden tongs, clay tool cast | Items or `#tags` that can't be repaired by grinding |
| `durabilityReduce` | `0.05` | Max-durability loss per grind |
| `damageRestore` | `0.1` | Durability restored per grind |

## Quality Failure Chances
| Key | Default |
|---|---|
| `failOnWellQualityChance` | `0.1` |
| `failOnExpertQualityChance` | `0.05` |

(A Poor result always fails if the recipe has a `result_failed`.)

## Blueprint & Tool Types
| Key | Default | Description |
|---|---|---|
| `availableToolTypes` | `sword, axe, pickaxe, shovel, hoe` (🟪 also `spear`) | Blueprint types. Add a `tooltype.overgeared.<id>` translation for each new one. |
| `hiddenToolTypes` | `[]` | Types that exist but don't show in the Drafting Table |
| `expertAboveIncreaseBlueprintToggle` | `true` | Only Expert or better counts toward blueprint progress |
| `perfectBlueprintUpgradeToMaster` | `false` | Allow Perfect blueprints to reach Master |
| `perfectMaxUse` | `40` | Uses from Perfect to Master |
| `expertMaxUse` | `20` | Uses from Expert to Perfect |
| `wellMaxUse` | `10` | Uses from Well to Expert |
| `poorMaxUse` | `5` | Uses from Poor to Well |

## Durability Bonuses / Mining Speed Bonuses
| Quality | Durability (`<q>DurabilityBonus`) | Mining speed (`<q>MiningSpeedBonus`) |
|---|---|---|
| master | 1.6 | 1.5 |
| perfect | 1.5 | 1.3 |
| expert | 1.3 | 1.15 |
| well | 1.0 | 1.0 |
| poor | 0.7 | 0.7 |

## Item Break Chance
| Key | Default |
|---|---|
| `enableQualityBreakSystem` | `true` |
| `qualityBreakBlacklist` 🟦🟩 | flint and steel, clay tool cast |
| `breakChancePoor` | `1.0` |
| `breakChanceWell` | `0.5` |
| `breakChanceExpert` | `0.25` |
| `breakChancePerfect` | `0.0` |
| `breakChanceMaster` | `0.0` |

## Knapping Settings
| Key | Default | Description |
|---|---|---|
| `useFlintGetRock` | `true` | Flint on stone gives rocks |
| `rockDroppingChance` | `0.1` | Rock drop chance |
| `flintBreakingChance` | `0.1` | Flint break chance |

On 🟦 1.20.1 these are explicitly **fallbacks** used only when no `rock_interactions` datapack entry loads. The default datapack values are 0.30 and 0.15.

## Loot Quality
| Key | Default |
|---|---|
| `enableLootQuality` | `true` |
| `enableMobDropQuality` | `true` |
| `weightPoorQuality` | `50` |
| `weightWellQuality` | `30` |
| `weightExpertQuality` | `10` |
| `weightPerfectQuality` | `5` |
| `weightMasterQuality` | `1` |

## Casting
| Key | Default | Description |
|---|---|---|
| `castingToggle` | `true` | Turn casting on or off |
| `firedCastDurability` | `5` | Uses of a Clay Tool Cast |
| `castingToolTypes` | `[sword,18] [pickaxe,27] [axe,27] [shovel,9] [hoe,18] [hammer,18]` (🟪 also `[spear,10]`) | `[tool_type, capacity in nuggets]` |
| `materialTypes` 🟦 | `iron, gold, copper, steel` | Valid casting materials |
| `materialSetting` | iron, gold, copper, steel and silver nuggets, ingots and blocks | `[item_or_#tag, material, value]`. 🟦 Forge uses `#forge:ingots/…`, 🟦 Fabric `#c:…_ingots`, 🟩🟪 `#c:ingots/…` |

---

## Client config
| Section | Key | Default | Description |
|---|---|---|---|
| Minigame Config | `overlayHeight` | `55` | Vertical position of the minigame HUD |
| Minigame Config | `PopupVisible` | `true` | Show PERFECT, GOOD and MISS popups |
| Anvil Config | `enableRecipeBookAnvils` | `true` | Recipe book button on smithing anvils |
