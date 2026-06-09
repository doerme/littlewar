# Hearthstone Battlegrounds Season 3 Data

Source: HearthstoneJSON build `162867`, corresponding to Hearthstone patch `25.2.0`.

Downloaded files:

- `cards.enUS.json`: raw English HearthstoneJSON card data.
- `cards.zhCN.json`: raw Simplified Chinese HearthstoneJSON card data.
- `battlegrounds-pool.enUS.full.json`: English Battlegrounds pool minions with original fields.
- `battlegrounds-pool.zhCN.full.json`: Simplified Chinese Battlegrounds pool minions with original fields.
- `battlegrounds-pool.enUS.compact.json`: English compact data for game prototyping.
- `battlegrounds-pool.zhCN.compact.json`: Simplified Chinese compact data for game prototyping.
- `manifest.json`: source, filter, and count metadata.

Pool filter:

```js
card.set === "BATTLEGROUNDS" &&
card.type === "MINION" &&
card.isBattlegroundsPoolMinion === true
```

The compact files include `image` and `art` URLs derived from HearthstoneJSON's image service, but the image files themselves are not downloaded.

Note: Hearthstone card names, text, and art are Blizzard assets. Use these files for private prototyping or study; replace protected content before publishing a commercial or public game.
