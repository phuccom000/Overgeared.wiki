# Commands

Both commands need **operator permission level 2** and are the same on 1.20.1 and 1.21.1.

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
