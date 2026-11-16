# Commands

`/setforgingquality` and `/givecast` need **operator permission level 2** and are the same on every version. 🟪 **26.3** also has `/overgeared guide`, which anyone can use.

## `/setforgingquality <quality>`

Sets the quality of the item in your main hand.

- `quality`: `poor`, `well`, `expert`, `perfect` or `master`

```
/setforgingquality master
```

## `/givecast <toolType> [quality] [material]`

Gives you an empty, fired tool cast.

- `toolType`: a casting tool type such as `sword`, `pickaxe`, `axe`, `shovel`, `hoe` or `hammer`
- `quality` (optional, default none): `poor`, `well`, `expert`, `perfect` or `master`
- `material` (optional, default `clay`): which cast to give, `clay` for a Clay Tool Cast or `nether` for a Nether Tool Cast

```
/givecast pickaxe perfect nether
```

## `/overgeared guide` 🟪

🟪 **26.3 only.** Gives you a copy of the Overgeared guide book. No permission level is needed.

Every player also gets the book the first time they join a world, unless the server option `giveGuideBookOnFirstJoin` is off.

```
/overgeared guide
```
