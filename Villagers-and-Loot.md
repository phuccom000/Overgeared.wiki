# Villagers and Loot

## Smith villagers

**Weaponsmiths, Toolsmiths and Armorers**:
- sell their usual tools, weapons and armor with a **random quality**;
- add **forged-item trades**, also with quality. Copper and stone gear unlocks at villager level 1, iron and golden gear at level 2, and steel gear at level 3; and
- add two level-1 steel trades:
  - **2 Emeralds** for 1 Steel Ingot
  - **2 Steel Ingots** for 1 Emerald

🟪 **26.3:** These trades are datapack files (`data/overgeared/villager_trade/`), so you can change or remove them. They also include copper and spear trades. See [Datapacks and Recipes](Datapacks-and-Recipes#villager-trades-).

## Wandering Trader

Wandering Traders sometimes sell **Smithing Blueprints** with a random type and quality:

| Quality | Price |
|---|---|
| Poor | 8 Emeralds |
| Well | 16 Emeralds |
| Expert | 32 Emeralds |
| Perfect | 64 Emeralds |
| Master | 128 Emeralds |

## Loot chests and mob drops

When `enableLootQuality` is on, tools, weapons and armor from loot tables roll a quality using weights (`weightPoorQuality` … `weightMasterQuality`, default **50 / 30 / 10 / 5 / 1**). Set a weight to 0 to stop that quality from rolling.

🟪 **26.3:** Steel Ingots and the Diamond Upgrade Smithing Template can also be found in **trial chamber vaults** (more often in ominous vaults) and **abandoned camp** chests.

`enableMobDropQuality` applies the same weights to items dropped by mobs.
- 🟦 **1.20.1:** Includes equipment the mob was holding or wearing.
- 🟩🟪 **1.21.1 and 26.3:** Covers entity loot tables. It needs `enableLootQuality` to be on.

On Forge and NeoForge this is done with a global loot modifier. On Fabric it's a loot function. 🟩 1.21.1 NeoForge also supports **Advanced Loot Info**, so its loot tooltips show quality.
