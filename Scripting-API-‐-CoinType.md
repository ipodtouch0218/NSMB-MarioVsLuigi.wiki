## CoinType enum

Represents the possible [`Coin`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-Coin) types. Is a flag, so each state can be individually set.

## Values

| Name | Value | Description |
|------|-------|-------------|
| `bakedInStage` | `1` | Floating coin, doesn't automatically despawn and respawns when the stage is refreshed. |
| `dotted` | `2` | Dotted coin, becomes collectable 1 second after an entity tries to pick up the coin. |
| `objective` | `4` | Purple coin for the Coin Runners gamemode's objective. |