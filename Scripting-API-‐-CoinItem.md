## CoinItem struct

An item that can be spawned by collecting enough yellow coins.

## Fields 

| Field | Type | Description | Access |
|-------|------|-------------|--------|
| `scriptable` | `AssetRef<CoinItemAsset>` | ... | Read / Write |
| `lifetime` | `int` | ... | Read / Write |
| `spawnReason` | `PowerupSpawnReason` | ... | Read / Write |
| `blockSpawn` | `bool` | ... | Read / Write |
| `launchSpawn` | `bool` | ... | Read / Write |
| `blockSpawnOrigin` | `FPVector2` | ... | Read / Write |
| `blockSpawnDestination` | `FPVector2` | ... | Read / Write |
| `blockSpawnAnimationLength` | `byte` | ... | Read / Write |
| `spawnAnimationFrames` | `byte` | ... | Read / Write |
| `parentMarioPlayer` | `EntityRef` | ... | Read / Write |