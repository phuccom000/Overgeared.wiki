# Datapacks and Recipes

Almost everything in Overgeared can be changed with datapacks.

> **Folder and format differences**
> | | 🟦 1.20.1 | 🟩 1.21.1 | 🟪 26.3 |
> |---|---|---|---|
> | Recipe folder | `data/<ns>/recipes/` | `data/<ns>/recipe/` | `data/<ns>/recipe/` |
> | Result item key | `"result": {"item": "…", "count": 1}` | `"result": {"id": "…", "count": 1}` | `"result": {"id": "…", "count": 1}` |
> | Ingredients | `{"item": "…"}` / `{"tag": "…"}` | `{"item": "…"}` / `{"tag": "…"}` | `"minecraft:stick"` / `"#c:ingots/steel"` |
> | Common tags | Forge: `forge:ingots/steel`. Fabric: `c:steel_ingots` | `c:ingots/steel` | `c:ingots/steel` |
> | Item data | NBT (`ForgingQuality`, `Polished`, `Heated` …) | Data components | Data components |
>
> The examples below use **1.20.1** syntax. For 1.21.1, rename the folder and use `id` instead of `item` in results. For 26.3, also write each ingredient as a plain string: `"overgeared:heated_steel_ingot"` for an item or `"#c:ingots/steel"` for a tag.

---

## Recipe types

### `overgeared:forging`
A shaped recipe for the smithing anvil.

```json
{
  "type": "overgeared:forging",
  "category": "tool_heads",
  "pattern": ["###"],
  "key": { "#": { "item": "overgeared:heated_steel_ingot" } },
  "result": { "item": "overgeared:steel_pickaxe_head" },
  "hammering": 4,
  "tier": "iron",
  "blueprint": ["pickaxe"],
  "requires_blueprint": false,
  "has_quality": true,
  "needs_minigame": false,
  "has_polishing": true,
  "need_quenching": true,
  "quality_difficulty": "none",
  "show_notification": true
}
```

