# Casting

Casting makes tool parts by **pouring metal into a mold**. There's no minigame. The part's quality comes from the cast, and the cast's quality comes from the part you used to make it. Use casting to repeat a part you've already forged, or to make your first hammer head.

Server option: `castingToggle` (default `true`). If you turn it off, players have to make their first hammer some other way, for example the Copper Smithing Hammer crafting recipe.

## Cast items

| Item | Made from | Durability | Notes |
|---|---|---|---|
| **Unfired Tool Cast** | Clay pattern (below) | – | Must be fired in a furnace first. 🟩🟪 1.21.1 and 26.3 tooltip: *"Fire in a furnace before use"*. |
| **Clay Tool Cast** | Smelt or blast an Unfired Tool Cast | `firedCastDurability` (5 uses) | Wears out |
| **Nether Tool Cast** | Nether-brick pattern (below) | Unbreakable | Ready right away. Doesn't wear out. |

🟩🟪 **1.21.1 and 26.3:** Casts are named after their type, for example *"Clay Sword Cast"* or *"Nether Pickaxe Cast"*.

## 1. Make the cast

In a crafting grid, put a **tool part** in the **center** and **4 Clay Balls** (or **4 Nether Bricks**) on the four **edge** slots. Leave the corners empty.

```
 C
C P C       C = Clay Ball / Nether Brick
 C          P = tool part (pickaxe head, sword blade, …)
```

- The **tool part is returned**. Only the clay or bricks are used up.
- The part has to map to a tool type (`sword`, `pickaxe`, `axe`, `shovel`, `hoe` or `hammer`, plus `spear` on 🟪 26.3) through `overgeared:item_to_tooltype` recipes. Every stone, copper, iron, golden and steel head works, and so does the **Stone Smithing Hammer Head**.
- The cast stores the part's quality **minus one level**. A Perfect head gives an Expert cast.

## 2. Fill the cast

Each tool type holds a fixed amount of metal, measured in **nugget units** (1 nugget = 1, 1 ingot = 9, 1 block = 81):

| Type | Capacity | Ingots |
|---|---|---|
| Sword | 18 | 2 |
| Pickaxe | 27 | 3 |
| Axe | 27 | 3 |
| Shovel | 9 | 1 |
| Hoe | 18 | 2 |
| Hammer | 18 | 2 |

To add metal, **pick up the material and right-click the cast** in your inventory.

- You can also put the cast and materials together in a crafting grid.
- To empty a cast, right-click with it in your hand. The materials come back.

Default materials are **iron**, **gold**, **copper**, **steel** and **silver**, from their nuggets, ingots and blocks (or `forge:`/`c:` tags for steel, copper nuggets and silver). The cast tooltip shows the materials and amounts inside.

## 3. Cook it

| Method | Recipe type | Notes |
|---|---|---|
| **Furnace** | `overgeared:cast_smelting` | Put the filled cast in a vanilla furnace. Clay casts take 1 durability per use. |
| **Blast Furnace** | `overgeared:cast_blasting` | Faster |
| **Casting Furnace** | `overgeared:casting` | Takes **raw material** in the input slot and an empty cast in the cast slot, plus fuel. Stores XP. |

The result is the matching part (for example 27 steel in a pickaxe cast gives a Steel Pickaxe Head) with the **cast's quality**. Cast parts come out **Unpolished**, so [polish](Grinding-and-Polishing) them before use.

### Casting Furnace recipe
```
R R R
R B R      R = Red Nether Bricks, B = Blast Furnace, D = Diamond
R D R
```

## Changing materials and capacities

- 🟦 **1.20.1:** Config options `castingToolTypes`, `materialTypes` and `materialSetting`.
- 🟩🟪 **1.21.1 and 26.3:** Config options `castingToolTypes` and `materialSetting` (the `materialTypes` list was removed; materials are inferred).
- **Both versions:** Datapack folders `casting_tooltypes` and `material_settings`. See [[Datapacks and Recipes]].

## Commands

`/givecast <toolType> [quality] [material]` gives a ready-made cast. See [[Commands]].
