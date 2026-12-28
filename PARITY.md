# Parity with Item Signs

Upstream: `Roundaround/mc-item-signs`, branch `main`, commit `8a05439b4f633144f39358adb7aada258a4b0289`.

| Upstream | Here |
|---|---|
| Right-click a side without text to hang one item | Same |
| Right-click again takes it off, even with another item in hand | Same |
| Creative: the item is not used up, and taking it off gives nothing | Same |
| Sneaking: the item acts first, the sign takes it only when the item did nothing | The mod cannot ask what an item did. It leaves block items, spawn eggs, flint and steel, fire charges, armour stands, item frames, paintings, minecarts, rockets, brushes, end crystals, powder snow buckets and the debug stick to the game, and hangs the rest. A tool of another mod with its own use is hung instead. |
| A sign side with text is left to the game | Same. The text filter of a player is not looked at. |
| Dyes and ink do nothing on an empty side, so they are hung; honeycomb waxes | Same |
| Waxed signs, adventure mode and spectators cannot change items | Same |
| Spawn protection and world border | Same (`player_may_interact`) |
| A hanging sign under a hanging sign makes a chain | Same |
| Item frame sounds on adding and taking off | Same |
| The items drop when the sign is broken, blown up, loses its support, is pushed or replaced | Same, seen from the list of block changes, one tick later. A check every second catches changes made while the mod was away. `/setblock` or `/fill` over a sign drops the items; upstream deletes them when the command clears the old block first. |
| An item is drawn on the sign as on a shelf, larger for flat items than for blocks | Same numbers. Whether an item counts as a block model is judged from the block's shape, so thin block models such as trapdoors sit like flat items. |
| Items are saved with the world | Saved in the mod's own save file, written at once |
| Removes leftover entities of the Better Hanging Signs data pack | Not ported |
| Fix for the Enhanced Block Entities mod | Not needed, that mod does not exist here |

## Better than the original

| What | Proof |
|---|---|
| No allocation per frame to draw the items. Upstream makes a new `ItemStackRenderState` per item and frame (`AbstractSignRendererMixin.java`). | Test "a hundred signs in view are gathered for drawing without an allocation" |
