# Items and Blocks

All IDs use the `overgeared:` namespace.

## Blocks

| Block | ID | How to get it |
|---|---|---|
| Stone Smithing Anvil | `stone_smithing_anvil` (was `stone_anvil`) | Sneak and right-click Stone with a hammer |
| Smithing Anvil | `iron_smithing_anvil` (was `smithing_anvil`) | Sneak and right-click a vanilla Anvil with a hammer |
| Tier A Smithing Anvil | `tier_a_smithing_anvil` | Disabled and tag gated by default. See [[Smithing Anvils]]. |
| Tier B Smithing Anvil | `tier_b_smithing_anvil` | Disabled and tag gated by default |
| *Custom tiers* | `<tier>_smithing_anvil` | One block per tier in the [anvil tier file](Smithing-Anvils#the-tier-file) |
| Drafting Table | `drafting_table` | Crafting Table and Empty Blueprint |
| Alloy Furnace | `alloy_furnace` | Bricks around a Blast Furnace |
| Nether Alloy Furnace | `nether_alloy_furnace` | Nether Bricks around a Blast Furnace |
| Casting Furnace | `casting_furnace` | Red Nether Bricks, a Blast Furnace and a Diamond |
| Block of Steel | `steel_block` | 9 Steel Ingots |

## Tools and utility items

| Item | ID | Notes |
|---|---|---|
| Copper Smithing Hammer | `copper_smithing_hammer` | Stone-tier hammer |
| Smithing Hammer | `smithing_hammer` | Steel, iron-tier hammer |
| Wooden / Iron / Steel Tongs | `wooden_tongs`, `iron_tongs`, `steel_tongs` | Let you hold heated items safely |
| Iron / Steel Tong Single | `iron_tong`, `steel_tong` | Combine two to make tongs |
| Empty Blueprint | `empty_blueprint` | |
| Smithing Blueprint | `blueprint` | Stores a tool type, quality and use count |
| Unfired / Clay / Nether Tool Cast | `unfired_tool_cast`, `clay_tool_cast`, `nether_tool_cast` | See [[Casting]] |
| Diamond Upgrade Smithing Template | `diamond_upgrade_smithing_template` | Upgrades steel gear to diamond |
| Rock | `knappable_rock` | See [[Knapping]] |

## Materials

| Item | ID |
|---|---|
| Crude Steel / Heated Crude Steel | `crude_steel`, `heated_crude_steel` |
| Steel Ingot / Nugget / Plate | `steel_ingot`, `steel_nugget`, `steel_plate` |
| Heated Steel / Iron / Copper / Silver Ingot | `heated_steel_ingot`, `heated_iron_ingot`, `heated_copper_ingot`, `heated_silver_ingot` |
| Netherite Alloy / Heated Netherite Alloy | `netherite_alloy`, `heated_netherite_alloy` |
| Iron Plate / Copper Plate | `iron_plate`, `copper_plate` |
| Copper Nugget | `copper_nugget` (🟪 26.3 uses the vanilla `minecraft:copper_nugget`) |
| Diamond Shard | `diamond_shard` |

## Tool parts

Each material has `*_pickaxe_head`, `*_axe_head`, `*_shovel_head`, `*_hoe_head` and `*_sword_blade`. On 🟪 26.3, stone, copper, iron, golden and steel also have a `*_spear_head`:

| Material | Prefix | Made by |
|---|---|---|
| Stone | `stone_` | Knapping |
| Copper | `copper_` | Forging (stone tier) or casting |
| Iron | `iron_` | Forging (stone tier) or casting |
| Gold | `golden_` | Forging (stone tier, no heating) or casting |
| Steel | `steel_` | Forging (iron tier) or casting |
| Diamond | `diamond_` | Registered, but no default recipe |

Hammer heads: `stone_hammer_head` (knapped, cast pattern only), `copper_hammer_head` and `steel_hammer_head`.

Arrow heads: `iron_arrow_head` and `steel_arrow_head`.

## Equipment

| Set | Items |
|---|---|
| **Copper** | Sword, Pickaxe, Axe, Shovel, Hoe, Helmet, Chestplate, Leggings, Boots (🟪 26.3: removed, vanilla copper gear is used instead) |
| **Steel** | Sword, Pickaxe, Axe, Shovel, Hoe, Helmet, Chestplate, Leggings, Boots, and 🟪 Spear (`steel_spear`) |
| **Arrows** | Iron Arrow, Steel Arrow, Diamond Arrow, Lingering Arrow |

Copper helmets and leggings have custom 3D models (🟦🟩 only).

🟪 **26.3:** Old `overgeared:copper_*` items turn into the vanilla copper items in existing worlds.

## Vanilla items that work differently

| Vanilla item | How it's made with Overgeared |
|---|---|
| Stone, Iron and Golden tools | Head and Stick (shapeless) |
| 🟪 Copper tools and armor | Same as Overgeared's copper gear on other versions: forged or cast heads, forged armor |
| 🟪 Spears | Spear head and Stick (shapeless) |
| Iron and Golden armor | Forged from plates or ingots |
| Diamond tools and armor (and the 🟪 Diamond Spear) | Steel item, Diamond Upgrade Template and Diamond in a Smithing Table |
| Netherite Ingot | Forged from Heated Netherite Alloy |
| Bucket, Cauldron, Shears | Forged |
| Arrow, Spectral Arrow | Fletching Station |

## Tags

| Tag | Purpose |
|---|---|
| `overgeared:heated_metals` | Items that burn you and can be quenched |
| `overgeared:hot_items` | Items that are always hot (Lava Bucket) |
| `overgeared:heatable_metals` | Items with the *"Can be heated up"* tooltip |
| `overgeared:tongs` | Items that protect you from heat |
| `overgeared:smithing_hammers` (+ `<tier>_smithing_hammers`) | Items that count as hammers |
| `overgeared:knappables` | Items you can knap |
| `overgeared:grindable` | Items with the *"Can be grinded"* tooltip |
| `overgeared:copper_plates`, `overgeared:iron_plates` | Plates used in armor recipes |
| `overgeared:tool_parts` | All tool parts |
| `overgeared:tool_casts` (🟩🟪 1.21.1 and 26.3) | All casts |
| Block: `overgeared:stone_anvil_bases`, `iron_anvil_bases`, `tier_a_anvil_bases`, `tier_b_anvil_bases` (+ `<tier>_anvil_bases`) | Blocks that turn into anvils |
| Block: `overgeared:smithing_anvil` | All smithing anvils |
| Block: `overgeared:grindstones` | Blocks that act as grindstones |
| Block: `overgeared:needs_copper_tool`, `needs_steel_tool` | Mining level tags |

## Creative tabs

- **Overgeared**: main items
- **Fletching and Arrows**
- **Smithing Blueprints**: a blueprint for every type and quality

🟦 **1.20.1:** `enableCreativeTabItems` also adds Overgeared items to the vanilla creative tabs.
