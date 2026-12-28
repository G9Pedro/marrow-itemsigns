# Item Signs (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Item Signs in the game](./docs/cover.webp)
<!-- /pictures -->

An unofficial Marrow port of [Item Signs](https://github.com/Roundaround/mc-item-signs) by Roundaround for Minecraft `26.4.1`, written new in Blood after the behaviour of the upstream mod.

Not made by, endorsed by, or affiliated with Roundaround or the upstream Item Signs project.

## Install

In the Marrow launcher, or `marrow add itemsigns`.

## Status

Its in-game test, [`tests/e2e/itemsigns.json`](./tests/e2e/itemsigns.json), passes in the real Minecraft 26.4.1.

Tested with `SimHost` tests and a fuzz run against Marrow SDK `v0.3.18`. Where the item sits on each sign is worked out from Minecraft's numbers and has not been looked at in the game.

## What it does

Put an item on an empty side of any sign, like a flat item frame.

- Right-click a side without text with an item to hang one of it there. Each side holds its own item.
- Right-click again to take it off. A creative player gets nothing back, as with an item frame.
- Sneak and right-click for items that the game would otherwise use on the sign, such as honeycomb. Sneaking leaves blocks and tools with their own use alone.
- A waxed sign keeps its items and cannot be changed.
- When the sign goes, however it goes, its items drop.

The mod has no options. It is needed on the server and on every player's game.

## Limits

- A stack whose data is larger than 65,256 bytes, or which carries an unopened loot table, is not taken.
- The save of all sign items stops at 12 MiB; no more items are taken then.
- Items with more than 8 KiB of data are drawn as the plain item.
- The items on signs are saved apart from the world and the players. After a crash, an item put on or taken off shortly before can be lost or doubled.

## Better than the original

- **Nothing is allocated to draw the items.** Upstream makes a new render state for every item on every sign in every frame.

See [PARITY.md](PARITY.md) for every feature and difference.

## Licence

The new code is MIT (`LICENSE`). The upstream mod is MIT, copy in `LICENSE-UPSTREAM`.
