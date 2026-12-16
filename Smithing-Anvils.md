# Smithing Anvils

All forging happens on a smithing anvil. An anvil has a **3×3 forging grid**, a **blueprint slot** (on tiers that have one) and an **output slot**. To open it, right-click it **without** a hammer.

## Anvil tiers

Every smithing anvil belongs to a **tier**. The tiers are listed in [`config/overgeared-anvil-tiers.json`](#the-tier-file), lowest first, and each one gets its own block, `overgeared:<tier>_smithing_anvil`. You make an anvil by sneaking and right-clicking one of the tier's **base blocks** (tag `overgeared:<tier>_anvil_bases`) with a smithing hammer.

The default tiers:

| Anvil | Block ID | How to get it | Notes |
|---|---|---|---|
| **Stone Smithing Anvil** | `stone_smithing_anvil` | Sneak and right-click **Stone** (`overgeared:stone_anvil_bases`) | No blueprint slot. Breaks after **64** crafts. If it falls it turns into cobblestone. On 🟩 1.21.1 both are set in the tier file (`max_uses`, `fall_block`); on 🟦🟪 they're the config options `max_uses` and `enableAnvilToStone`. |
| **Smithing Anvil** (iron tier) | `iron_smithing_anvil` | Sneak and right-click a vanilla **Anvil** (`overgeared:iron_anvil_bases`) | The main anvil. Doesn't wear out. |
| **Tier A Smithing Anvil** | `tier_a_smithing_anvil` | A block in `overgeared:tier_a_anvil_bases` | **Disabled** by default, and the base tag is empty, so modpacks have to fill it |
| **Tier B Smithing Anvil** | `tier_b_smithing_anvil` | A block in `overgeared:tier_b_anvil_bases` | **Disabled** by default, and the base tag is empty |

The stone and iron conversions can also be turned off with the config options `enableStoneToAnvil` and `enableAnvilToSmithing`. If a block is in more than one base tag, the lowest tier wins.

> **Renamed blocks:** the iron anvil used to be `overgeared:smithing_anvil` and the stone anvil `overgeared:stone_anvil`. Existing worlds are converted automatically, including placed anvils, their contents and items in inventories. Update any commands, recipes or scripts that use the old IDs.

## Recipe tiers

Each [forging recipe](Forging-and-the-Minigame) has a `tier`: the id or an alias of a tier, in any letter case. **If a recipe doesn't set one, it defaults to `iron`.** An anvil can make recipes of its own tier and every tier below it. With the default tiers:

```
stone  <  iron  <  tier_a  <  tier_b
```

`tier_a` and `tier_b` also answer to their aliases `above_a` and `above_b`, the names older recipes used. A recipe whose tier doesn't exist can't be made on any anvil.

With the default recipes:
- **Stone tier:** copper and iron tool heads, golden tool heads, copper and iron armor, plates, iron tongs, buckets, cauldrons, shears and iron arrow heads.
- **Iron tier:** all steel parts and armor, steel arrow heads, steel ingots from crude steel, and netherite ingots.

## The tier file

`config/overgeared-anvil-tiers.json` is a list of tiers, **lowest first**. It's created with the defaults the first time the game starts:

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
| `id` | required | Lowercase letters, digits and `_`. The block is `overgeared:<id>_smithing_anvil`. |
| `aliases` | none | Other names recipes can use in their `tier` |
| `enabled` | `true` | Disabled tiers are still registered, so worlds keep their anvils, but they're hidden from the creative tab and recipe viewers and can't be built from base blocks |
| `blueprint` | `true` (`false` for stone) | Whether the anvil has a blueprint slot. Without one, the anvil can't use blueprints. |
| `hammer_tag` | `overgeared:<id>_smithing_hammers` | Hammers this anvil accepts when [tiered hammers](#tiered-hammers-optional) are on |
| `base_tag` | `overgeared:<id>_anvil_bases` | Blocks that turn into this anvil |
| `max_uses` 🟩 | `0` (`64` for stone) | Crafts before the anvil breaks. `0` means it never breaks. |
| `fall_block` 🟩 | none (`minecraft:cobblestone` for stone) | The block the anvil turns into when it lands after falling (and drops if it breaks mid-fall). `""` means it lands as itself. |

On 🟩 1.21.1 the stone entry is written as `{ "id": "stone", "enabled": true, "blueprint": false, "max_uses": 64, "fall_block": "minecraft:cobblestone" }`. Apart from its block model, the stone anvil follows the tier file like any other tier, so these fields work on every tier.

Rules:
- **`stone` and `iron` are required.** If one is missing it's added back as the lowest tier. You can still disable them.
- Tiers with an invalid or duplicate id are skipped, and the error is logged. If the whole file can't be read, the defaults are used.
- The file is read **once at startup**, because each tier is a registered block. Restart the game after changing it.
- **The server and every client must have the same tier list**, or players can't join.
- On first start the `enabled` value of Tier A and Tier B is taken from the old `enableTierA` / `enableTierB` options, if your main config still has them.
- 🟩 If the stone entry has neither `max_uses` nor `fall_block`, they're taken from the old `max_uses` / `enableAnvilToStone` options in your main config, and the file is rewritten with them.
- With KubeJS (🟦🟩) or ModJS (🟪 NeoForge), startup scripts can also add, change or remove tiers. See [KubeJS and ModJS](KubeJS-and-ModJS#anvil-tiers).

### Adding a tier

Add an entry to the file. It goes above the tiers listed before it:

```json
{ "id": "mythril", "aliases": ["above_c"] }
```

The block is registered automatically, but Overgeared only ships assets for the default tiers. Supply the rest in a resource pack and a datapack:

| What | Where (🟦 1.20.1) | Where (🟩 1.21.1) | Where (🟪 26.3) |
|---|---|---|---|
| Blockstate | `assets/overgeared/blockstates/mythril_smithing_anvil.json` | same | same |
| Block and item model | `assets/overgeared/models/block/…` and `models/item/mythril_smithing_anvil.json` | same | same, plus the item definition `assets/overgeared/items/mythril_smithing_anvil.json` |
| Name | Lang key `block.overgeared.mythril_smithing_anvil`, and optionally `gui.overgeared.tier.mythril` for the tier name in recipe viewers | same | same |
| Loot table | `data/overgeared/loot_tables/blocks/mythril_smithing_anvil.json` | `data/overgeared/loot_table/blocks/mythril_smithing_anvil.json` | same as 1.21.1 |
| Base blocks | Tag `data/overgeared/tags/blocks/mythril_anvil_bases.json` | `data/overgeared/tags/block/mythril_anvil_bases.json` | same as 1.21.1 |
| Mining and anvil tags | Add the block to `minecraft:mineable/pickaxe` and `overgeared:smithing_anvil` | same |
| Hammers (if tiered hammers are on) | Item tag `overgeared:mythril_smithing_hammers` | same |

The built-in anvil files in the mod jar make a good template. Then write forging recipes with `"tier": "mythril"`.

## Tiered hammers (optional)

When `enableTieredHammerForging` is on (it's **off** by default), each anvil only accepts hammers from its tier's `hammer_tag`:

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
- If you walk more than `maxAnvilDistance` blocks away (100 by default), the minigame resets. 🟩🟪 **1.21.1 and 26.3:** set it to `0` to turn this check off.

## Recipe book

Smithing anvils have a recipe book with categories such as tool heads, armors and misc. You can hide it with the client option `enableRecipeBookAnvils`.

## Physics mods

Anvils have mass and friction values for physics mods. On 🟦 1.20.1 this is **Valkyrien Skies** (`data/overgeared/vs_mass`). On 🟩 1.21.1 it's **Sable**. 🟪 26.3 doesn't support a physics mod yet. See [[Mod Compatibility]].
