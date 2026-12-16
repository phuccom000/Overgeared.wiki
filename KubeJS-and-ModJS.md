# KubeJS and ModJS

Overgeared has built-in script support. You can add every Overgeared recipe type from scripts and change the smithing anvil tiers at startup.

| | 🟦 1.20.1 Forge | 🟦 1.20.1 Fabric | 🟩 1.21.1 NeoForge | 🟩 1.21.1 Fabric | 🟪 26.3 NeoForge | 🟪 26.3 Fabric |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs) | ✅ | ✅ | ✅ | – | – | – |
| [ModJS](https://www.curseforge.com/minecraft/mc-mods/modjs) | – | – | – | – | ✅ | – |

KubeJS has no 26.3 build, so ModJS takes its place on 🟪 26.3 NeoForge. The two work the same way, but the names are a little different:

| | KubeJS (🟦🟩) | ModJS (🟪) |
|---|---|---|
| Script folder | `kubejs/` | `modjs/` |
| Recipes | `event.recipes.overgeared.forging(...)` | `OvergearedRecipes.of(event).forging(...)` |
| Recipe type names | the type id: `alloy_smelting`, `crafting_shapeless`, … | camelCase: `alloySmelting`, `craftingShapeless`, … |
| Cooking time | 🟦 `.cookingTime(...)` · 🟩 `.cookingtime(...)` | `.cookingTime(...)` |
| Anvil tiers | `OvergearedEvents.anvilTiers(event => ...)` | `StartupEvents.overgearedAnvilTiers(event => ...)` |

---

## Recipes

Recipe scripts go in `server_scripts/` and run in `ServerEvents.recipes`. The examples below sit inside this event:

```js
// kubejs/server_scripts/overgeared.js
ServerEvents.recipes(event => {
  // KubeJS examples go here
})
```

```js
// modjs/server_scripts/overgeared.js
ServerEvents.recipes(event => {
  const og = OvergearedRecipes.of(event)
  // ModJS examples go here
})
```

How the recipe builders work:
- Required values are passed to the call in order. All other settings are chained methods.
- If you leave a setting out, it isn't written, so the default from [[Datapacks and Recipes]] applies. That page also explains what each field does.
- Items can be written as `'minecraft:iron_ingot'`, `'2x minecraft:iron_ingot'`, or `'#c:ingots/iron'` for a tag. Tag names depend on the version and loader; see [[Version Differences]].
- `.id('mypack:name')` sets the recipe id. Without it, the mod picks an id for you.
- The normal `event.remove(...)`, `replaceInput` and `replaceOutput` work on Overgeared recipes too, for example `event.remove({type: 'overgeared:forging', output: 'minecraft:iron_sword'})`.
- `event.custom({...})` with the recipe JSON also still works.

| KubeJS | ModJS | Required values (in order) |
|---|---|---|
| [`forging`](#forging) | `forging` | result, pattern, key |
| [`rock_knapping`](#rock-knapping) | `rockKnapping` | result, ingredient, pattern |
| [`fletching`](#fletching) | `fletching` | 🟦 result, materials · 🟩🟪 result |
| [`alloy_smelting`](#alloy-smelting) | `alloySmelting` | result, ingredients |
| [`nether_alloy_smelting`](#alloy-smelting) | `netherAlloySmelting` | result, ingredients |
| [`shaped_alloy_smelting`](#shaped-alloy-smelting) | `shapedAlloySmelting` | result, pattern, key |
| [`shaped_nether_alloy_smelting`](#shaped-alloy-smelting) | `shapedNetherAlloySmelting` | result, pattern, key |
| [`casting`](#casting) | `casting` | result, materials, tool type |
| [`cast_smelting`](#casting) | `castSmelting` | result, materials, tool type |
| [`cast_blasting`](#casting) | `castBlasting` | result, materials, tool type |
| [`cooling`](#cooling-and-grinding) | `cooling` | output, input |
| [`grinding`](#cooling-and-grinding) | `grinding` | output, input |
| [`item_to_tooltype`](#item-to-tool-type) | `itemToTooltype` | item, tool type |
| [`crafting_shapeless`](#shapeless-crafting) | `craftingShapeless` | result, ingredients |
| [`nbt_smelting`](#cooking-that-keeps-data) | `nbtSmelting` | result, ingredient |
| [`nbt_blasting`](#cooking-that-keeps-data) | `nbtBlasting` | result, ingredient |
| 🟩 [`campfire_heating`](#cooking-that-keeps-data) | `campfireHeating` | result, ingredient |
| 🟦 [`nbt_add_smelting`](#cooking-that-adds-data-) | – | result, ingredient |
| 🟦 [`nbt_add_blasting`](#cooking-that-adds-data-) | – | result, ingredient |
| 🟦 [`nbt_add_campfire_cooking`](#cooking-that-adds-data-) | – | result, ingredient |
| [`crafting_cloning`, `crafting_cast`, `crafting_initial_cast`](#special-recipes) | `craftingCloning`, `craftingCast`, `craftingInitialCast` | none |

### Forging

Smithing anvil recipes, up to 3×3. A key entry can be a plain item or tag. It can also be an object that sets `requires_heated` (the ingredient must be heated) or `transfer_nbt` (copy the ingredient's data to the result). These two flags only work on a single item or tag, not a list.

| Method | What it sets |
|---|---|
| `tier('iron')` | [Anvil tier](Smithing-Anvils#anvil-tiers) id or alias |
| `hammering(4)` | Hits needed |
| `blueprint('sword')` | A tool type, or a list of types (`['sword', 'axe']`) |
| `requiresBlueprint(true)` | The recipe only works with a matching blueprint |
| `hasQuality(false)` | The result gets no quality |
| `needsMinigame(false)` | Skip the forging minigame |
| `hasPolishing(false)` | The result doesn't need polishing |
| `needQuenching(false)` | The result doesn't need quenching |
| `showNotification(false)` | No recipe-unlock toast |
| `minimumQuality('well')` | Lowest quality the result can get (`poor`, `well`, `expert`, `perfect`, `master`) |
| `qualityDifficulty('expert')` | Force a minigame difficulty |
| `resultFailed('overgeared:iron_sword_blade')` | Item given when the failure roll fails |
| `category('tool_heads')` | Recipe book tab |
| `group('...')` 🟦 | Recipe book group |

```js
// KubeJS
event.recipes.overgeared.forging('overgeared:steel_sword_blade', [' A ', ' A ', ' A '], {
  A: {item: 'overgeared:heated_steel_ingot', requires_heated: true}
}).tier('iron').hammering(6).blueprint('sword').minimumQuality('well').category('tool_heads')

// ModJS
og.forging('overgeared:steel_sword_blade', [' A ', ' A ', ' A '], {
  A: {item: 'overgeared:heated_steel_ingot', requires_heated: true}
}).tier('iron').hammering(6).blueprint('sword').minimumQuality('well').category('tool_heads')
```

### Rock knapping

A pattern of up to 3×3. In the pattern, `x` marks a spot that gets chipped away. Add `mirrored(true)` to also accept the mirrored pattern.

```js
// KubeJS
event.recipes.overgeared.rock_knapping('overgeared:stone_axe_head', 'overgeared:knappable_rock', ['xx', 'x ']).mirrored(true)

// ModJS
og.rockKnapping('overgeared:stone_axe_head', 'overgeared:knappable_rock', ['xx', 'x ']).mirrored(true)
```

### Fletching

Fletching Station recipes. Each material slot (tip, shaft, feather) is optional, and `potion` sets the ingredient for the potion slot. `resultTipped` and `resultLingering` set what the recipe makes when a potion or lingering potion is added.

🟦 **1.20.1:** the materials go in one object, which is the second value. The tipped and lingering results can set `tag`, the NBT key the potion is stored under (`Potion` or `LingeringPotion`).

```js
// KubeJS 🟦 1.20.1
event.recipes.overgeared.fletching('4x minecraft:arrow', {
  tip: 'minecraft:flint', shaft: 'minecraft:stick', feather: 'minecraft:feather'
})
  .resultTipped({item: 'minecraft:tipped_arrow', count: 4, tag: 'Potion'})
  .resultLingering({item: 'overgeared:lingering_arrow', count: 4, tag: 'Potion'})
```

🟩 **1.21.1** and 🟪 **26.3:** each material has its own method, and the potion keys are set with `tippedTag` and `lingeringTag`.

```js
// KubeJS 🟩 1.21.1
event.recipes.overgeared.fletching('4x minecraft:arrow')
  .tip('minecraft:flint').shaft('minecraft:stick').feather('minecraft:feather')
  .resultTipped('4x minecraft:tipped_arrow').resultLingering('4x overgeared:lingering_arrow')

// ModJS 🟪 26.3
og.fletching('4x minecraft:arrow')
  .tip('minecraft:flint').shaft('minecraft:stick').feather('minecraft:feather')
  .resultTipped('4x minecraft:tipped_arrow').resultLingering('4x overgeared:lingering_arrow')
```

### Alloy smelting

Shapeless recipes. The Alloy Furnace takes 1 to 4 ingredients (`alloy_smelting`), and the Nether Alloy Furnace takes 1 to 9 (`nether_alloy_smelting`). Optional settings: `experience`, cooking time (in ticks), `category` and `group`.

```js
// KubeJS
event.recipes.overgeared.alloy_smelting('2x overgeared:crude_steel',
  ['minecraft:iron_ingot', 'minecraft:iron_ingot', 'minecraft:iron_ingot', 'minecraft:coal'])
  .experience(0.5).cookingTime(250) // 🟩 1.21.1: .cookingtime(250)
event.recipes.overgeared.nether_alloy_smelting('2x overgeared:crude_steel',
  ['minecraft:iron_ingot', 'minecraft:iron_ingot', 'minecraft:iron_ingot', 'minecraft:coal'])
  .experience(0.5).cookingTime(150)

// ModJS
og.alloySmelting('2x overgeared:crude_steel',
  ['minecraft:iron_ingot', 'minecraft:iron_ingot', 'minecraft:iron_ingot', 'minecraft:coal'])
  .experience(0.5).cookingTime(250)
og.netherAlloySmelting('2x overgeared:crude_steel',
  ['minecraft:iron_ingot', 'minecraft:iron_ingot', 'minecraft:iron_ingot', 'minecraft:coal'])
  .experience(0.5).cookingTime(150)
```

### Shaped alloy smelting

Shaped versions of the recipes above, up to 2×2 in the Alloy Furnace and up to 3×3 in the Nether Alloy Furnace. They have the same optional settings.

```js
// KubeJS
event.recipes.overgeared.shaped_alloy_smelting('2x overgeared:crude_steel', ['II', 'IC'], {
  I: 'minecraft:iron_ingot', C: 'minecraft:coal'
}).cookingTime(250) // 🟩 1.21.1: .cookingtime(250)
event.recipes.overgeared.shaped_nether_alloy_smelting('4x overgeared:crude_steel', ['III', 'ICI', 'III'], {
  I: 'minecraft:iron_ingot', C: 'minecraft:coal_block'
}).cookingTime(150)

// ModJS
og.shapedAlloySmelting('2x overgeared:crude_steel', ['II', 'IC'], {
  I: 'minecraft:iron_ingot', C: 'minecraft:coal'
}).cookingTime(250)
og.shapedNetherAlloySmelting('4x overgeared:crude_steel', ['III', 'ICI', 'III'], {
  I: 'minecraft:iron_ingot', C: 'minecraft:coal_block'
}).cookingTime(150)
```

### Casting

What a filled [tool cast](Casting) makes. The materials are an object of material id → amount, and the tool type must match the cast. `casting` is for pouring, `cast_smelting` for the furnace and `cast_blasting` for the blast furnace. Optional settings: `needPolishing`, `experience`, cooking time and `group`, plus 🟩🟪 `category`.

```js
// KubeJS
event.recipes.overgeared.casting('overgeared:copper_axe_head', {copper: 27}, 'axe').needPolishing(true)
event.recipes.overgeared.cast_smelting('overgeared:copper_spear_head', {copper: 10}, 'spear')
  .needPolishing(true).experience(0.5).cookingTime(150) // 🟩 1.21.1: .cookingtime(150)
event.recipes.overgeared.cast_blasting('overgeared:copper_spear_head', {copper: 10}, 'spear')
  .needPolishing(true).experience(0.5).cookingTime(75)

// ModJS
og.casting('overgeared:copper_axe_head', {copper: 27}, 'axe').needPolishing(true)
og.castSmelting('overgeared:copper_spear_head', {copper: 10}, 'spear')
  .needPolishing(true).experience(0.5).cookingTime(150)
og.castBlasting('overgeared:copper_spear_head', {copper: 10}, 'spear')
  .needPolishing(true).experience(0.5).cookingTime(75)
```

### Cooling and grinding

`cooling` sets what a heated item turns into when it is quenched or cools down. `grinding` sets what an item turns into on a grindstone. The output comes first, then the input. Neither recipe has optional settings.

```js
// KubeJS
event.recipes.overgeared.cooling('minecraft:copper_ingot', 'overgeared:heated_copper_ingot')
event.recipes.overgeared.grinding('overgeared:diamond_shard', 'minecraft:diamond')

// ModJS
og.cooling('minecraft:copper_ingot', 'overgeared:heated_copper_ingot')
og.grinding('overgeared:diamond_shard', 'minecraft:diamond')
```

### Item to tool type

Sets which tool type an item counts as for [blueprints](Blueprints) and casts. The item can be a single item, a tag or a list.

```js
// KubeJS
event.recipes.overgeared.item_to_tooltype(['overgeared:iron_axe_head', 'overgeared:steel_axe_head'], 'axe')

// ModJS
og.itemToTooltype(['overgeared:iron_axe_head', 'overgeared:steel_axe_head'], 'axe')
```

### Shapeless crafting

A crafting-table recipe that passes the [quality](Quality) of its ingredients on to the result. Use it to put tools together from forged heads. An ingredient can be an object that sets `remainder: true` (the item stays in the grid) and `durability_decrease` (damage taken per craft). Like the forging flags, these only work on a single item or tag. Optional settings: `category` and `group`.

```js
// KubeJS
event.recipes.overgeared.crafting_shapeless('minecraft:iron_sword', ['overgeared:iron_sword_blade', 'minecraft:stick'])
  .category('equipment')
event.recipes.overgeared.crafting_shapeless('minecraft:flint', [
  {item: 'minecraft:shears', remainder: true, durability_decrease: 1}, 'minecraft:gravel'
])

// ModJS
og.craftingShapeless('minecraft:iron_sword', ['overgeared:iron_sword_blade', 'minecraft:stick'])
  .category('equipment')
og.craftingShapeless('minecraft:flint', [
  {item: 'minecraft:shears', remainder: true, durability_decrease: 1}, 'minecraft:gravel'
])
```

### Cooking that keeps data

Furnace, blast furnace and 🟩🟪 campfire recipes that copy the input's data (🟦 NBT, 🟩🟪 components) to the result. Optional settings: `experience`, cooking time, `category` and `group`.

```js
// KubeJS
event.recipes.overgeared.nbt_smelting('overgeared:clay_tool_cast', 'overgeared:unfired_tool_cast')
  .experience(0.5).cookingTime(200) // 🟩 1.21.1: .cookingtime(200)
event.recipes.overgeared.nbt_blasting('overgeared:clay_tool_cast', 'overgeared:unfired_tool_cast')
  .experience(0.5).cookingTime(100)
// 🟩 1.21.1 only
event.recipes.overgeared.campfire_heating('overgeared:heated_iron_ingot', 'minecraft:iron_ingot').cookingtime(600)

// ModJS
og.nbtSmelting('overgeared:clay_tool_cast', 'overgeared:unfired_tool_cast').experience(0.5).cookingTime(200)
og.nbtBlasting('overgeared:clay_tool_cast', 'overgeared:unfired_tool_cast').experience(0.5).cookingTime(100)
og.campfireHeating('overgeared:heated_iron_ingot', 'minecraft:iron_ingot').cookingTime(600)
```

### Cooking that adds data 🟦

🟦 **1.20.1 only.** These furnace, blast furnace and campfire recipes add the NBT from `nbt({...})` to the result. Optional settings: `experience`, `cookingTime`, `category` and `group`.

```js
// KubeJS 🟦 1.20.1
event.recipes.overgeared.nbt_add_smelting('minecraft:iron_sword', 'minecraft:iron_sword').nbt({CustomModelData: 1})
event.recipes.overgeared.nbt_add_blasting('minecraft:iron_sword', 'minecraft:iron_sword').nbt({CustomModelData: 1}).cookingTime(100)
event.recipes.overgeared.nbt_add_campfire_cooking('minecraft:iron_sword', 'minecraft:iron_sword').nbt({CustomModelData: 1}).cookingTime(600)
```

### Special recipes

`crafting_cloning` copies blueprints, `crafting_cast` fills a tool cast in the crafting grid, and `crafting_initial_cast` makes a clay tool cast. These recipes need no values, and the mod already adds them.

---

## Anvil tiers

Startup scripts can add, change and remove [smithing anvil tiers](Smithing-Anvils#anvil-tiers). They run on the tiers from `config/overgeared-anvil-tiers.json`, before the anvil blocks are registered.
- Tiers are ordered lowest first, and `add` puts a new tier on top.
- Each tier gets its own `overgeared:<id>_smithing_anvil` block. That block needs a model, textures, a loot table and tags from a resource pack or datapack, the same as a tier added in the config file.
- Startup scripts change which blocks are registered, so the server and every client need the same scripts.

```js
// kubejs/startup_scripts/anvil_tiers.js
OvergearedEvents.anvilTiers(event => {
  event.add('mythril').aliases('above_c')
    .hammerTag('overgeared:mythril_smithing_hammers')
    .baseTag('overgeared:mythril_anvil_bases')
    .maxUses(0)
  event.get('tier_a').enabled(true)
  event.get('stone').blueprint(true)
  event.remove('tier_b')
})
```

```js
// modjs/startup_scripts/anvil_tiers.js
StartupEvents.overgearedAnvilTiers(event => {
  event.add('mythril').aliases('above_c')
    .hammerTag('overgeared:mythril_smithing_hammers')
    .baseTag('overgeared:mythril_anvil_bases')
    .maxUses(0)
  event.get('tier_a').enabled(true)
  event.get('stone').blueprint(true)
  event.remove('tier_b')
})
```

| Method | What it does |
|---|---|
| `add(id)` | Adds a tier above the others, or returns the existing tier with that id |
| `get(id)` | Returns the tier with that id, or `null` |
| `remove(id)` | Removes a tier. Placed anvils of that tier are lost. `stone` and `iron` always come back, so disable them instead. |
| `getIds()` | The tier ids, lowest first |
| `.aliases(...)` | Extra names that recipes can use in their `tier` |
| `.enabled(bool)` | Disabled tiers stay registered but are hidden from creative tabs and recipe viewers, and can't be built |
| `.blueprint(bool)` | Whether the anvil has a blueprint slot |
| `.maxUses(int)` | Crafts before the anvil breaks (`0` means never) |
| `.fallBlock(id)` | The block the anvil turns into when it lands after falling (`''` means it lands as itself) |
| `.hammerTag(tag)`, `.baseTag(tag)` | The hammer and base-block tags (defaults `overgeared:<id>_smithing_hammers` and `overgeared:<id>_anvil_bases`) |
