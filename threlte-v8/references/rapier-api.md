# @threlte/rapier

```bash
npm install @threlte/rapier @dimforge/rapier3d-compat
```
```ts
import { World, RigidBody, Collider, AutoColliders, CollisionGroups, Attractor, Debug,
         useFixedJoint, useRevoluteJoint, usePrismaticJoint, useSphericalJoint, useRopeJoint,
         useRapier, usePhysicsTask } from '@threlte/rapier'
import type { ContactEvent, AutoCollidersShapes, GravityType } from '@threlte/rapier'
import RAPIER, { CoefficientCombineRule,
  type RigidBody as RapierRigidBody, type Collider as RapierCollider } from '@dimforge/rapier3d-compat'
```

## World

```svelte
<Canvas>
  <World gravity={[0, -9.81, 0]} framerate={60}>
    <Scene />
    {#snippet fallback()}<p>WASM unsupported</p>{/snippet}
  </World>
</Canvas>
```
`framerate={number}` fixed step | `'varying'`. `<Debug depthTest={false} depthWrite={false} />` draws colliders.
Stages: `simulation` → `synchronization` → render.

## RigidBody

| type                | Behavior                      |
| ------------------- | ----------------------------- |
| `dynamic` (default) | gravity, forces, contacts     |
| `fixed`             | immovable                     |
| `kinematicPosition` | you drive it; pushes dynamics |

Props: `bind:rigidBody`, `linearVelocity`, `angularVelocity`, `linearDamping`, `angularDamping`,
`lockRotations`, `enabledTranslations={[bool,bool,bool]}`, `enabledRotations`, `ccd`, `canSleep`,
`dominance`, `gravityScale`, `onsleep`, `oncontact`, `oncollisionenter/exit`, `onsensorenter/exit`.
Snippet: `{#snippet children({ rigidBody })}…{/snippet}`.

Methods: `translation()`, `rotation()`, `linvel()`, `angvel()`, `setTranslation(v, true)`,
`setRotation(q, true)`, `setLinvel`, `setAngvel`, `applyImpulse(v, true)`,
`applyImpulseAtPoint(imp, point, true)`, `setNextKinematicTranslation(v)`,
`setNextKinematicRotation(q)`, `wakeUp()`. Tag bodies: `rb.userData = { kind: 'player' }`.

## Collider

| shape                           | args                                                         |
| ------------------------------- | ------------------------------------------------------------ |
| `cuboid`                        | `[hx, hy, hz]` **half-extents**                              |
| `ball`                          | `[radius]`                                                   |
| `capsule` / `cylinder` / `cone` | `[halfHeight, radius]`                                       |
| `heightfield`                   | `[nrows, ncols, Float32Array heights, RAPIER.Vector3 scale]` |
| `trimesh` / `convexHull`        | from mesh (usually via `AutoColliders`)                      |

Props: `mass`, `density`, `friction`, `restitution`, `frictionCombineRule`, `restitutionCombineRule`
(`CoefficientCombineRule.Min|Max|Average|Multiply`), `sensor`, `contactForceEventThreshold`,
`bind:collider` (raw; `collider.handle` = stable numeric id).

Events: `oncollisionenter/exit`, `onsensorenter/exit` (`{ targetRigidBody, targetCollider }`),
`oncontact` (`{ totalForceMagnitude }`, **requires `contactForceEventThreshold`**).

Inside `<RigidBody>` ⇒ attached to that body. Outside ⇒ standalone static collider.

```svelte
<AutoColliders shape="convexHull" bind:colliders mass={1} friction={0}>
  <T.Mesh geometry={model.geometry} material={model.material} />
</AutoColliders>
```
Shapes: `ball|cuboid|capsule|cylinder|cone|trimesh|convexHull`. → **P1–P2**, **P6**.

## CollisionGroups / Attractor

```svelte
<CollisionGroups memberships={[1]} filter={[0, 2]}>…</CollisionGroups>
<CollisionGroups groups={[1, 2, 3]}>…</CollisionGroups>   <!-- shorthand for both -->
<Attractor position={[0,20,0]} strength={3} range={20}
  gravityType="static|linear|newtonian" gravitationalConstant={10} />
```
Negative strength repels; can be a child of a RigidBody. → **P5**.

## Joints

All return writable stores `{ rigidBodyA, rigidBodyB }` (+ `joint` for prismatic).
Bind `bind:rigidBody={$rigidBodyA}` or `rigidBodyA.set(body)` in `$effect` once both exist.
Anchors are **local** to each body.

```ts
useFixedJoint(anchorA, axesA, anchorB, axesB)
useRevoluteJoint(anchorA, anchorB, axis)
usePrismaticJoint(anchorA, anchorB, axis, [min, max])   // joint.configureMotorPosition(target, stiffness, damping)
useSphericalJoint(anchorA, anchorB)
useRopeJoint(anchorA, anchorB, maxLength)
```
→ **P4** (all five, incl. chains and spring plunger).

## Task ordering

```ts
const rapier = useRapier()                       // { simulationTask, … }
usePhysicsTask((delta) => { … })                 // before world.step
useTask(applyInput, { before: rapier.simulationTask })
useTask(readBodies, { after: rapier.simulationTask })
```

## Pickup pattern: collect items on touch

Sensors fire for **every** overlapping body — always identify the other one:

```svelte
<!-- Coin.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Collider } from '@threlte/rapier'
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'
  let { player, oncollect }: { player?: RapierRigidBody; oncollect: () => void } = $props()
  let collected = $state(false)
</script>

{#if !collected}
  <T.Group position={[2, 1, 0]}>
    <Collider sensor shape="ball" args={[0.6]}
      onsensorenter={(e) => {
        if (e.targetRigidBody && e.targetRigidBody === player) { collected = true; oncollect() }
      }} />
    <T.Mesh><T.TorusGeometry args={[0.3, 0.1]} /><T.MeshStandardMaterial color="gold" /></T.Mesh>
  </T.Group>
{/if}
```
Alternatives: `e.targetRigidBody?.userData?.kind === 'player'`; a `Map<collider.handle, …>` registry;
or `<CollisionGroups>` so only the player group triggers the sensor. → **P3**, **P9**.

## Pitfalls & patterns

- Reset level: `{#key counter}<Level />{/key}`. Remounting `<World>` itself: first drop its
  `simulation`/`synchronization` stages via `scheduler.removeStage` (**P1** note).
- Kinematic bodies: `setNextKinematicTranslation` per frame, never `setTranslation`.
- 2D gameplay in 3D: `enabledTranslations={[true,true,false]}` + `enabledRotations={[false,false,true]}`.
- Fast small balls tunneling: add `ccd`.
- Perfect bounce: `restitution={1}` + `restitutionCombineRule={Max}`, `friction={0}` + `frictionCombineRule={Min}`.
- Impact sound: `contactForceEventThreshold={30}` + `oncontact` → volume from `totalForceMagnitude` (**P7**).
- Despawn: `onsleep`, or a big sensor "kill floor" that resets translation/velocity (**P7**).
- Cuboid args are half-extents: box `[1,1,1]` ⇒ collider `[0.5,0.5,0.5]`.