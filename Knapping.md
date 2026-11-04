# Knapping

Knapping is how you make stone tool heads, before you have an anvil.

## Getting Rock

Hold **Flint** and right-click **Stone**:

| | Default |
|---|---|
| Rock drop chance | 30% |
| Flint break chance | 15% |
| Stone becomes | Cobblestone |

These values come from the datapack file `data/overgeared/rock_interactions/flint_on_stone.json`. You can add more interactions, such as other blocks, tools, drops and chances. See [Datapacks and Recipes](Datapacks-and-Recipes#rock-interactions).

If no datapack interaction loads, the config fallbacks are used: `useFlintGetRock`, `rockDroppingChance` (10%) and `flintBreakingChance` (10%).

## The knapping grid

1. Hold a **Rock** (any item in `overgeared:knappables`) in **both hands**.
2. Right-click to open the **3×3 knapping grid**.
3. Click squares to chip them away. Your **first chip uses up one rock**.
4. When the shape matches a recipe, take the result from the output slot.

The shape can sit anywhere in the grid and can be mirrored.

## Default recipes

These are the recipe patterns as they appear in JEI/EMI.

| Result | Pattern |
|---|---|
| Stone Pickaxe Head | `xxx` |
| Stone Axe Head | `xx` / `x ` (or mirrored) |
| Stone Shovel Head | `x` |
| Stone Hoe Head | `xx` |
| Stone Sword Blade | `x` / `x` |
| Stone Smithing Hammer Head | `x ` / ` x` |

Craft a stone head with a **Stick** to get the vanilla stone tool. The **Stone Smithing Hammer Head** can't become a hammer directly. Its only use is as the pattern for a hammer [tool cast](Casting).

## Custom knappable materials

The `data/<namespace>/knapping_resources/*.json` folder registers more knappable items, each with its own grid texture and chip sound. See [Datapacks and Recipes](Datapacks-and-Recipes#knapping-resources).
