# Quality

Forged items and parts carry one of five quality levels:

| Quality | Tooltip | Color | Durability × | Mining speed × | Break chance at 0 durability |
|---|---|---|---|---|---|
| **Poor** | Poorly Forged | Red | 0.7 | 0.7 | 100% |
| **Well** | Well Forged | Yellow | 1.0 | 1.0 | 50% |
| **Expert** | Expertly Forged | Blue | 1.3 | 1.15 | 75% |
| **Perfect** | Perfectly Forged | Gold | 1.5 | 1.3 | 0% |
| **Master** | Masterwork | Light purple | 1.6 | 1.5 | 0% |

All of these numbers are defaults and can be changed in the [[Configuration]] (*Durability Bonuses*, *Mining Speed Bonuses*, *Item Break Chance*).

## Attribute bonuses

Quality also changes item attributes. The defaults come from datapack files in `data/overgeared/quality_attributes/`:

| Attribute | Applies to | Poor | Well | Expert | Perfect | Master |
|---|---|---|---|---|---|---|
| Attack damage | Weapons | −1 | 0 | +1.5 | +2 | +3 |
| Armor | All items | −1 | 0 | +1 | +1.5 | +2 |
| Armor toughness | All items | −0.5 | 0 | +0.5 | +1 | +1.5 |
| Attack speed | Weapons | −0.5 | 0 | +0.25 | +0.5 | +1 |

You can add or replace these with your own files. See [Datapacks and Recipes](Datapacks-and-Recipes#quality-attributes).

## Breaking at zero durability

When the quality break system is on (`enableQualityBreakSystem`), an item that hits 0 durability rolls its quality's break chance:

- If the roll succeeds, the item breaks as usual.
- If it doesn't, the item survives at 0 durability as a **Broken** item and **drops one quality level**. A Broken item stops giving its attribute bonuses until you repair it, for example on a grindstone (see [[Grinding and Polishing]]) or in a vanilla anvil.

Items without a quality use the **Well** break chance.

You can exempt items from this in the config (🟦🟩 1.20.1 and 1.21.1 only, `qualityBreakBlacklist`) or with the `broken_blacklist` datapack folder (all versions).

## How quality passes along

- **Part to tool.** When you craft a head with a stick, the tool takes the head's quality and maker.
- **Ingredients to result.** With `ingredientsDefineQuality`, a forge result can't be better than its best ingredient.
- **Tool to cast.** A clay cast made from a tool part keeps that part's quality, **one level lower**. See [[Casting]].
- **Unpolished heat penalty.** Polishing a part while it's still Heated drops it one quality level.

## Quality from loot, mobs and villagers

When `enableLootQuality` is on, tools, weapons and armor found in **loot chests** roll a random quality using these weights:

| Poor | Well | Expert | Perfect | Master |
|---|---|---|---|---|
| 50 | 30 | 10 | 5 | 1 |

`enableMobDropQuality` extends this to **mob drops**. On 🟦 1.20.1 that includes equipment the mob was holding or wearing. On 🟩 1.21.1 and 🟪 26.3 it covers entity loot tables.

Weaponsmiths, toolsmiths and armorers also sell items with quality. See [[Villagers and Loot]].

## Base durability

`durability` (default `1.0`) multiplies the durability of **every** item that has durability. Items in `base_durability_blacklist` (config) or the `durability_blacklist` datapack folder are skipped.
