# Mod Compatibility

| Mod | 🟦 1.20.1 Forge | 🟦 1.20.1 Fabric | 🟩 1.21.1 NeoForge | 🟩 1.21.1 Fabric | 🟪 26.3 NeoForge | 🟪 26.3 Fabric | What it does |
|---|:-:|:-:|:-:|:-:|:-:|:-:|---|
| **JEI** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Recipe categories for forging (stone and steel anvils), knapping, flint knapping, alloying, nether alloying, casting, cooling, grinding and fletching. 🟩🟪 add a Drafting Table category. |
| **EMI** | – | – | ✅ | ✅ | – | – | Full EMI plugin with the same categories, plus Dragon's Breath and potion fletching |
| **Curios** | ✅ | – | – | – | – | – | Quality attribute bonuses apply to items in Curios slots |
| **Accessories** | ✅ | ✅ | – | – | – | – | Quality attribute bonuses apply to items in Accessories slots |
| **Valkyrien Skies** | ✅ | ✅ | – | – | – | – | Block mass values for anvils (`vs_mass`). The anvil distance check works correctly for anvils on ships. |
| **Sable** | – | – | ✅ | ✅ | – | – | Water detection for cooling heated items on Sable physics structures |
| **Polymorph** | – | – | ✅ | – | – | – | Pick between conflicting forging recipes on smithing anvils |
| **Advanced Loot Info** | – | – | ✅ | – | – | – | Shows quality in loot previews |
| **Spelunkery** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | The diamond grindstone counts as a grindstone (optional tag entry) |
| **KubeJS** | ✅ | ✅ | ✅ | – | – | – | Recipe builders for every Overgeared recipe type, and a startup event that adds or changes smithing anvil tiers. See [KubeJS](#kubejs) below. |
| **ModJS** | – | – | – | – | ✅ | – | Stands in for KubeJS on 26.3: recipe helpers for every Overgeared recipe type and the anvil tier startup event. See [ModJS](#modjs-) below. |
| **Cinematic Interactions** | – | – | – | – | – | ✅ | Overgeared's crafting recipes show in its crafting table previews |

## KubeJS

KubeJS support is built in when KubeJS is installed: 🟦 1.20.1 on Forge and Fabric, 🟩 1.21.1 on NeoForge. (There's no KubeJS for 1.21.1 Fabric or for 🟪 26.3. On 26.3 NeoForge, use [ModJS](#modjs-) instead.)

🟪 **26.3:** EMI, KubeJS, Polymorph, Accessories, Sable, Advanced Loot Info and the forging recipe book are turned off until those mods support 26.3.

### Recipes

Every Overgeared recipe type has a builder under `event.recipes.overgeared`, so you don't need `event.custom({...})`. The required values go in the call; everything else is a chained method. Settings you leave out aren't written, so the defaults from [[Datapacks and Recipes]] apply.

```js
ServerEvents.recipes(event => {
  // A forging key entry can be a plain item/tag, or an object with extra flags
  event.recipes.overgeared.forging('minecraft:iron_sword', [' A ', ' A ', ' B '], {
    A: {item: 'overgeared:heated_iron_ingot', requires_heated: true},
    B: 'minecraft:stick'
  }).tier('iron').hammering(4).blueprint('sword').requiresBlueprint(true)

  event.recipes.overgeared.alloy_smelting('2x overgeared:crude_steel', ['minecraft:iron_ingot', 'minecraft:coal'])
  event.recipes.overgeared.casting('overgeared:copper_axe_head', {copper: 27}, 'axe').needPolishing(true)
  event.recipes.overgeared.cooling('minecraft:iron_ingot', 'overgeared:heated_iron_ingot')
  event.recipes.overgeared.rock_knapping('minecraft:flint', 'minecraft:cobblestone', ['xx ', 'x  ', '   '])
})
```

| Recipe type | Required values (in order) | Common chained methods |
|---|---|---|
| `forging` | result, pattern, key | `tier`, `hammering`, `blueprint`, `requiresBlueprint`, `hasQuality`, `needsMinigame`, `hasPolishing`, `needQuenching`, `showNotification`, `minimumQuality`, `qualityDifficulty`, `resultFailed`, `category` |
| `rock_knapping` | result, ingredient, pattern (`x` = chipped spot) | `mirrored` |
| `fletching` | 🟦 result, `{tip, shaft, feather}` · 🟩 result | `potion`, `resultTipped`, `resultLingering` · 🟩 also `tip`, `shaft`, `feather`, `tippedTag`, `lingeringTag` |
| `alloy_smelting`, `nether_alloy_smelting` | result, ingredients | `experience`, cooking time, `category`, `group` |
| `shaped_alloy_smelting`, `shaped_nether_alloy_smelting` | result, pattern, key | `experience`, cooking time, `category`, `group` |
| `casting`, `cast_smelting`, `cast_blasting` | result, `{material: amount}`, tool type | `needPolishing`, `experience`, cooking time |
| `cooling`, `grinding` | output, input | |
| `item_to_tooltype` | item, tool type | |
| `crafting_shapeless` | result, ingredients | `category`, `group` |
| `nbt_smelting`, `nbt_blasting` | result, ingredient | `experience`, cooking time |
| 🟦 `nbt_add_smelting`, `nbt_add_blasting`, `nbt_add_campfire_cooking` | result, ingredient | `nbt({...})`, `experience`, cooking time |
| 🟩 `campfire_heating` | result, ingredient | `experience`, cooking time |

The cooking time method is `cookingTime(...)` on 🟦 1.20.1 and `cookingtime(...)` on 🟩 1.21.1.

**Ingredient flags.** Write these inside the ingredient object, next to `item` or `tag`. They only work on a single item or tag, not a list.
- Forging key: `requires_heated`, `transfer_nbt`
- Shapeless crafting: `remainder`, `durability_decrease` (for example `{item: 'minecraft:shears', remainder: true, durability_decrease: 1}`)
- 🟦 Fletching tipped and lingering results: `tag` (for example `resultTipped({item: 'minecraft:tipped_arrow', count: 4, tag: 'Potion'})`)

### Anvil tiers

The startup event `OvergearedEvents.anvilTiers` edits the smithing anvil tiers from `config/overgeared-anvil-tiers.json` before their blocks are registered. Tiers are ordered lowest first, and `add` puts a new tier on top. Each tier gets its own `overgeared:<id>_smithing_anvil` block, so it needs assets, a loot table and tags from a resource pack or datapack, just like a tier added in the config file.

```js
// kubejs/startup_scripts/anvil_tiers.js
OvergearedEvents.anvilTiers(event => {
  event.add('mythril').aliases('above_c')
    .hammerTag('overgeared:mythril_smithing_hammers')
    .baseTag('overgeared:mythril_anvil_bases')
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
| `.hammerTag(tag)`, `.baseTag(tag)` | The hammer and base-block tags (defaults `overgeared:<id>_smithing_hammers` and `overgeared:<id>_anvil_bases`) |

Startup scripts change registered blocks, so the server and every client need the same scripts.

## ModJS 🟪

KubeJS has no 26.3 build, so on 🟪 **26.3 NeoForge** the same features work with [ModJS](https://www.curseforge.com/minecraft/mc-mods/modjs) instead. (ModJS has no Fabric build.) Scripts go in `modjs/` instead of `kubejs/`, and the calls are named a little differently:

| | KubeJS (🟦🟩) | ModJS (🟪) |
|---|---|---|
| Recipes | `event.recipes.overgeared.forging(...)` | `OvergearedRecipes.of(event).forging(...)` |
| Recipe type names | `alloy_smelting`, `crafting_shapeless`, … | camelCase: `alloySmelting`, `craftingShapeless`, … |
| Anvil tiers | `OvergearedEvents.anvilTiers(event => ...)` | `StartupEvents.overgearedAnvilTiers(event => ...)` |

### Recipes

```js
// modjs/server_scripts/overgeared.js
ServerEvents.recipes(event => {
  const og = OvergearedRecipes.of(event)
  og.forging('minecraft:iron_sword', [' A ', ' A ', ' B '], {
    A: {item: 'overgeared:heated_iron_ingot', requires_heated: true},
    B: 'minecraft:stick'
  }).tier('iron').hammering(4).blueprint('sword').requiresBlueprint(true)

  og.alloySmelting('2x overgeared:crude_steel', ['minecraft:iron_ingot', 'minecraft:coal'])
  og.casting('minecraft:copper_axe', {copper: 27}, 'axe').needPolishing(true)
  og.cooling('minecraft:iron_ingot', 'overgeared:heated_iron_ingot')
  og.rockKnapping('minecraft:flint', 'minecraft:cobblestone', ['xx ', 'x  ', '   ']).id('mypack:flint')
})
```

| Method | Required values (in order) | Chained methods |
|---|---|---|
| `forging` | result, pattern, key | `tier`, `hammering`, `blueprint` (a type or a list), `requiresBlueprint`, `hasQuality`, `needsMinigame`, `hasPolishing`, `needQuenching`, `showNotification`, `minimumQuality`, `qualityDifficulty`, `resultFailed`, `category` |
| `rockKnapping` | result, ingredient, pattern (`x` = chipped spot) | `mirrored` |
| `fletching` | result | `tip`, `shaft`, `feather`, `potion`, `resultTipped`, `resultLingering`, `tippedTag`, `lingeringTag` |
| `alloySmelting` (up to 4), `netherAlloySmelting` (up to 9) | result, ingredients | `experience`, `cookingTime`, `category`, `group` |
| `shapedAlloySmelting`, `shapedNetherAlloySmelting` | result, pattern, key | `experience`, `cookingTime`, `category`, `group` |
| `casting`, `castSmelting`, `castBlasting` | result, `{material: amount}`, tool type | `needPolishing`, `experience`, `cookingTime`, `category`, `group` |
| `cooling`, `grinding` | output, input | |
| `itemToTooltype` | item, tool type | |
| `craftingShapeless` | result, ingredients | `category`, `group` |
| `nbtSmelting`, `nbtBlasting`, `campfireHeating` | result, ingredient | `experience`, `cookingTime`, `category`, `group` |
| `craftingCloning`, `craftingCast`, `craftingInitialCast` | (none) | `category` |

- Every recipe also takes `.id('mypack:name')`. Without it, ModJS picks an id under `modjs:`.
- Settings you leave out aren't written, so the defaults from [[Datapacks and Recipes]] apply. A method the recipe type doesn't have, like `.tier()` on `cooling`, is a script error.
- Ingredient flags work as with KubeJS: `requires_heated` and `transfer_nbt` on forging keys, and `remainder` and `durability_decrease` on shapeless ingredients. They only work on a single item or tag.
- ModJS's own `event.remove({type: 'overgeared:forging'})`, `replaceInput` and `replaceOutput` work on Overgeared recipes too.

### Anvil tiers

`StartupEvents.overgearedAnvilTiers` takes the same `add`, `get`, `remove` and `getIds` calls, and the same tier methods, as the [KubeJS event](#anvil-tiers):

```js
// modjs/startup_scripts/anvil_tiers.js
StartupEvents.overgearedAnvilTiers(event => {
  event.add('mythril').aliases('above_c')
    .hammerTag('overgeared:mythril_smithing_hammers')
    .baseTag('overgeared:mythril_anvil_bases')
  event.get('tier_a').enabled(true)
  event.remove('tier_b')
})
```

The server and every client need the same startup scripts.

## Other mods' metals

- **Silver:** any `forge:ingots/silver` (🟦 Forge), `c:silver_ingots` (🟦 Fabric) or `c:ingots/silver` (🟩🟪) can be heated into a Heated Silver Ingot and used in casting.
- **Steel:** Overgeared steel is tagged with the common steel tags, so other mods' steel ingots can be used where Overgeared asks for steel by tag.
- **Copper nuggets:** casting accepts `forge:nuggets/copper` (🟦 Forge), `c:copper_nuggets` (🟦 Fabric) or `c:nuggets/copper` (🟩🟪).

## Making other mods' gear use Overgeared

Write `overgeared:forging` recipes for their tool heads and armor, then use `overgeared:crafting_shapeless` to assemble the tools so quality carries over. See [[Datapacks and Recipes]].
