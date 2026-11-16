# Blueprints

Blueprints control the **highest quality** a forged tool part can reach, and they get better the more you use them.

## Making one

1. **Empty Blueprint**: 3 Paper and 1 Blue Dye (shapeless).
2. **Drafting Table**: a Crafting Table and an Empty Blueprint (shapeless).
3. Put an Empty Blueprint in the Drafting Table, pick a **tool type** with the arrows, and press **Select**. You get a **Smithing Blueprint** of that type at **Poor** quality.

The default tool types are `sword`, `axe`, `pickaxe`, `shovel` and `hoe`. 🟪 **26.3** adds `spear`. Servers can add or hide types; see [custom tool types](#custom-tool-types).

## Using one

Put the blueprint in the anvil's **blueprint slot**. Each forging recipe can list one or more blueprint types:

| Recipe setting | No blueprint | Matching blueprint | Blueprint of the wrong type |
|---|---|---|---|
| `requires_blueprint: false` (default) | Quality is capped at **Well** | Quality is capped at the **blueprint's quality** | The recipe won't match |
| `requires_blueprint: true` | The recipe won't match | Quality is capped at the blueprint's quality | The recipe won't match |
| No `blueprint` types | No cap | Not used | Not used |

The blueprint's quality also picks the minigame **difficulty profile**, so a better blueprint is harder to forge with. See [Forging and the Minigame](Forging-and-the-Minigame#difficulty).

The server option `enableBlueprintForging` turns the whole blueprint requirement on or off.

## Leveling up

Each successful forge with a blueprint adds 1 use. When the uses reach the threshold, the blueprint moves up one quality:

| From | To | Uses needed (config) |
|---|---|---|
| Poor | Well | `poorMaxUse` = 5 |
| Well | Expert | `wellMaxUse` = 10 |
| Expert | Perfect | `expertMaxUse` = 20 |
| Perfect | Master | `perfectMaxUse` = 40 (only when `perfectBlueprintUpgradeToMaster` is on) |

- With `expertAboveIncreaseBlueprintToggle` on (the default), a forge only counts if you score **Expert or better**.
- **Perfect is the highest level by default.** Set `perfectBlueprintUpgradeToMaster` to `true` to let Perfect blueprints reach Master.
- Failed forges don't count.
- The tooltip shows `Progress: X/Y`, or **Max Quality** at the top level.

## Copying

Put a Smithing Blueprint and an Empty Blueprint in a crafting grid to get **2 copies**. Both copies are **one quality level lower** than the original.

## Buying

Wandering Traders can sell blueprints. The price depends on quality: 8 emeralds for Poor, 16 for Well, 32 for Expert, 64 for Perfect and 128 for Master. See [[Villagers and Loot]].

## Custom tool types

1. Add the type to `availableToolTypes` in the server config, for example `["sword", "axe", "pickaxe", "shovel", "hoe", "spear"]`. Types in `hiddenToolTypes` exist but don't show up in the Drafting Table.
2. Add a translation key `tooltype.overgeared.spear` to a resource pack.
3. Set `"blueprint": ["spear"]` in your forging recipes.
4. Optionally, add the types from a datapack instead: `data/<namespace>/blueprint_tooltypes/*.json` with `{"tooltypes": ["spear"]}`. You can also map items to types with the `overgeared:item_to_tooltype` recipe, which casting also uses. See [[Datapacks and Recipes]].
