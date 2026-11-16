# Grinding and Polishing

Overgeared adds three things to the **Grindstone**, plus anything else in the tag `overgeared:grindstones`, which also includes Spelunkery's diamond grindstone if that mod is installed. To use them, **sneak and right-click** the grindstone with the item in your **main hand**. The game checks them in this order:

## 1. Grinding recipes

If the item has an `overgeared:grinding` recipe, it turns into that recipe's output. By default, a **Diamond** becomes a **Diamond Shard**, which is the tip for [diamond arrows](Fletching-and-Arrows).

## 2. Polishing

Forged or cast tool and weapon parts with quality come out **Unpolished**. Armor and shields skip this step.

- **Unpolished parts can't be used in crafting.**
- One sneak-right-click polishes one item.
- If the item is still **Heated**, polishing works but costs **one quality level**. Cool it first. See [[Heated Metals and Tongs]].

Turn polishing off for a recipe with `"has_polishing": false` in forging recipes or `"need_polishing": false` in casting recipes.

## 3. Repairing durability

Damaged items can be repaired on the grindstone:

- Each grind restores `damageRestore` (10%) of max durability.
- Each grind also **permanently lowers** the item's max durability by `durabilityReduce` (5%), down to a minimum of 10% of the original.
- It also repairs **Broken** items (see [Quality](Quality#breaking-at-zero-durability)).

| Config | Default | Effect |
|---|---|---|
| `grindingToggle` | `true` | Turns durability repair on or off |
| `grindingBlacklist` | elytra, wooden tongs, fired tool cast | Items or `#tags` that can't be repaired this way |
| `damageRestore` | 0.1 | Fraction of durability restored per grind |
| `durabilityReduce` | 0.05 | Fraction of max durability lost per grind |

Datapacks can add to the blacklist with `data/<namespace>/grinding_blacklist/*.json`. See [[Datapacks and Recipes]].

> 🟩🟪 **1.21.1 and 26.3:** If `requireCrouchForForgingGrinding` is `false`, you don't need to sneak to polish.
