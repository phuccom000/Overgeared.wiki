# Heated Metals and Tongs

Most forging recipes take **heated** metal.

## Heating

| Heated item | How to get it |
|---|---|
| Heated Copper Ingot | Smelt a Copper Ingot, or blast a Copper Ingot, Raw Copper or Copper Ore |
| Heated Iron Ingot | **Blast** an Iron Ingot, Raw Iron or Iron Ore (including Deepslate). A regular furnace gives plain iron ingots. |
| Heated Crude Steel | Blast Crude Steel |
| Heated Steel Ingot | **Forge** Heated Crude Steel (3 hits, iron tier), or blast a Steel Ingot |
| Heated Silver Ingot | Smelt or blast any silver ingot (for mods that add silver): `forge:ingots/silver` on 🟦 Forge, `c:silver_ingots` on 🟦 Fabric, `c:ingots/silver` on 🟩 1.21.1 and 🟪 26.3 |
| Heated Netherite Alloy | Nether Alloy Furnace (4 Netherite Scrap and 4 Gold Ingots), or blast a Netherite Alloy |

These items are in the tag `overgeared:heated_metals`. The tag `overgeared:hot_items` (by default just the **Lava Bucket**) is treated as permanently hot.

Forged parts from recipes with `need_quenching` also come out **Heated**. On those items it's a flag on the item, not a separate item.

## It burns

If a heated or hot item is in your inventory, you **catch fire**, unless:

- you hold **Tongs** in your main hand or off hand. The tongs take 1 durability every 2 seconds instead;
- you have **Fire Resistance**;
- you're standing in water or rain; or
- 🟩🟪 1.21.1 and 26.3: you're in Creative mode.

Mobs holding heated items also burn.

## Tongs

| Tongs | Recipe |
|---|---|
| **Wooden Tongs** | Sticks in a plus shape: ` # ` / `###` / ` # ` |
| **Iron Tongs** | Forge 2 **Iron Tong Singles** from Heated Iron Ingots (stone tier), then combine them |
| **Steel Tongs** | Forge 2 **Steel Tong Singles** from Heated Steel Ingots (iron tier), then combine them |

## Cooling (quenching)

A heated item turns back into its cooled form (for example Heated Iron Ingot to Iron Ingot) or loses its *Heated* flag when you:

- **drop it into water** or a **water cauldron**;
- **right-click a water source** while holding it;
- **right-click a water cauldron** while holding it; or
- **wait**. Items cool after `heatedItemCooldownTicks` (1200 ticks, or 60 seconds) in an inventory or on the ground.

The tooltip shows a *"Cools in Xs"* countdown once the item has started cooling (in an inventory, container or on the ground). The countdown doesn't appear in JEI/EMI or for items held in Creative mode.

🟩🟪 **1.21.1 and 26.3:** Items also cool inside **containers**, except block entities listed in `coolingBlockEntityBlacklist` (by default the Furnace and Blast Furnace, so they don't cool while being heated).

The cooled form comes from `overgeared:cooling` recipes. See [[Datapacks and Recipes]].

## Why quenching matters

- **You can't craft with unquenched parts.** A heated tool head won't go into the head-and-stick recipe.
- **Polishing while heated costs a quality level.** If you polish a part on the grindstone before it cools, it drops one quality. Quench first, then polish. See [[Grinding and Polishing]].
