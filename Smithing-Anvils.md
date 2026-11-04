# Smithing Anvils

All forging happens on a smithing anvil. An anvil has a **3×3 forging grid**, a **blueprint slot** and an **output slot**. To open it, right-click it **without** a hammer.

## Anvil types

| Anvil | How to get it | Tier | Notes |
|---|---|---|---|
| **Stone Smithing Anvil** | Sneak and right-click a **Stone** block (tag `overgeared:stone_anvil_bases`) with a smithing hammer | Stone | Breaks after **64** crafts (`max_uses`). If it falls it turns into cobblestone (`enableAnvilToStone`). |
| **Smithing Anvil** | Sneak and right-click a vanilla **Anvil** (tag `overgeared:iron_anvil_bases`) with a smithing hammer | Iron | The main anvil. Doesn't wear out. |
| **Tier A Smithing Anvil** | Sneak and right-click a block in `overgeared:tier_a_anvil_bases` | Tier A | Off by default (`enableTierA`). The base-block tag is **empty** by default, so modpacks have to fill it. |
| **Tier B Smithing Anvil** | Sneak and right-click a block in `overgeared:tier_b_anvil_bases` | Tier B | Off by default (`enableTierB`). The tag is empty by default. |

Config options `enableStoneToAnvil` and `enableAnvilToSmithing` turn the stone and anvil conversions on or off.

## Recipe tiers

Each [forging recipe](Forging-and-the-Minigame) has a `tier`: `stone`, `iron`, `tier_a` or `tier_b`. **If a recipe doesn't set one, it defaults to `iron`.** An anvil can make recipes of its own tier and every tier below it:

```
Stone  <  Iron  <  Tier A  <  Tier B
```

With the default recipes:
- **Stone tier:** copper and iron tool heads, golden tool heads, copper and iron armor, plates, iron tongs, buckets, cauldrons, shears and iron arrow heads.
- **Iron tier:** all steel parts and armor, steel arrow heads, steel ingots from crude steel, and netherite ingots.

## Tiered hammers (optional)

When `enableTieredHammerForging` is on (it's **off** by default), each anvil only accepts hammers from its tier tag:

| Anvil | Accepted hammer tag | Default contents |
|---|---|---|
| Stone | `overgeared:stone_smithing_hammers` | Copper Smithing Hammer and every higher tier |
| Iron | `overgeared:iron_smithing_hammers` | Smithing Hammer (steel) and every higher tier |
| Tier A | `overgeared:tier_a_smithing_hammers` | Tier B hammers |
| Tier B | `overgeared:tier_b_smithing_hammers` | *(empty)* |

When it's off, any item in `overgeared:smithing_hammers` works on any anvil. Using the wrong hammer shows *"Incorrect hammer tier"*.

## Sharing anvils

- Only one player can forge on an anvil at a time. Other players see *"This anvil is in use by another player!"*.
- A player can only use one anvil at a time.
- If you walk more than `maxAnvilDistance` blocks away (100 by default), the minigame resets. 🟩 **1.21.1:** set it to `0` to turn this check off.

## Recipe book

Smithing anvils have a recipe book with categories such as tool heads, armors and misc. You can hide it with the client option `enableRecipeBookAnvils`.

## Physics mods

Anvils have mass and friction values for physics mods. On 🟦 1.20.1 this is **Valkyrien Skies** (`data/overgeared/vs_mass`). On 🟩 1.21.1 it's **Sable**. See [[Mod Compatibility]].
