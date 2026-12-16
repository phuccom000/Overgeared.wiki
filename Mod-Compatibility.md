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
| **KubeJS** | ✅ | ✅ | ✅ | – | – | – | Recipe builders for every Overgeared recipe type, and a startup event that adds or changes smithing anvil tiers. See [[KubeJS and ModJS]]. |
| **ModJS** | – | – | – | – | ✅ | – | Stands in for KubeJS on 26.3: recipe helpers for every Overgeared recipe type and the anvil tier startup event. See [[KubeJS and ModJS]]. |
| **Cinematic Interactions** | – | – | – | – | – | ✅ | Overgeared's crafting recipes show in its crafting table previews |

🟪 **26.3:** EMI, KubeJS, Polymorph, Accessories, Sable, Advanced Loot Info and the forging recipe book are turned off until those mods support 26.3.

## Other mods' metals

- **Silver:** any `forge:ingots/silver` (🟦 Forge), `c:silver_ingots` (🟦 Fabric) or `c:ingots/silver` (🟩🟪) can be heated into a Heated Silver Ingot and used in casting.
- **Steel:** Overgeared steel is tagged with the common steel tags, so other mods' steel ingots can be used where Overgeared asks for steel by tag.
- **Copper nuggets:** casting accepts `forge:nuggets/copper` (🟦 Forge), `c:copper_nuggets` (🟦 Fabric) or `c:nuggets/copper` (🟩🟪).

## Making other mods' gear use Overgeared

Write `overgeared:forging` recipes for their tool heads and armor, then use `overgeared:crafting_shapeless` to assemble the tools so quality carries over. See [[Datapacks and Recipes]].
