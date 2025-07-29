## PhysicsObject component

Represents an entity that moves in the world and can collide with solid terrain, both tiles and solid `PhysicsCollider2D`s

## Properties

| Property | Type | Description | Access |
|----------|------|-------------|--------|
| `isUnderwater` | `bool` | Whether or not this physics object is submerged under at least one `Liquid`. An entity is considered to be "submerged" when the middle of its `PhysicsCollider2D` is below the surface of the `Liquid`. | Read only |
| `isTouchingGround` | `bool` | If the physics object is touching the ground. | Read / Write |
| `wasTouchingGround` | `bool` | If the physics object was touching the ground on the previous frame. | Read / Write |
| `isTouchingLeftWall` | `bool` | If the physics object is touching the left-hand wall. | Read / Write |
| `isTouchingRightWall` | `bool` | If the physics object is touching the right-hand wall. | Read / Write |
| `isTouchingCeiling` | `bool` | If the physics object is touching the ceiling. | Read / Write |
| `isOnSlideableGround` | `bool` | If the physics object is touching ground it can slide on, such as a slope. | Read / Write |
| `isOnSlipperyGround` | `bool` | If the physics object is touching slippery ground, such as ice. | Read / Write |
| `isBeingCrushed` | `bool` | If the physics object is being crushed by a moving platform. | Read / Write |
| `wasBeingCrushed` | `bool` | If the physics object was being crushed by a moving platform on the previous frame. | Read / Write |
| `floorAngle` | `FP` | The angle of the floor the physics object is touching. If touching two floors at once, the one with the larger angle is prioritized. | Read / Write |

## Fields

| Fields | Type | Description | Access |
|--------|------|-------------|--------|
| `gravity` | [`FPVector2`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-FPVector2) | The gravity of the object. Units are in Unity units per second squared. | Read / Write |
| `terminalVelocity`| `FP` | The maximum fall speed of the object. The value should be negative, since falling is on the -Y axis. Units are in Unity units per second. | Read / Write |
| `isFrozen` | `bool` | Whether or not the physics object is "frozen". Frozen physics objects will not be automatically moved by the physics system, nor will they collide with other solid objects / terrain. | Read / Write |
| `disableCollision` | `bool` | Whether or not the physics object should not collide with solid terrain. Setting this variable to `true` will still move the object, but it will not collide with anything. | Read / Write |
| `slowInLiquid` | `bool` | Whether or not the physics object should move slowly when within liquids. Enabled by most physics objects to make water feel more impactful. Not enabled by `MarioPlayer`s, since they have their own special water physics. | Read / Write |
| `isWaterSolid` | `bool` | Whether or not the surface of water counts as solid terrain. Used for the Mini Mushroom's water-running functionality. | Read / Write |
| `breakMegaObjects` | `bool` | Whether or not the physics object should break breakable *entities* (such as the Bullet Bill Blaster or Pipe). Does *not* include breaking breakable tiles. | Read / Write |
| `velocity` | [`FPVector2`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-FPVector2) | The current velocity of the physics object. Units are in Unity units per second, where one tile is equal to 0.5 Unity units. | Read / Write |
| `parent` | `EntityRef` | The "parent" moving platform that the physics object is riding on. When set, the parent's velocity will be added to the physics object's. This variable is automatically set by the PhysicsObjectSystem, any changes will be overridden next frame. | Read / Write |
| `parentVelocity` | [`FPVector2`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-FPVector2) | The velocity of the `parent` entity. | Read / Write |
| `previousFrameVelocity` | [`FPVector2`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-FPVector2) | The velocity of the physics object on the previous frame. Useful for calculating the force at which a physics object hit solid terrain. This variable is automatically set by the PhysicsObjectSystem, any changes will be overridden next frame. | Read / Write | 
| `currentData` | [`PhysicsObjectData`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-PhysicsObjectData) | Contains specialized information about the state of the physics object, such as its contact flags and floor angle. This variable is set automatically by the PhysicsObjectSystem, any changes will be overridden next frame. | Read / Write |
| `previousData` | [`PhysicsObjectData`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-PhysicsObjectData) | Contains the [`PhysicsObjectData`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-PhysicsObjectData) for the previous frame. This variable is set automatically by the PhysicsObjectSystem, any changes will be overridden next frame. | Read / Write |
| `hoverFrames` | `byte` | How many frames to "hover" in mid air. Used to allow objects to skip over 1-block gaps in tiles if they're moving fast enough. Set to 3 when leaving the ground by running off a ledge, and is automatically decremented by the PhysicsObjectSystem. | Read / Write |
| `contacts` | [`list<PhysicsContact>`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-PhysicsContact) | List of the current `PhysicsContact`s this physics object is colliding with. Useful for determining what a physics object is touching for special effects. | Read / Write |
| `liquidContacts` | `hash_set<EntityRef>` | List of the current `Liquid`s this physics object is colliding with. Useful for determining if the physics object is colliding with a liquid, if not "underwater" yet. | Read / Write |
| `underwaterCounter` | `byte` | Counter used to keep track of if the physics object is underwater, in the case of overlapping `Liquid`s. Recommend not touching this variable. | Read / Write |