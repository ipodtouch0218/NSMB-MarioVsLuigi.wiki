Starting in v2.0.0.0, Mario vs Luigi Online now uses [Photon Quantum](https://doc.photonengine.com/quantum/current/quantum-intro) for its netcode. It is a deterministic, predictive / rollback, ECS netcode where only inputs are shared between clients (after syncing the initial game state). Because only inputs are shared, the game **must** produce the same output given the same input + previous state... if it does not, clients will desync from one another and can only recover by disconnecting from the room. As such it is **very important** that any code you write is deterministic. This determinism requirement introduces some restrictions on what you can / cannot do.


## Simulation vs View
Quantum separates the concept of the "simulation" vs the "view". The simulation is responsible for everything gameplay-relevant: movement code, physics, game mechanics, level data; while the view is responsible for representing the simulation to the player: models, sprites, animations, sounds. The simulation must be able to run without the view -- you can think of the simulation as a computer, where the view is just the monitor.

Everything responsible for the simulation (code, entity prefabs) is located within `Assets/QuantumUser/`, while everything responsible for the view is located in the other folders in `Assets/`.

The simulation and the view should never directly communicate with one another, otherwise determinism would be broken. For example, incrementing a variable on a component in Unity's `Update()` is **never allowed**, and will lead to desyncs (because `Update()` is called depending on the user's framerate). If you need to communicate between the simulation and view, you must use the following techniques:

* View to Simulation
    * [Inputs and Commands](https://doc.photonengine.com/quantum/current/manual/input)
* Simulation to View
    * [Events](https://doc.photonengine.com/quantum/current/manual/quantum-ecs/dsl#events)
    * [Entity View Components](https://doc.photonengine.com/quantum/current/manual/entity-view-component) which can read from the `Frame`.


## Entity Component System
For its simulation logic, Quantum uses an Entity Component System model, rather than a typical object-oriented approach that most Unity games (including MvLO 1.X) use.

#### Entities
Entities are the ECS equivalent to Unity's GameObjects. They do not store anything directly, only the components attached to them can store information. They are identified via their `EntityRef` -- they cannot be passed around as class instances directly.

#### Components
[Components](https://doc.photonengine.com/quantum/current/manual/quantum-ecs/components) are strictly data containers. Unlike Unity's `MonoBehaviour` components, they **do not** execute code, and as such do not have `Start()` or `Update()` methods. [Quantum components should be defined in a file ending in `.qtn`](https://doc.photonengine.com/quantum/current/manual/quantum-ecs/dsl#components) with `Assets/QuantumUser/Simulation`:
```qtn
component ExampleComponent {
    int Number;
}
```
To access this `Number` field, you need a specific entity's `EntityRef` to access:
```csharp
public void PrintNumber(Frame f, EntityRef entity) {
    var exampleComponent = f.Unsafe.GetPointer<ExampleComponent>(entity);
    Log.Debug($"{entity}'s number is {exampleComponent->Number}!");
}
```

#### Systems
[Systems](https://doc.photonengine.com/quantum/current/manual/quantum-ecs/systems) are what actually executes code. Systems exist irrespective of any one entity -- they are effectively global singletons. You cannot add/remove systems while the simulation is running, systems must be created at the start (but they can be enabled/disabled)

> **IMPORTANT:** Systems are executed in the order that they are defined in `SystemSetup.User.cs`, if you don't add your system to this file, it won't ever run!

System classes **must** be stateless, containing no modifiable variables (this is what components on entities are for!). The current state of the game is accessible via the [`Frame`](https://doc-api.photonengine.com/en/quantum/current/class_quantum_1_1_frame.html), which will be passed into your system's `Update()` method. If you need to modify the frame in helper functions, always pass in the `Frame` instance!

The most basic system should inherit from [`SystemMainThread`](https://doc-api.photonengine.com/en/quantum/current/class_quantum_1_1_system_main_thread.html) -- it will run the `Update()` method once per frame:
```csharp
public unsafe class ExampleSystem : SystemMainThread {
    public override void Update(Frame f) {
        Log.Debug($"This runs once per frame! Current frame number: {f.Number}");
    }
}
```
Notice how there's no reference to a specific entity -- this system runs "globally", and would even run without any entities existing. If you want to run code per entity, you can iterate through entities via [filters](https://doc.photonengine.com/quantum/current/manual/quantum-ecs/components#filters), which can match all entities with specific component types. For example:
```csharp
public unsafe class ExampleSystem : SystemMainThread {
    public override void Update(Frame f) {
        // This function will run once *PER FRAME*
        var filter = f.Filter<MarioPlayer, Transform2D>();
        while (filter.NextUnsafe(out EntityRef entity, out MarioPlayer* mario, out Transform2D* transform)) {
            // ...but this loop runs once *PER ENTITY* in the `filter`!
            Log.Debug($"This runs once per frame, per entity with a MarioPlayer component! "
                + $"Current frame number: {f.Number}, current entity: {entity}. Located at position: {transform->Position}");
        }
    }
}
```
If you only ever use a single filter in a given system, you can instead make your system inherit from [`SystemMainThreadFilter<T>`](https://doc-api.photonengine.com/en/quantum/current/class_quantum_1_1_system_main_thread_filter.html), which will automatically create the filter for you and call `Update()` once *per entity in the filter*. The following example functions identically to the previous example:
```csharp
public unsafe class ExampleSystem : SystemMainThreadFilter<ExampleSystem.Filter> {
    public struct Filter {
        // Filters require an EntityRef field...
        public EntityRef Entity;
        
        // ... and can have up to 8 component pointer fields
        // (Note the * at the end of the component types- it's required!)
        public MarioPlayer* Mario;
        public Transform2D* Transform;
    }

    public override void Update(Frame f, ref Filter filter) {
        // Note the "ref Filter filter" parameter!
        // This function will run once *PER ENTITY* in the filter!
        var entity = filter.Entity;
        var transform = filter.Transform;

        Log.Debug($"This runs once per frame, per entity with a MarioPlayer component! "
            + $"Current frame number: {f.Number}, current entity: {entity}. Located at position: {transform->Position}");
    }
}
```
Note how in all these examples, there are **no** member variables within the systems themselves -- all state is derived from the `Frame f` parameter passed in. Do not try to cache the results of polling the `Frame`, such as caching `f.Filter`s or component pointers!


## Simulation restrictions
In simulation code, to preserve determinism, you cannot...
* use `float`ing-point numbers in code, including `Mathf`, `Vector2`, `Vector3`, etc. Instead, fixed-point (FPs) numbers should be used, alongside `FPMath`, `FPVector2`, `FPVector3`, etc.
* use Unity's systems, such as Unity's 2d/3d physics systems. Quantum has its own physics system, but there is no "Tilemap Collider" equivalent, so dynamic physics objects cannot interact with the tilemap.
* store variables within systems. Variables that are per-entity should be [defined in a component](https://doc.photonengine.com/quantum/current/manual/quantum-ecs/dsl#components), and that are global should be [defined inside a `global` block](https://doc.photonengine.com/quantum/current/manual/quantum-ecs/dsl#globals) within a `.qtn` file:
    ```qtn
    // Can be attached per-entity
    component ExampleComponent {
        int Counter;
    }
    
    // Global state, only one copy exists regardless of entities
    global {
        int Counter;
    }
    ```
