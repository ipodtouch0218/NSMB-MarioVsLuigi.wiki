## CoinItem struct

An item that can be spawned by collecting enough yellow [`Coin`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-Coin)s, or from a tile.

## Fields 

| Field | Type | Description | Access |
|-------|------|-------------|--------|
| `scriptable` | `AssetRef<CoinItemAsset>` | ... | Read / Write |
| `lifetime` | `int` | ... | Read / Write |
| `spawnReason` | `PowerupSpawnReason` | ... | Read / Write |
| `blockSpawn` | `bool` | ... | Read / Write |
| `launchSpawn` | `bool` | ... | Read / Write |
| `blockSpawnOrigin` | [`FPVector2`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-FPVector2) | ... | Read / Write |
| `blockSpawnDestination` | [`FPVector2`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-FPVector2) | ... | Read / Write |
| `blockSpawnAnimationLength` | `byte` | ... | Read / Write |
| `spawnAnimationFrames` | `byte` | ... | Read / Write |
| `parentMarioPlayer` | `EntityRef` | ... | Read / Write |