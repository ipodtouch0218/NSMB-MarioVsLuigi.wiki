## PlayerData struct

Represents a player that is connected to the room. Does *NOT* represent a MarioPlayer, which is the entity a player controls.

## Members

| Member | Description | Access |
|--------|-------------|--------|
| `playerRef` | A unique number identifying this player. Not guaranteed to be contiguous between all players in the room. | Read only |
| `team` | The team the player is currently assigned to. Changing it will change the team of their Mario, if they are controlling one. | Read / Write |
| `isRoomHost` | Whether or not the player is the room host. Writing `false` will do nothing, as at least one player must always be host. | Read / Write |
| `wins` | The number of wins the player has achieved within this room. | Read / Write |
| `ping` | The current ping of the player, in milliseconds. | Read only |
| `isSpectator` | Whether or not the player is spectating. Does not include spectation after losing all lives. | Read only |
| `character` | The player's chosen character index. | Read only |
| `palette` | The player's chosen palette index. | Read only |
| `inputs` | Returns the player's current [`Input`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-Input)s. Not available during the pre-game lobby. | Read only |
