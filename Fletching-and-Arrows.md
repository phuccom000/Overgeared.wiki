# Fletching and Arrows

## Fletching Station

**Right-click a vanilla Fletching Table** with your main hand to open the fletching station. It has four inputs:

| Slot | Purpose |
|---|---|
| **Tip** | Flint, an arrow head, a diamond shard or glowstone dust |
| **Shaft** | A stick, or an arrow for spectral arrows |
| **Feather** | A feather |
| **Potion** | Optional. A potion makes tipped arrows and a lingering potion makes lingering arrows. |

Server option: `enableFletchingRecipes` (turns the station and its creative tab on or off).

## Arrow types

| Arrow | Tip | Output | Notes |
|---|---|---|---|
| Arrow | Flint | 4 | Can be tipped or lingering |
| **Iron Arrow** | Iron Arrow Head | 4 | Stronger than vanilla |
| **Steel Arrow** | Steel Arrow Head | 4 | Stronger than iron |
| **Diamond Arrow** | Diamond Shard | 4 | Strongest |
| Spectral Arrow | Glowstone Dust (with an Arrow as the shaft) | 1 | |
| **Lingering Arrow** | Any arrow with a lingering potion | 4 | Leaves an area-effect cloud where it lands |

Iron, steel and diamond arrows can also be crafted in a crafting table, stacked top to bottom: tip / stick / feather.

**Arrow heads:**
- **Iron Arrow Head**: forged from iron nuggets (2 hits, stone tier)
- **Steel Arrow Head**: forged from steel nuggets (3 hits, iron tier)
- **Diamond Shard**: grind a diamond on a grindstone (see [[Grinding and Polishing]])

Every arrow type has tipped and lingering versions, such as *"Steel Lingering Arrow of Swiftness"*.

## Tipping arrows by hand

Hold **arrows in one hand and a potion in the other**, then right-click. One potion bottle tips up to `maxPotionTipping` arrows (default 8). The tooltip shows *"Tipping Uses Left: X/8"*.

| Config | Default | Effect |
|---|---|---|
| `enableTipping` | `true` | Turns hand tipping on or off |
| `enableUpgradeArrowTipping` | `true` | Allows tipping iron, steel and diamond arrows |
| `maxPotionTipping` | 8 | Arrows per potion bottle |

## Dragon's Breath

`enableDragonBreathRecipe` (default `true`) adds a **brewing** recipe for Dragon's Breath, so you can make lingering potions, and from them lingering arrows, without fighting the dragon again.

## Dispensers

Dispensers can shoot iron, steel, diamond and lingering arrows.

## 1.21.1 and 26.3 potions

🟩🟪 **1.21.1 and 26.3** add arrow names for the newer potion effects: *Wind Charging*, *Weaving*, *Oozing* and *Infestation*.
