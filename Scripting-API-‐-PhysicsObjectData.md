## PhysicsObjectData struct

Stores specialized information about a [`PhysicsObject`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-PhysicsObject)'s contacts.

## Fields

| Field | Type | Description | Access |
|-------|------|-------------|--------|
| `physicsFlags` | `PhysicsFlags` | Bitfield containing info about what the directions a physics object is currently touching. | Read / Write |
| `floorAngle` | `FP` | The angle of the steepest floor this physics object is touching. | Read / Write |