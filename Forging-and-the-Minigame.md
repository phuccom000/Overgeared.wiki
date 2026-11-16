# Forging and the Minigame

## Steps

1. **Open the anvil** by right-clicking it without a hammer. Put your ingredients in the 3×3 grid in the recipe's pattern. Heated ingots are usually required (see [[Heated Metals and Tongs]]). Add a [blueprint](Blueprints) if you have one.
2. **Hold a smithing hammer.**
3. **Start forging** by **sneaking and right-clicking** the anvil. The minigame bar appears.
4. **Strike** by **right-clicking** the anvil (not sneaking). Each strike is graded by where the marker is.
5. **Finish.** When the required hits (`hammering`) are done, the result goes to the output slot with a quality based on your score.
6. **Cancel** by sneaking and right-clicking again.

> 🟩🟪 **1.21.1 and 26.3:** The server option `requireCrouchForForgingGrinding` (default `true`) decides whether you have to sneak to start or cancel forging and grindstone polishing. Set it to `false` to start with a plain right-click and cancel by right-clicking somewhere other than the anvil.

### Messages you might see
| Message | Meaning |
|---|---|
| *There is no valid recipe!* | The grid doesn't match a recipe. With the `doLimitedCrafting` gamerule on, you also need to have unlocked the recipe. |
| *This recipe does not have quality modifier* | The recipe has no quality and doesn't need the minigame, so just strike it. |
| *Incorrect hammer tier* | See [Smithing Anvils](Smithing-Anvils#tiered-hammers-optional). |
| *Minigame is disabled!* | The server turned `enableMinigame` off. |

## The minigame

A marker moves back and forth along a bar that has two target zones:

- **Perfect zone** (center): a strike here counts as **PERFECT!**
- **Good zone** (around it): a strike here counts as **GOOD!**
- Anywhere else is a **MISS!**

After each strike, the zones **shrink** by a set factor, down to a minimum size, and **move** to a new spot. The marker **speeds up** a little after each strike, up to a maximum speed.

The HUD shows `Hits Left: N | Perfect: P Good: G Miss: M`. You can move it with the client option `overlayHeight` and hide the popups with `PopupVisible`.

### Scoring

```
score = (perfect + 0.6 × good) / total hits
```

| Score | Quality |
|---|---|
| above `perfectQualityScore` (0.9) | **Perfect** |
| ≥ `expertQualityScore` (0.6) | **Expert** |
| ≥ `wellQualityScore` (0.3) | **Well** |
| below that | **Poor** |

When the result is **Perfect**, there's a `masterQualityChance` (5% by default) that it becomes **Masterwork**.

### Difficulty

The minigame's zone size, shrink rate and marker speed come from one of these profiles:

- **Default (No Blueprint)** is used when no blueprint is in the anvil.
- **Poor, Well, Expert, Perfect or Master** is used to match the blueprint's quality. A better blueprint allows better results but makes the minigame harder.
- A recipe can also force a profile with `quality_difficulty`. The netherite ingot recipe forces **master**.

You can change every value in the **[[Configuration]]**.

## Things that limit the result

After scoring, the result's quality can be changed by:

1. **The blueprint cap.** Recipes with a `blueprint` type cap at **Well** without a matching blueprint, and at the blueprint's quality with one. See [[Blueprints]].
2. **The recipe minimum.** `minimum_quality` raises low results up to that floor.
3. **Ingredient quality.** When `ingredientsDefineQuality` is on, the result can't be better than the best quality among the ingredients. If an ingredient is **Master**, a Perfect result has a `masterFromIngredientChance` (50%) chance to become Master.
4. **Failure rolls**, for recipes with a `result_failed`:
   - **Poor** always fails.
   - **Well** fails `failOnWellQualityChance` of the time (10%).
   - **Expert** fails `failOnExpertQualityChance` of the time (5%).
   - **Perfect** and **Master** never fail.

   A failed forge gives the failure item instead. For example, a failed Netherite Ingot gives 4 Netherite Scrap and failed Shears give an Iron Ingot.

## After forging

- **Quenching.** Recipes with `need_quenching` give a *Heated* result that you have to cool first. See [[Heated Metals and Tongs]].
- **Polishing.** Tool and weapon parts with quality come out *Unpolished* and need a grindstone. See [[Grinding and Polishing]].
- **Maker's mark.** With `enableAuthorTooltips` on, quality items show *"Made by &lt;player&gt;"*.

## Recipes without quality

Plates, buckets, tongs and similar items have `has_quality: false`. You just strike the anvil the required number of times. A recipe with `needs_minigame: true` (for example shears or the netherite ingot) always runs the minigame, even without quality, because the failure roll depends on your score.

If the server turns `enableMinigame` off, recipes finish with no minigame and no quality.
