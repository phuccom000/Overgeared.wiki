# Alloying and Steel

## Alloy Furnace

```
B B B
B F B      B = Bricks, F = Blast Furnace
B B B
```

A furnace with 4 input slots. It uses `overgeared:alloy_smelting` recipes, and the shaped variant `overgeared:shaped_alloy_smelting`.

| Inputs | Output | Time |
|---|---|---|
| 3 Iron Ingots and 1 Coal | **4 Crude Steel** | 250 ticks |

## Nether Alloy Furnace

```
N N N
N F N      N = Nether Bricks, F = Blast Furnace
N N N
```

A faster alloy furnace with **9 input slots**. It uses `overgeared:nether_alloy_smelting` and `overgeared:shaped_nether_alloy_smelting`.

| Inputs | Output | Time |
|---|---|---|
| 3 Iron Ingots and 1 Coal | **4 Crude Steel** | 150 ticks |
| 4 Netherite Scrap and 4 Gold Ingots | **Heated Netherite Alloy** | 300 ticks |

## Steel chain

```
Iron ×3 + Coal ──Alloy Furnace──► Crude Steel ×4
Crude Steel ──Blast Furnace──► Heated Crude Steel
Heated Crude Steel ──Forge (3 hits, iron tier)──► Heated Steel Ingot
Heated Steel Ingot ──cool──► Steel Ingot
```

Heated Crude Steel cools back into Crude Steel.

### Steel items
- **Steel Ingot**, **Steel Nugget** (9 per ingot) and **Block of Steel** (9 ingots)
- **Steel Plate**: forge 1 steel ingot (4 hits). Used for steel armor.
- **Steel tool heads, blades and hammer head**: forged from Heated Steel Ingots, 4 hits, iron tier
- **Steel Sword, Pickaxe, Axe, Shovel and Hoe**: head and stick
- **Steel Helmet, Chestplate, Leggings and Boots**: forged from steel plates
- **Smithing Hammer**: Steel Smithing Hammer Head and stick. This is the iron-tier hammer.
- **Steel Tongs**, **Steel Arrow Head** and **Steel Arrows**

Steel blocks need a steel tool to mine (tag `overgeared:needs_steel_tool`).

Steel items are also in the common material tags, so they work with other mods' steel:

- 🟦 **1.20.1 Forge:** `forge:ingots/steel`, `forge:nuggets/steel`, `forge:plates/steel` and the block tag `forge:storage_blocks/steel`
- 🟦 **1.20.1 Fabric:** `c:steel_ingots`, `c:steel_nuggets`, `c:steel_plates` and `c:steel_blocks`
- 🟩🟪 **1.21.1 and 26.3:** `c:ingots/steel`, `c:nuggets/steel`, `c:plates/steel` and `c:storage_blocks/steel`

### Recycling
Smelting or blasting steel, copper, iron or golden gear and parts gives back a nugget of that metal.

## Netherite

Forge a **Heated Netherite Alloy** on a Smithing Anvil (iron tier):

- 10 hits, and the minigame always runs at **Masterwork** difficulty
- **Success:** a Netherite Ingot
- **Failure:** 4 Netherite Scrap. A Poor score always fails, Well fails 10% of the time and Expert 5%.

A cooled **Netherite Alloy** can be blasted back into a Heated Netherite Alloy.

## Diamond

Diamond gear is made by upgrading steel gear in a Smithing Table with a **Diamond Upgrade Smithing Template** and a **Diamond**.

To duplicate the template:
```
D T D
D S D      D = Diamond, T = Diamond Upgrade Smithing Template, S = Steel Ingot
D D D
```
This gives 2 templates.
