## Coin component

Represents a coin. Can be a respawning one that's baked into the stage, one spawned from an enemy taking damage, a dotted coin, or a purple coin as an objective in the Coin Runners gamemode, depending on the [`CoinType`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-CoinType)

## Fields

| Field | Type | Description | Access |
|-------|------|-------------|--------|
| `coinType` | [`CoinType`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-CoinType) | ... | Read / Write |
| `lifetime` | `ushort` | ... | Read / Write |
| `uncollectableFrames` | `byte` | ... | Read / Write |
| `isCollected` | `bool` | Whether or not the coin is collected. Used to make stage coins invisible, and to prevent multiple entities from collecting the same coin for dynamically spawned coins. | Read / Write |
| `isCurrentlyDotted` | `bool` | Whether or not the coin is "dotted", where an entity that can collect coins must touch it to change it back to normal. Used in Ghost House. | Read / Write |
| `dottedChangeFrames` | `bool` | A timer that counts down when a dotted coin is changing into a normal coin, in frames. | Read / Write |