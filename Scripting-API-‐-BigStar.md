## BigStar component

Represents a Big Star, the main collectable in the Star Chasers gamemode.

## Fields

| Field | Type | Description | Access |
|-------|------|-------------|--------|
| `isStationary` | `bool` | If the Big Star is a stationary one, spawned naturally by the game. If `false`, it represents a moving Big Star spawned via player damage. | Read / Write |
| `lifetime` | `ushort` | The remaining lifetime of the Big Star, in frames. Only used if `isStationary` is `false`. | Read / Write |
| `uncollectableFrames` | `byte` | The remaining time a Big Star will be uncollectable by players after spawning, in frames. Only used if `isStationary` is `false`. | Read / Write |
| `speed` | `FP` | The horizontal movement speed of the Big Star. Only used if `isStationary` is `false`. | Read / Write |
| `bounceForce` | `FP` | The vertical bounce velocity of the Big Star. Only used if `isStationary` is false. | Read / Write |
| `facingRight` | `bool` | Whether the star is moving to the right (`true`) or left (`false`). Only used if `isStationary` is `false`. | Read / Write |