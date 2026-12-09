# @threlte/rapier — Rapier Physics

The `@threlte/rapier` package provides components and hooks for physics using the [Rapier](https://rapier.rs/) engine (fast Rust/WASM physics engine).

> ⚠️ Package is in active development, API may change. Currently only **one** Rapier-enabled Threlte instance is possible.

## Installation

```bash
npm install @threlte/core @threlte/rapier @dimforge/rapier3d-compat
```

---

## `<World>` — physics world

Provides the base physics context and loads Rapier (WASM). **All physics components (`<RigidBody>`, `<Collider>` etc.) must be children of `<World>`.**

```svelte
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { World } from '@threlte/rapier'
  import Scene from './Scene.svelte'
</script>

<Canvas>
  <World>
    <Scene />
  </World>
</Canvas>
```

### Props

| Prop                                                                                                                                                                                                       | Type                       | Default         | Description                                         |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | --------------- | --------------------------------------------------- |
| `framerate`                                                                                                                                                                                                | `number \| 'varying'`      | `'varying'`     | Physics frequency (see below)                       |
| `autoStart`                                                                                                                                                                                                | `boolean`                  | `true`          | Auto-start simulation                               |
| `gravity`                                                                                                                                                                                                  | `[number, number, number]` | `[0, -9.81, 0]` | Gravity                                             |
| `simulationStageOptions` / `synchronizationStageOptions`                                                                                                                                                   | `{ before?, after? }`      | —               | Stage order relative to others                      |
| `raw*` (IntegrationParameters, Islands, BroadPhase, NarrowPhase, Bodies, Colliders, ImpulseJoints, MultibodyJoints, CCDSolver, QueryPipeline, PhysicsPipeline, SerializationPipeline, DebugRenderPipeline) | corresponding Raw types    | —               | Advanced configuration of internal Rapier pipelines |

### Fallback (WASM failed to load)

```svelte
<World>
  <Scene />
  {#snippet fallback()}
    <FallbackScene />
  {/snippet}
</World>
```

---

## Physics Framerate

- **`'varying'`** (default): delta comes from `requestAnimationFrame`. Non-deterministic (floating point), but simple — no need to think about different physics and render frequencies.
- **Fixed number** (e.g. `50` or `200`): deterministic simulation with exact step `1/framerate`. Threlte advances the simulation multiple times per frame, "overshooting" the visual output, then rolls back visual state to the render moment (uses scheduler ability to run stage tasks multiple times with fixed delta).

---

## `<RigidBody>` — rigid body

Exposes dynamics/kinematics. **Without a collider the body won't react to contacts.** Colliders are attached via nested `<Collider>` / `<AutoColliders>`.

### Props

| Prop                                       | Type                                                                 | Default              |
| ------------------------------------------ | -------------------------------------------------------------------- | -------------------- |
| `type`                                     | `'fixed' \| 'dynamic' \| 'kinematicPosition' \| 'kinematicVelocity'` | `'dynamic'`          |
| `canSleep`                                 | `boolean`                                                            | `true`               |
| `linearVelocity` / `angularVelocity`       | `[number, number, number]`                                           | `[0, 0, 0]`          |
| `gravityScale`                             | `number`                                                             | `1`                  |
| `ccd` (continuous collision detection)     | `boolean`                                                            | `false`              |
| `lockRotations` / `lockTranslations`       | `boolean`                                                            | `false`              |
| `enabledRotations` / `enabledTranslations` | `[boolean, boolean, boolean]`                                        | `[true, true, true]` |
| `dominance`                                | `number`                                                             | `0`                  |
| `linearDamping` / `angularDamping`         | `number`                                                             | `0`                  |
| `userData`                                 | `Record<string, any>`                                                | `{}`                 |

### Events

`create` (ref: RigidBody), `sleep`, `wake`, `collisionenter` (`{ targetCollider, targetRigidBody, manifold, flipped }`), `collisionexit`, `sensorenter`, `sensorexit`, `contact` (`{ ..., maxForceDirection, maxForceMagnitude, totalForce, totalForceMagnitude }`).

### Binding

`bind:rigidBody` — reference to `RAPIER.RigidBody`.

---

## `<Collider>` — collider

Geometric shape for contacts and events. Props:

| Prop                                                                  | Type                                                                                                                                                                                                                                                                             | Note                                                                                                         |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `shape`                                                               | `'ball' \| 'capsule' \| 'segment' \| 'triangle' \| 'roundTriangle' \| 'polyline' \| 'trimesh' \| 'cuboid' \| 'roundCuboid' \| 'heightfield' \| 'cylinder' \| 'roundCylinder' \| 'cone' \| 'roundCone' \| 'convexHull' \| 'convexMesh' \| 'roundConvexHull' \| 'roundConvexMesh'` | **required**                                                                                                 |
| `args`                                                                | parameters of the corresponding ColliderDesc                                                                                                                                                                                                                                     | **required**                                                                                                 |
| `density` / `mass`                                                    | `number`                                                                                                                                                                                                                                                                         | If not set — Rapier computes itself. Either only `density`, or only `mass`, or `mass` + full mass properties |
| `centerOfMass`, `principalAngularInertia`, `angularInertiaLocalFrame` | `[number, number, number]`                                                                                                                                                                                                                                                       |                                                                                                              |
| `restitution`, `friction` (+ `*CombineRule`)                          | `number` / `CoefficientCombineRule`                                                                                                                                                                                                                                              |                                                                                                              |
| `sensor`                                                              | `boolean`                                                                                                                                                                                                                                                                        | sensorenter/sensorexit events instead of contacts                                                            |
| `contactForceEventThreshold`                                          | `number`                                                                                                                                                                                                                                                                         |                                                                                                              |

- If `<Collider>` is **not** a child of `<RigidBody>` — transform props are reactive.
- Export `refresh()` — update collider transforms.
- Events: same as `<RigidBody>`. Binding: `bind:collider`.

---

## `<AutoColliders>` — automatic colliders from children geometry

Generates colliders from child meshes. Prop `shape` (default `'convexHull'`):

1. `cuboid` — bounding box of each child → cuboid
2. `ball` — bounding box → ball
3. `capsule` — bounding box → capsule
4. `trimesh` — geometry → polygonal collider
5. `convexHull` — convex hull around geometry

Resulting colliders can be transformed and given properties (`mass`, `centerOfMass` etc.). Props similar to `<Collider>` (without shape args). Export `refresh()`. Binding: `bind:colliders` (array). Events: `create` (ref: Collider[]) + same collision events.

---

## `<CollisionGroups>` — collision groups

Most efficient way to disable interaction between collider pairs. Each child collider gets `memberships` and `filter`; shortcut `groups` sets both at once.

```svelte
<!-- Collider A: sees B, doesn't see C -->
<CollisionGroups memberships={[1]} filter={[2]}>
  <RigidBody>
    <AutoColliders shape={'cuboid'}><Mesh ... /></AutoColliders>
  </RigidBody>
</CollisionGroups>

<!-- Collider B: sees A and C -->
<CollisionGroups memberships={[2]} filter={[1, 3]}>...</CollisionGroups>

<!-- Collider C: sees B, doesn't see A -->
<CollisionGroups memberships={[3]} filter={[2]}>...</CollisionGroups>
```

More about bit masks — in the [Rapier documentation](https://rapier.rs/docs/user_guides/javascript/colliders#collision-groups-and-solver-groups).

---

## `<Debug>` — debug visualization

Shows live representations of all scene colliders. Inherits `LineBasicMaterial` (can be colored):

```svelte
<World>
  <Debug />
  <RigidBody><AutoColliders><Mesh ... /></AutoColliders></RigidBody>
</World>
```

---

## Hooks

### `useRapier`

Access to `RAPIER.World` and event management:

```ts
const {
  rapier,                        // RAPIER
  world,                         // RAPIER.World
  colliderObjects,               // Map<number, Object3D<Event>>
  rigidBodyObjects,              // Map<number, Object3D<Event>>
  rigidBodyEventDispatchers,     // RigidBodyEventDispatchers
  colliderEventDispatchers,      // ColliderEventDispatchers
  addColliderToContext,          // (collider, object, eventDispatcher) => void
  removeColliderFromContext,     // (collider) => void
  addRigidBodyToContext,         // (rigidBody, object, eventDispatcher) => void
  removeRigidBodyFromContext     // (rigidBody) => void
} = useRapier()

// Example: disable gravity
const { world } = useRapier()
world.gravity = { x: 0, y: 0, z: 0 }
```

### `usePhysicsTask`

Like `useTask`, but automatically added to the `simulation` stage and **always executes before the world step**:

```ts
// <World framerate="varying"> → delta ~0.016
// <World framerate={200}>     → delta 0.005 (fixed step)
usePhysicsTask((delta) => {
  console.log(delta)
})
```

### `useRigidBody`

Access to the parent `<RigidBody>`'s `RAPIER.RigidBody` — for creating custom colliders etc.:

```ts
const rigidBody = useRigidBody() // { current: RAPIER.RigidBody | undefined }

$effect(() => {
  const collider = world.createCollider(colliderDesc, rigidBody.current)
  return () => world.removeCollider(collider, true)
})
```

### `useCollisionGroups`

Applies groups from parent `<CollisionGroups>` to manually created colliders:

```ts
const { registerColliders, removeColliders } = useCollisionGroups()

const collider = world.createCollider(colliderDesc)
registerColliders([collider])
// onDestroy: removeColliders([collider])
```

---

## Joints

Joints connect two rigid bodies. Require **two bodies** that cannot always be inferred from the component tree — therefore joints are created via hooks with explicit references through `bind:rigidBody={$rigidBodyA}` / `$rigidBodyB`.

### Available joints

| Hook                                      | Joint                 | Purpose                                                                    |
| ----------------------------------------- | --------------------- | -------------------------------------------------------------------------- |
| [`useFixedJoint`](#usefixedjoint)         | FixedImpulseJoint     | Rigidly welds bodies into one (composite objects, detachable parts)        |
| [`useRevoluteJoint`](#userevolutejoint)   | RevoluteImpulseJoint  | Hinge/pivot — rotation around one axis (doors, wheels, pendulums, levers)  |
| [`usePrismaticJoint`](#useprismaticjoint) | PrismaticImpulseJoint | Slider — movement along one axis with limits (pistons, elevators, drawers) |
| [`useSphericalJoint`](#usesphericaljoint) | SphericalImpulseJoint | Ball joint — free rotation on 3 axes (chains, ragdolls, trailers)          |
| [`useRopeJoint`](#useropejoint)           | RopeImpulseJoint      | Limits maximum distance between bodies (rope)                              |

### Common usage pattern

```svelte
<script>
  import { useRevoluteJoint, RigidBody, Collider } from '@threlte/rapier'

  const { joint, rigidBodyA, rigidBodyB } = useRevoluteJoint({ x: 1 }, {}, { y: 1 })
</script>

<RigidBody bind:rigidBody={$rigidBodyA}>
  <Collider shape="cuboid" args={[1, 1, 1]} />
</RigidBody>

<RigidBody bind:rigidBody={$rigidBodyB}>
  <Collider shape="cuboid" args={[1, 1, 1]} />
</RigidBody>
```

### Signatures

```ts
// useFixedJoint(anchorA, frameA, anchorB, frameB)
useFixedJoint({ x: 1 }, {}, { x: -1 }, {})
// anchors: [number,number,number]; frames: [number,number,number] | Euler

// useRevoluteJoint(anchorA, anchorB, axis, limits?)
useRevoluteJoint({ x: 1 }, {}, { y: 1 })          // without limits
useRevoluteJoint(a, b, axis, [min, max])           // with limits

// usePrismaticJoint(anchorA, anchorB, axis, limits?)
usePrismaticJoint({ x: 1 }, {}, { y: 1 }, [0, 1])

// useSphericalJoint(anchorA, anchorB)
useSphericalJoint({ x: 1 }, { x: -1 })

// useRopeJoint(anchorA, anchorB, length)
useRopeJoint({ x: 1 }, { y: 1 }, 2)
```

Return `{ joint: Writable<...>, rigidBodyA: Writable<RigidBody>, rigidBodyB: Writable<RigidBody> }`.

### `useJoint` — arbitrary joint

For joints without a ready-made hook (e.g. any Rapier JointData):

```ts
const { joint, rigidBodyA, rigidBodyB } = useJoint((rbA, rbB, { world, rapier }) => {
  const params = rapier.JointData.revolute(
    { x: 0, y: 10, z: 1 },
    { x: 0, y: 0, z: 0 },
    { x: 0, y: 1, z: 0 }
  )
  return world.createImpulseJoint(params, rbA, rbB, true)
})
```

Callback is called when both `rigidBodyA` and `rigidBodyB` are defined.

---

## Common Mistakes

1. **Physics components outside `<World>`** → no physics context; everything inside `<World>`.
2. **RigidBody without collider** → body doesn't react to contacts (no shape).
3. **Expecting determinism with `framerate="varying"`** → use fixed framerate for reproducible results.
4. **Joints via wrapper components** → impossible to wrap arbitrary pair of bodies; use hooks + `bind:rigidBody`.
5. **Multiple Rapier instances** → only one supported per application (in current version).
6. **Sensor collider without filtering the target body** → a sensor fires `onsensorenter` against EVERY overlapping collider (floor, walls, other pickups), not just the intended one. Always check `event.targetRigidBody` (e.g. via `userData`) before reacting — see "Pickup pattern" below.
7. **Assuming `<RigidBody>` has a `position` prop** → it doesn't; wrap it in `<T.Group position={[...]}>` or set the translation in `oncreate`.

## Pickup Pattern (collect items on touch)

Canonical way to make collectible objects (coins, gems, power-ups): mark the player's rigid body with `userData`, then filter sensor events by that marker. Without this filter the item is "collected" the moment it touches the floor.

```svelte
<!-- Player.svelte -->
<RigidBody type="kinematicPosition" userData={{ isPlayer: true }}>
  <Collider shape="capsule" args={[0.45, 0.45]} />
</RigidBody>
```

```svelte
<!-- Coins.svelte -->
<script>
  function handleSensorEnter(event, id) {
    // Sensor intersects floor/walls/other coins too — only count the player.
    if (event.targetRigidBody?.userData?.isPlayer) collect(id);
  }
</script>

<RigidBody type="dynamic">
  <Collider shape="ball" args={[0.45]} restitution={0.3} friction={0.6}>
    <T.Mesh castShadow><!-- visual --></T.Mesh>
  </Collider>
  <!-- Slightly larger sensor for a forgiving pickup radius -->
  <Collider shape="ball" args={[0.6]} sensor onsensorenter={(e) => handleSensorEnter(e, coin.id)} />
</RigidBody>
```

Notes:
- `userData` on `<RigidBody>` is stored on the underlying Rapier body and is available as `event.targetRigidBody.userData` in collider/rigidbody events.
- Alternative to userData filtering: `<CollisionGroups>` so the sensor only collides with the player's group — but then the physical collider must be in a separate group from the sensor, which is more setup than the userData check.
- A dynamic body with two colliders (physical + sensor) works fine; both are attached to the same rigid body and move together.