| Field | Default | Description |
|---|---|---|
| `pattern`, `key` | required | Up to 3×3, as in vanilla shaped recipes. Key entries can also set `"requires_heated": true` and `"transfer_nbt": true` (copies the ingredient's data to the result). |
| `result` | required | Output item |
| `result_failed` | 🟦 same as `result` / 🟩🟪 empty | Item given when the [failure roll](Forging-and-the-Minigame#things-that-limit-the-result) fails |
| `hammering` | `1` | Hits required |
| `tier` | `"iron"` | An [anvil tier](Smithing-Anvils#anvil-tiers) id or alias: by default `stone`, `iron`, `tier_a` (`above_a`) or `tier_b` (`above_b`) |
| `blueprint` | none | A tool type or a list of types. Turns on the blueprint quality cap. |
| `requires_blueprint` | `false` | Recipe only matches with a matching blueprint |
| `has_quality` | `true` | Result gets a quality |
| `needs_minigame` | `false` | Always run the minigame, even without quality |
| `has_polishing` | `true` | Result comes out Unpolished (not armor or shields) |
| `need_quenching` | 🟦 `true` except armor / 🟩🟪 `true` | Result comes out Heated |
| `minimum_quality` | `"poor"` | Lowest quality the result can have. The older key `minimumQuality` is still accepted. |
| `quality_difficulty` | `"none"` | Force a minigame difficulty profile (`poor` … `master`) |
| `category` | `"misc"` | Recipe book tab: `tool_heads`, `armors`, `misc` and others |
| `show_notification` | `true` | Recipe-unlock toast |
| `group` 🟦 | `""` | Recipe book group |

### `overgeared:rock_knapping`
```json
{
  "type": "overgeared:rock_knapping",
  "pattern": ["xx", "x "],
  "ingredient": { "item": "overgeared:knappable_rock" },
  "result": { "item": "overgeared:stone_axe_head" }
}
```

### `overgeared:alloy_smelting` / `overgeared:nether_alloy_smelting`
These are shapeless. The Alloy Furnace takes up to 4 ingredients and the Nether Alloy Furnace up to 9. For shaped versions use `overgeared:shaped_alloy_smelting` and `overgeared:shaped_nether_alloy_smelting`.
```json
{
  "type": "overgeared:alloy_smelting",
  "group": "misc",
  "ingredients": [ {"item":"minecraft:iron_ingot"}, {"item":"minecraft:iron_ingot"},
                   {"item":"minecraft:iron_ingot"}, {"item":"minecraft:coal"} ],
  "result": { "item": "overgeared:crude_steel", "count": 4 },
  "experience": 0.5,
  "cookingtime": 250
}
```

### `overgeared:cooling`
Sets what a heated item turns into when it cools.
```json
{ "type": "overgeared:cooling",
  "input":  { "item": "overgeared:heated_iron_ingot" },
  "output": { "item": "minecraft:iron_ingot" } }
```

### `overgeared:grinding`
Sneaking and right-clicking a grindstone turns the input into the output.
```json
{ "type": "overgeared:grinding",
  "input":  { "item": "minecraft:diamond" },
  "output": { "item": "overgeared:diamond_shard" } }
```

### `overgeared:casting`, `overgeared:cast_smelting`, `overgeared:cast_blasting`
Casting Furnace, Furnace and Blast Furnace casting recipes. `input` maps a material to an amount in nugget units.
```json
{
  "type": "overgeared:casting",
  "tool_type": "pickaxe",
  "input": { "steel": 27 },
  "result": { "item": "overgeared:steel_pickaxe_head" },
  "need_polishing": true,
  "experience": 0.8,
  "cookingtime": 220
}
```

### `overgeared:item_to_tooltype`
Links items to a tool type, for casting patterns and blueprint matching.
```json
{ "type": "overgeared:item_to_tooltype",
  "tooltype": "axe",
  "item": [ {"item":"overgeared:iron_axe_head"}, {"item":"overgeared:steel_axe_head"} ] }
```

### `overgeared:fletching`
Fletching Station recipe.

🟦 **1.20.1**: the ingredients go inside `material`, and the potion results carry a `tag`:
```json
{
  "type": "overgeared:fletching",
  "material": {
    "tip":     { "item": "overgeared:diamond_shard" },
    "shaft":   { "item": "minecraft:stick" },
    "feather": { "item": "minecraft:feather" }
  },
  "result":           { "item": "overgeared:diamond_arrow", "count": 4 },
  "result_tipped":    { "item": "overgeared:diamond_arrow", "count": 4, "tag": "Potion" },
  "result_lingering": { "item": "overgeared:diamond_arrow", "count": 4, "tag": "LingeringPotion" }
}
```

🟩🟪 **1.21.1 and 26.3**: the ingredients are top-level fields, with an optional `potion` ingredient and `tipped_tag` / `lingering_tag` (defaults `"Potion"` and `"LingeringPotion"`):
```json
{
  "type": "overgeared:fletching",
  "tip":     { "item": "minecraft:flint" },
  "shaft":   { "item": "minecraft:stick" },
  "feather": { "item": "minecraft:feather" },
  "result":           { "id": "minecraft:arrow", "count": 4 },
  "result_tipped":    { "id": "minecraft:tipped_arrow", "count": 4 },
  "result_lingering": { "id": "overgeared:lingering_arrow", "count": 4 }
}
```

### Special crafting types
| Type | Purpose |
|---|---|
| `overgeared:crafting_shapeless` | Shapeless recipe that carries quality and maker from parts, and rejects unpolished or heated parts. Used for head + stick. |
| `overgeared:crafting_cloning` | Blueprint copying |
| `overgeared:crafting_initial_cast` | Clay or nether-brick cast pattern (making a new cast) |
| `overgeared:crafting_cast` | Adding materials to a cast in the crafting grid |
| `overgeared:nbt_smelting` / `nbt_blasting` | Cooking that keeps the item's data (used to fire unfired casts) |
| `overgeared:nbt_add_smelting` / `nbt_add_blasting` / `nbt_add_campfire_cooking` 🟦 | Cooking that adds data to the result |
| `overgeared:campfire_heating` 🟩🟪 | Heating items on a campfire |
| `overgeared:dragon_breath_brewing` 🟪 | Brewing-stand recipe that turns a potion into Dragon's Breath |
| `overgeared:disabled` 🟪 | Turns off the recipe with the same ID (used to disable vanilla recipes) |

---

## Data folders

These are all read from `data/<namespace>/<folder>/*.json`.

### Quality attributes
`quality_attributes/`: attribute modifiers for each quality.
```json
{
  "attribute": "minecraft:generic.attack_damage",
  "targets": [ { "type": "weapon" } ],
  "qualities": {
    "poor":    { "operation": "add", "amount": -1.0 },
    "well":    { "operation": "add", "amount": 0.0 },
    "expert":  { "operation": "add", "amount": 1.5 },
    "perfect": { "operation": "add", "amount": 2.0 },
    "master":  { "operation": "add", "amount": 3.0 }
  }
}
```
- Target `type`: `weapon`, `armor`, `item_all`, `item` (with `"id": "<item>"`) or `item_tag` (with `"id": "<tag>"`).
- `operation`: `add`, `mult_base` or `mult_total`.

### Rock interactions
`rock_interactions/`: using a tool on a block to get knappable rocks. A file can hold one object or an array.
```json
{
  "input_block": "minecraft:stone",
  "result_block": "minecraft:cobblestone",
  "tools": [
    { "item": "minecraft:flint", "drop_item": "overgeared:knappable_rock",
      "drop_chance": 0.30, "break_chance": 0.15 }
  ]
}
```
Each tool can use `"tag"` instead of `"item"`.

### Knapping resources
`knapping_resources/`: items you can knap, with a grid texture and chip sound.
```json
{ "knapping": [
  { "item": "mymod:flint_shard",
    "texture": "minecraft:textures/block/stone.png",
    "sound": "minecraft:block.stone.break" }
] }
```
Each entry can use `"tag"` instead of `"item"`.

### Blueprint tool types
`blueprint_tooltypes/`: `{ "tooltypes": ["spear", "halberd"] }`

### Casting tool types
`casting_tooltypes/`: `{ "tools": [ ["spear", 18] ] }` (type and capacity in nuggets)

### Casting materials
`material_settings/`: `{ "materials": [ ["#forge:ingots/tin", "tin", 9], ["mymod:tin_nugget", "tin", 1] ] }` (on 🟦 Fabric use `#c:tin_ingots`; on 🟩 1.21.1 and 🟪 26.3 use `#c:ingots/tin`)

### Blacklists
Each is `{ "item": "<id or #tag>" }` or `{ "item": ["…", "…"] }`:

| Folder | Excludes items from |
|---|---|
| `durability_blacklist/` | The global durability multiplier |
| `grinding_blacklist/` | Grindstone durability repair |
| `broken_blacklist/` | The quality break system |

### Valkyrien Skies mass (🟦 1.20.1)
`vs_mass/`: mass and friction for anvils and other heavy blocks on VS ships.

---

## Tags you can extend
See [Items and Blocks](Items-and-Blocks#tags). Common examples:
- Add a modded anvil to `overgeared:iron_anvil_bases` so it turns into a Smithing Anvil.
- Add a modded grindstone to `overgeared:grindstones`.
- Add heated ingots from another mod to `overgeared:heated_metals`, plus a cooling recipe.
- Add blocks to `overgeared:tier_a_anvil_bases` / `tier_b_anvil_bases` and set `"enabled": true` for that tier in the [anvil tier file](Smithing-Anvils#the-tier-file) to use Tier A/B anvils.

## KubeJS and ModJS

Every Overgeared recipe type has a KubeJS builder, such as `event.recipes.overgeared.forging(...)`. See [KubeJS on the Mod Compatibility page](Mod-Compatibility#kubejs). `event.custom({...})` with the JSON above also still works.

🟪 **26.3 NeoForge:** use ModJS instead, with `OvergearedRecipes.of(event).forging(...)`. See [ModJS](Mod-Compatibility#modjs-).

### Villager trades 🟪
On 🟪 **26.3**, Overgeared's villager trades are datapack files in `data/overgeared/villager_trade/<profession>/<level>/`. The vanilla tags `data/minecraft/tags/villager_trade/<profession>/level_<n>.json` add them to villagers. They use the vanilla villager trade format:

```json
{ "wants": { "id": "minecraft:emerald", "count": 2 }, "gives": { "id": "overgeared:steel_ingot" }, "max_uses": 12, "xp": 5, "reputation_discount": 0.05 }
```
