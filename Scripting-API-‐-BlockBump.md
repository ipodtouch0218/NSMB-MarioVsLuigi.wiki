## BlockBump component

Represents a tile that was "bumped" by a player or other entity.

## Fields

| Field | Type | Description | Access |
|-------|------|-------------|--------|
| `lifetime` | `byte` | The remaining lifetime for the entity, in frames. Automatically decremented and removed when `lifetime` = 0. | Read / Write |
| `startTile` | `AssetRef<StageTile>` | ... | Read / Write |
| `resultTile` | `StageTileInstance` | The tile to write to the tilemap after the `BlockBump`'s `lifetime` = 0. | Read / Write |
| `powerup` | `AssetRef<EntityPrototype>` | The powerup to spawn after the `BlockBump`'s `lifetime` = 0. | Read / Write |
| `isDownwards` | `bool` | Whether or not the blockbump is moving downwards (`false`) or upwards (`true`). | Read / Write |
| `origin` | [`FPVector2`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-FPVector2) | ... | Read / Write |
| `tile` | `IntVector2` | The integer coordinates of the tile that was bumped. | Read / Write |
| `owner` | `EntityRef` | The entity that initiated the `BlockBump`. | Read / Write |
| `allowSelfDamage` | `bool` | Whether or not the `BlockBump` can damage the `owner`. | Read / Write |
| `hasBumped` | `bool` | ... | Read / Write | 