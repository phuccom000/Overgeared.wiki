# Mod Compatibility

| Mod | 🟦 1.20.1 Forge | 🟦 1.20.1 Fabric | 🟩 1.21.1 NeoForge | 🟩 1.21.1 Fabric | What it does |
|---|:-:|:-:|:-:|:-:|---|
| **JEI** | ✅ | ✅ | ✅ | ✅ | Recipe categories for forging (stone and steel anvils), knapping, flint knapping, alloying, nether alloying, casting, cooling, grinding and fletching. 🟩 adds a Drafting Table category. |
| **EMI** | – | – | ✅ | ✅ | Full EMI plugin with the same categories, plus Dragon's Breath and potion fletching |
| **Curios** | ✅ | – | – | – | Quality attribute bonuses apply to items in Curios slots |
| **Accessories** | ✅ | ✅ | – | – | Quality attribute bonuses apply to items in Accessories slots |
| **Valkyrien Skies** | ✅ | ✅ | – | – | Block mass values for anvils (`vs_mass`). The anvil distance check works correctly for anvils on ships. |
| **Sable** | – | – | ✅ | ✅ | Water detection for cooling heated items on Sable physics structures |
| **Polymorph** | – | – | ✅ | – | Pick between conflicting forging recipes on smithing anvils |
| **Advanced Loot Info** | – | – | ✅ | – | Shows quality in loot previews |
| **Spelunkery** | ✅ | ✅ | ✅ | ✅ | The diamond grindstone counts as a grindstone (optional tag entry) |

## Other mods' metals

- **Silver:** any `forge:ingots/silver` (🟦) or `c:ingots/silver` (🟩) can be heated into a Heated Silver Ingot and used in casting.
- **Steel:** Overgeared steel is tagged with the common steel tags, so other mods' steel ingots can be used where Overgeared asks for steel by tag.
- **Copper nuggets:** casting accepts `forge:nuggets/copper` (🟦) or `c:nuggets/copper` (🟩).

## Making other mods' gear use Overgeared

Write `overgeared:forging` recipes for their tool heads and armor, then use `overgeared:crafting_shapeless` to assemble the tools so quality carries over. See [[Datapacks and Recipes]].
