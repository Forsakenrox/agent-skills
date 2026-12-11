# Physics (P1–P9)

`npm i @threlte/rapier @dimforge/rapier3d-compat`

## P1 — Playground + reset

```svelte
<!-- App.svelte -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { World } from '@threlte/rapier'
  import Scene from './Scene.svelte'
  let version = $state(0)
  let debug = $state(false)
</script>

<button onclick={() => version++}>Reset</button>
<div>
  <Canvas>
    <World gravity={[0, -9.81, 0]}>
      {#key version}<Scene {debug} />{/key}
      {#snippet fallback()}<p>WASM not supported</p>{/snippet}
    </World>
  </Canvas>
</div>
<style>div { height: 100%; }</style>
```

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Environment, OrbitControls } from '@threlte/extras'
  import { AutoColliders, Collider, Debug, RigidBody } from '@threlte/rapier'
  let { debug }: { debug: boolean } = $props()
</script>

<T.PerspectiveCamera makeDefault position={[10, 8, 10]} fov={45}>
  <OrbitControls enableDamping />
</T.PerspectiveCamera>
<T.DirectionalLight position={[8, 20, -3]} castShadow />
<T.AmbientLight intensity={0.4} />
<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" />

{#each Array.from({ length: 8 }, (_, i) => i) as i (i)}
  <T.Group position={[Math.random() - 0.5, 2 + i * 1.1, Math.random() - 0.5]}>
    <RigidBody type="dynamic">
      <Collider shape="cuboid" args={[0.5, 0.5, 0.5]} restitution={0.2} />
      <T.Mesh castShadow><T.BoxGeometry /><T.MeshStandardMaterial color="orange" /></T.Mesh>
    </RigidBody>
  </T.Group>
{/each}

<T.Group position={[0, -0.5, 0]}>
  <AutoColliders shape="cuboid">
    <T.Mesh receiveShadow><T.BoxGeometry args={[10, 1, 10]} /><T.MeshStandardMaterial /></T.Mesh>
  </AutoColliders>
</T.Group>

{#if debug}<Debug depthTest={false} depthWrite={false} />{/if}
```
Remounting `<World>` itself (not just the scene)? Drop its stages first:
```svelte
<!-- ResetStages.svelte -->
<script lang="ts">
  import { useThrelte } from '@threlte/core'
  const { scheduler } = useThrelte()
  for (const stage of scheduler.stages) {
    const name = typeof stage.key === 'symbol' ? stage.key.description : undefined
    if (name === 'simulation' || name === 'synchronization') scheduler.removeStage(stage.key)
  }
</script>
```

## P2 — Collider kinds + kinematic mover

```svelte
<script lang="ts">
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'
  import { T, useTask } from '@threlte/core'
  import { AutoColliders, Collider, RigidBody } from '@threlte/rapier'
  import { Vector3 } from 'three'

  let mode = $state<'standalone' | 'attached' | 'sensor'>('sensor')
  let inside = $state(false)
  let body = $state.raw<RapierRigidBody>()
  const p = new Vector3(0, 1, 0)
  let t = 0
  useTask((dt) => {
    t += dt
    p.set(Math.sin(t), 1, Math.cos(t))
    body?.setNextKinematicTranslation(p)
  })
</script>

<!-- moving kinematic ball -->
<T.Group position={[0, 1, 0]}>
  <RigidBody bind:rigidBody={body} type="kinematicPosition" lockRotations>
    <AutoColliders shape="ball">
      <T.Mesh castShadow>
        <T.SphereGeometry />
        <T.MeshStandardMaterial color={inside ? '#ff3f00' : '#333'} />
      </T.Mesh>
    </AutoColliders>
  </RigidBody>
</T.Group>

{#if mode === 'standalone'}
  <!-- static environment collider: no RigidBody needed -->
  <T.Group position={[0, 1, 0]}><Collider shape="cuboid" args={[1, 1, 1]} /></T.Group>
{:else if mode === 'attached'}
  <T.Group position={[0, 3, 0]}>
    <RigidBody>
      <Collider shape="cuboid" args={[1, 1, 1]} />
      <T.Mesh castShadow><T.BoxGeometry args={[2, 2, 2]} /><T.MeshStandardMaterial color="#ff3f00" /></T.Mesh>
    </RigidBody>
  </T.Group>
{:else}
  <T.Group position={[0, 1, 0]}>
    <Collider sensor shape="cuboid" args={[1, 1, 1]}
      onsensorenter={() => (inside = true)} onsensorexit={() => (inside = false)} />
  </T.Group>
{/if}
```

## P3 — Coin pickup + global game state

```ts
// game.svelte.ts
class Game {
  score = $state(0)
  reset() { this.score = 0 }
}
export const game = new Game()
```

```svelte
<!-- Player.svelte -->
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { RigidBody, Collider } from '@threlte/rapier'
  import { useKeyboard } from '@threlte/extras'
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'

  let { rigidBody = $bindable() }: { rigidBody?: RapierRigidBody } = $props()
  const kb = useKeyboard()
  const keys = { w: kb.key('w'), a: kb.key('a'), s: kb.key('s'), d: kb.key('d') }
  const pos = { x: 0, y: 0.5, z: 0 }

  useTask((delta) => {
    const sp = 4 * delta
    pos.x += (Number(keys.d.pressed) - Number(keys.a.pressed)) * sp
    pos.z += (Number(keys.s.pressed) - Number(keys.w.pressed)) * sp
    rigidBody?.setNextKinematicTranslation(pos)
  })
</script>

<RigidBody type="kinematicPosition" bind:rigidBody>
  <Collider shape="ball" args={[0.4]} />
  <T.Mesh castShadow><T.SphereGeometry args={[0.4]} /><T.MeshStandardMaterial color="cyan" /></T.Mesh>
</RigidBody>
```

```svelte
<!-- Coin.svelte -->
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { Collider } from '@threlte/rapier'
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'
  import { game } from './game.svelte'

  let { position, player }: { position: [number, number, number]; player?: RapierRigidBody } = $props()
  let collected = $state(false)
  let spin = $state(0)
  useTask((delta) => { spin += delta * 2 })
</script>

{#if !collected}
  <T.Group {position}>
    <Collider sensor shape="ball" args={[0.6]}
      onsensorenter={(e) => {
        if (e.targetRigidBody && e.targetRigidBody === player) { collected = true; game.score += 10 }
      }} />
    <T.Mesh rotation.y={spin} rotation.z={Math.PI / 2} castShadow>
      <T.CylinderGeometry args={[0.3, 0.3, 0.08, 24]} />
      <T.MeshStandardMaterial color="gold" metalness={0.8} roughness={0.2} />
    </T.Mesh>
  </T.Group>
{/if}
```

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { AutoColliders, RigidBody } from '@threlte/rapier'
  import { Text } from '@threlte/extras'
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'
  import Player from './Player.svelte'
  import Coin from './Coin.svelte'
  import { game } from './game.svelte'
  let player = $state.raw<RapierRigidBody>()
  const coins: [number, number, number][] = [[2, 0.5, 0], [-2, 0.5, 1], [0, 0.5, -3]]
</script>

<T.PerspectiveCamera makeDefault position={[0, 8, 8]} oncreate={(r) => r.lookAt(0, 0, 0)} />
<T.DirectionalLight position={[5, 10, 5]} castShadow /><T.AmbientLight intensity={0.4} />
<Player bind:rigidBody={player} />
{#each coins as position (position.join())}<Coin {position} {player} />{/each}
<AutoColliders shape="cuboid">
  <T.Mesh position.y={-0.5} receiveShadow><T.BoxGeometry args={[20, 1, 20]} /><T.MeshStandardMaterial /></T.Mesh>
</AutoColliders>
<Text text={`SCORE ${game.score}`} position={[-4, 0.1, -5]} rotation.x={-Math.PI / 2} fontSize={0.6} />
```

## P4 — All five joints

```svelte
<!-- FixedJoint.svelte: glue two bodies -->
<script lang="ts">
  import { useFixedJoint } from '@threlte/rapier'
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'
  import type { Vector3Tuple } from 'three'
  let { bodyA, bodyB, anchorA, anchorB }:
    { bodyA: RapierRigidBody; bodyB: RapierRigidBody; anchorA: Vector3Tuple; anchorB: Vector3Tuple } = $props()
  const { rigidBodyA, rigidBodyB } = useFixedJoint(anchorA, [0, 0, 0], anchorB, [0, 0, 0])
  $effect(() => { rigidBodyA.set(bodyA); rigidBodyB.set(bodyB) })
</script>
```
```svelte
<!-- Hammer.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Collider, CollisionGroups, RigidBody } from '@threlte/rapier'
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'
  import FixedJoint from './FixedJoint.svelte'
  let handle = $state<RapierRigidBody>(), head = $state<RapierRigidBody>()
</script>

<T.Group position={[-10, 3, 0]} rotation={[0, 0, -Math.PI / 6]}>
  <CollisionGroups memberships={[1]} filter={[0, 2]}>
    <T.Group position={[-0.6, 0, 0]}>
      <RigidBody bind:rigidBody={handle} linearVelocity={[15, 0, 0]}>
        <Collider shape="cuboid" args={[1.2, 0.15, 0.15]} density={0.5} />
        <T.Mesh castShadow><T.BoxGeometry args={[2.4, 0.3, 0.3]} /><T.MeshStandardMaterial color="#8B5A2B" /></T.Mesh>
      </RigidBody>
    </T.Group>
    <T.Group position={[1, 0, 0]}>
      <RigidBody bind:rigidBody={head} linearVelocity={[15, 0, 0]}>
        <Collider shape="cuboid" args={[0.4, 0.4, 0.4]} density={8} />
        <T.Mesh castShadow><T.BoxGeometry args={[0.8, 0.8, 0.8]} /><T.MeshStandardMaterial color="#444" metalness={0.8} /></T.Mesh>
      </RigidBody>
    </T.Group>
  </CollisionGroups>
</T.Group>
{#if handle && head}
  <FixedJoint bodyA={handle} bodyB={head} anchorA={[1.2, 0, 0]} anchorB={[-0.4, 0, 0]} />
{/if}
```

```svelte
<!-- Pendulum.svelte: revolute hinge -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Collider, CollisionGroups, RigidBody, useRevoluteJoint } from '@threlte/rapier'
  const { rigidBodyA, rigidBodyB } = useRevoluteJoint([0, 0, 0], [0, 2, 0], [0, 0, 1])
</script>

<CollisionGroups memberships={[1]} filter={[0]}>
  <T.Group position={[0, 6, 0]}>
    <RigidBody type="fixed" bind:rigidBody={$rigidBodyA}>
      <T.Mesh><T.BoxGeometry args={[0.3, 0.3, 0.3]} /><T.MeshStandardMaterial color="#222" /></T.Mesh>
    </RigidBody>
  </T.Group>
  <T.Group position={[1.732, 5, 0]} rotation={[0, 0, Math.PI / 3]}>
    <RigidBody bind:rigidBody={$rigidBodyB}>
      <Collider shape="cuboid" args={[0.2, 1.5, 0.2]} density={1} />
      <T.Group position.y={-1.7}><Collider shape="ball" args={[0.5]} density={20} /></T.Group>
      <T.Mesh castShadow><T.BoxGeometry args={[0.4, 3, 0.4]} /><T.MeshStandardMaterial color="#8B5A2B" /></T.Mesh>
      <T.Mesh castShadow position.y={-1.7}><T.SphereGeometry args={[0.5]} /><T.MeshStandardMaterial color="#222" /></T.Mesh>
    </RigidBody>
  </T.Group>
</CollisionGroups>
```

```svelte
<!-- Press.svelte: prismatic slider + impulse pump -->
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { Collider, CollisionGroups, RigidBody, usePrismaticJoint } from '@threlte/rapier'
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'
  let rail = $state<RapierRigidBody>(), platform = $state<RapierRigidBody>()
  const { rigidBodyA, rigidBodyB } = usePrismaticJoint([0,0,0], [0,0,0], [0,1,0], [-2.5, 2.5])
  $effect(() => { if (rail && platform) { rigidBodyA.set(rail); rigidBodyB.set(platform) } })
  let elapsed = 0
  useTask((delta) => {
    elapsed += delta
    if (elapsed > 1.4) { elapsed = 0; platform?.applyImpulse({ x: 0, y: 70, z: 0 }, true) }
  })
</script>

<CollisionGroups memberships={[1]} filter={[0]}>
  <T.Group position={[0, 3, 0]}>
    <RigidBody type="fixed" bind:rigidBody={rail}>
      <Collider shape="cuboid" args={[0.15, 3, 0.15]} />
      <T.Mesh><T.BoxGeometry args={[0.3, 6, 0.3]} /><T.MeshStandardMaterial color="#444" /></T.Mesh>
    </RigidBody>
  </T.Group>
  <T.Group position={[0, 0.5, 0]}>
    <RigidBody bind:rigidBody={platform}>
      <Collider shape="cuboid" args={[1.5, 0.2, 1]} density={5} friction={1.5} />
      <T.Mesh castShadow><T.BoxGeometry args={[3, 0.4, 2]} /><T.MeshStandardMaterial color="#222" /></T.Mesh>
    </RigidBody>
  </T.Group>
</CollisionGroups>
```

Motorized prismatic (spring plunger) — drive the joint target **before** the world steps:
```ts
const { rigidBodyA, rigidBodyB, joint } = usePrismaticJoint([0,0,0], [0,0,0], [0,1,0], [-0.05, 0.7])
usePhysicsTask((delta) => {
  if (!joint.current) return
  const target = holding ? 0.6 * (1 - charge) : 0.6      // charge 0..1
  joint.current.configureMotorPosition(target, 4000 /*stiffness*/, 3 /*damping*/)
})
```

```svelte
<!-- Chain.svelte: spherical joints -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Collider, CollisionGroups, RigidBody, useSphericalJoint } from '@threlte/rapier'
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'
  const segments = 10, spacing = 0.4, radius = 0.18
  const bodies = $state<(RapierRigidBody | undefined)[]>(Array(segments + 1).fill(undefined))
  const allReady = $derived(bodies.every(Boolean))
  const joints = Array.from({ length: segments }, (_, i) =>
    i === 0 ? useSphericalJoint([0,0,0], [spacing/2,0,0])
            : useSphericalJoint([-spacing/2,0,0], [spacing/2,0,0]))
  $effect(() => {
    if (!allReady) return
    joints.forEach((j, i) => { j.rigidBodyA.set(bodies[i]); j.rigidBodyB.set(bodies[i+1]) })
  })
</script>

<CollisionGroups memberships={[1]} filter={[0]}>
  <T.Group position={[0, 5, 0]}>
    <RigidBody type="fixed" bind:rigidBody={bodies[0]}>
      <T.Mesh><T.BoxGeometry args={[0.3,0.3,0.3]} /><T.MeshStandardMaterial color="#222" /></T.Mesh>
    </RigidBody>
  </T.Group>
  {#each Array(segments) as _, i (i)}
    <T.Group position={[-spacing/2 - i*spacing, 5, 0]}>
      <RigidBody bind:rigidBody={bodies[i+1]} linearDamping={0.1} angularDamping={0.1}>
        <Collider shape="ball" args={[radius]} density={i === segments-1 ? 3 : 1} />
        <T.Mesh castShadow><T.SphereGeometry args={[radius, 16, 12]} /><T.MeshStandardMaterial color="#8B5A2B" /></T.Mesh>
      </RigidBody>
    </T.Group>
  {/each}
</CollisionGroups>
```

```svelte
<!-- Rope.svelte: rope joints + MeshLine rendering -->
<script lang="ts">
  import { observe, T, useTask } from '@threlte/core'
  import { MeshLineGeometry, MeshLineMaterial } from '@threlte/extras'
  import { Collider, RigidBody, useRopeJoint } from '@threlte/rapier'
  import { Vector3, type Object3D, type Vector3Tuple } from 'three'
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'

  let { segments, ropeStart, ropeEnd, length, ballRadius, damping }:
    { segments: number; ropeStart: Vector3Tuple; ropeEnd: Vector3Tuple; length: number; ballRadius: number; damping: number } = $props()

  const step = length / (segments - 1)
  const joints = Array.from({ length: segments - 1 }, () => useRopeJoint([0,0,0], [0,0,0], step))
  const bodies = $state<RapierRigidBody[]>([])
  const objects = $state<Object3D[]>([])
  let ready = $state(false)
  const start = new Vector3().fromArray(ropeStart), end = new Vector3().fromArray(ropeEnd)

  $effect(() => {
    if (ready || bodies.length !== segments || objects.length !== segments) return
    joints.forEach((j, i) => { j.rigidBodyA.set(bodies[i]); j.rigidBodyB.set(bodies[i+1]) })
    ready = true
  })

  let points = $state(Array.from({ length: segments }, () => new Vector3()))
  useTask(() => {
    if (!ready) return
    objects.forEach((o, i) => o?.getWorldPosition(points[i]!))
    points = [...points]
  })

  observe(() => [ready, ropeStart, ropeEnd], ([ready]) => {
    if (!ready) return
    bodies[0]!.setNextKinematicTranslation({ x: ropeStart[0], y: ropeStart[1], z: ropeStart[2] })
    bodies.at(-1)!.setNextKinematicTranslation({ x: ropeEnd[0], y: ropeEnd[1], z: ropeEnd[2] })
  })
</script>

{#each Array(segments) as _, i (i)}
  <T.Group oncreate={(ref) => ref.position.copy(start.clone().lerp(end, i / (segments - 1)))}>
    <RigidBody linearDamping={damping} angularDamping={damping}
      type={i === 0 || i === segments - 1 ? 'kinematicPosition' : 'dynamic'}
      bind:rigidBody={bodies[i]}>
      <Collider shape="ball" args={[ballRadius]}>
        <T.Object3D bind:ref={objects[i]!} />
      </Collider>
    </RigidBody>
  </T.Group>
{/each}

<T.Mesh>
  <MeshLineGeometry {points} shape="none" />
  <MeshLineMaterial width={0.4} color="#FE3D00" />
</T.Mesh>
```

## P5 — CollisionGroups + attractors

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { OrbitControls } from '@threlte/extras'
  import { Attractor, AutoColliders, CollisionGroups, Debug, RigidBody } from '@threlte/rapier'
</script>

<T.PerspectiveCamera makeDefault position={[12, 13, 0]} fov={40}><OrbitControls enableDamping /></T.PerspectiveCamera>
<T.DirectionalLight position={[8, 20, -3]} castShadow /><Debug />

<CollisionGroups memberships={[1]} filter={[2]}>
  <T.Group position={[0, 1.5, 0]}>
    <RigidBody><AutoColliders shape="cuboid">
      <T.Mesh castShadow><T.BoxGeometry /><T.MeshStandardMaterial color="red" /></T.Mesh>
    </AutoColliders></RigidBody>
  </T.Group>
</CollisionGroups>
<CollisionGroups memberships={[2]} filter={[1, 3]}>
  <T.Group position={[0, 4.5, 0]}>
    <RigidBody><AutoColliders shape="cuboid">
      <T.Mesh castShadow><T.BoxGeometry /><T.MeshStandardMaterial color="green" /></T.Mesh>
    </AutoColliders></RigidBody>
  </T.Group>
</CollisionGroups>
<CollisionGroups memberships={[3]} filter={[2]}>
  <T.Group position={[0, 3, 0]}>
    <RigidBody><AutoColliders shape="cuboid">
      <T.Mesh castShadow><T.BoxGeometry /><T.MeshStandardMaterial color="blue" /></T.Mesh>
    </AutoColliders></RigidBody>
  </T.Group>
</CollisionGroups>
<CollisionGroups groups={[1, 2, 3]}>
  <AutoColliders shape="cuboid">
    <T.Mesh position.y={-0.5} receiveShadow><T.BoxGeometry args={[10,1,10]} /><T.MeshStandardMaterial /></T.Mesh>
  </AutoColliders>
</CollisionGroups>

<!-- gravity wells (World gravity can be [0,0,0] for orbital demos) -->
<Attractor position={[-25, 10, 0]} strength={3} range={20} />
<Attractor position={[0, 20, 0]} strength={-2} range={15} />
<Attractor position={[25, 10, 0]} strength={10} range={20} gravityType="newtonian" gravitationalConstant={10} />
```

## P6 — Heightfield terrain

```svelte
<script lang="ts">
  import RAPIER from '@dimforge/rapier3d-compat'
  import { T } from '@threlte/core'
  import { Environment, OrbitControls } from '@threlte/extras'
  import { AutoColliders, Collider, Debug, RigidBody } from '@threlte/rapier'
  import { DoubleSide, PlaneGeometry } from 'three'
  import { SimplexNoise } from 'three/examples/jsm/Addons.js'

  const nsubdivs = 10, size = 10
  const heights: number[] = []
  const geometry = new PlaneGeometry(size, size, nsubdivs, nsubdivs)
  const noise = new SimplexNoise()
  const positions = geometry.getAttribute('position').array
  for (let x = 0; x <= nsubdivs; x++) {
    for (let y = 0; y <= nsubdivs; y++) {
      const h = noise.noise(x / 4, y / 4)
      positions[(x + (nsubdivs + 1) * y) * 3 + 2] = h
      heights[y + (nsubdivs + 1) * x] = h
    }
  }
  geometry.computeVertexNormals()
  const scale = new RAPIER.Vector3(size, 1, size)
</script>

<T.PerspectiveCamera makeDefault position={[0, 10, 10]}><OrbitControls enableDamping /></T.PerspectiveCamera>
<T.DirectionalLight position={[5, 5, 5]} castShadow />
<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" />

{#each Array.from({ length: 40 }, (_, i) => i) as i (i)}
  <T.Group position={[Math.random() * 5 - 2.5, 3 + Math.random() * 3, Math.random() * 5 - 2.5]}>
    <RigidBody type="dynamic">
      <AutoColliders shape="ball">
        <T.Mesh castShadow><T.SphereGeometry args={[0.25]} /><T.MeshStandardMaterial color="cyan" /></T.Mesh>
      </AutoColliders>
    </RigidBody>
  </T.Group>
{/each}

<T.Mesh {geometry} rotation.x={-Math.PI / 2} receiveShadow>
  <T.MeshStandardMaterial color="teal" side={DoubleSide} transparent opacity={0.8} />
</T.Mesh>
<RigidBody type="fixed">
  <Collider shape="heightfield" args={[nsubdivs, nsubdivs, new Float32Array(heights), scale]} />
</RigidBody>
```

## P7 — Impact sounds + kill floor

```svelte
<!-- Particle.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { PositionalAudio } from '@threlte/extras'
  import { Collider, RigidBody, type ContactEvent } from '@threlte/rapier'
  import { MathUtils, type Vector3Tuple } from 'three'

  let { position }: { position: Vector3Tuple } = $props()
  const sounds = $state(Array.from({ length: 4 }, (_, i) => ({
    volume: (i + 2) / 5, ref: undefined as any, src: `/audio/bounce_${i + 1}.mp3`
  })))

  const onContact: ContactEvent = (e) => {
    const volume = MathUtils.clamp((e.totalForceMagnitude - 30) / 1100, 0.1, 1)
    const s = sounds.find((s) => s.volume >= volume)
    s?.ref?.stop?.(); s?.ref?.play?.()
  }
</script>

<T.Group {position}>
  <RigidBody type="dynamic" oncontact={onContact}>
    {#each sounds as s}
      <PositionalAudio bind:this={s.ref} autoplay={false} src={s.src} volume={s.volume}
        detune={600 - Math.random() * 1200} />
    {/each}
    <Collider shape="cuboid" args={[0.5, 0.5, 0.5]} restitution={0.4} contactForceEventThreshold={30} />
    <T.Mesh castShadow receiveShadow><T.BoxGeometry /><T.MeshStandardMaterial /></T.Mesh>
  </RigidBody>
</T.Group>
```
Scene needs `<AudioListener />` under the default camera. Kill floor / respawn:
```svelte
<T.Group position={[0, -8, 0]}>
  <Collider sensor shape="cuboid" args={[15, 1, 15]}
    onsensorenter={({ targetRigidBody: b }) => {
      b?.setLinvel({ x: 0, y: 0, z: 0 }, true)
      b?.setAngvel({ x: 0, y: 0, z: 0 }, true)
      b?.setTranslation({ x: 0, y: 15, z: 0 }, true)
    }} />
</T.Group>
```

## P8 — Arcade state machine + breakable blocks

```ts
// game.svelte.ts
type State = 'menu' | 'playing' | 'level-complete' | 'game-over'
class Game {
  state = $state<State>('menu')
  score = $state(0)
  level = $state(0)
  playerX = $state(0)
  start() { this.state = 'playing'; this.score = 0 }
  nextLevel() { this.level += 1; this.state = 'playing' }
}
export const game = new Game()
```
```svelte
<!-- Block.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Edges } from '@threlte/extras'
  import { Collider, RigidBody } from '@threlte/rapier'
  import { Tween } from 'svelte/motion'
  import { cubicIn } from 'svelte/easing'

  let { position, size, hit, onHit }:
    { position: { x: number; z: number }; size: number; hit: boolean; onHit: () => void } = $props()
  const scale = new Tween(0, { easing: cubicIn }); scale.set(1)
</script>

<T.Group position.x={position.x} position.z={position.z}>
  <RigidBody type={hit ? 'dynamic' : 'fixed'} canSleep={false} dominance={hit ? -1 : 1}
    enabledTranslations={[true, false, true]}>
    <Collider shape="cuboid" args={[size / 2, 0.5, size / 2]} mass={1}
      oncollisionexit={() => { if (!hit) onHit() }} />
    <T.Mesh scale={scale.current}>
      <T.BoxGeometry args={[size, 1, size]} />
      <T.MeshStandardMaterial color={hit ? 'yellow' : 'blue'} transparent opacity={0.6} />
      <Edges color="red" scale={1.01} />
    </T.Mesh>
  </RigidBody>
</T.Group>
```
```svelte
<!-- Level.svelte -->
<script lang="ts">
  import Block from './Block.svelte'
  import { game } from './game.svelte'
  type B = { x: number; z: number; hit: boolean }
  let blocks = $state<B[]>([])
  $effect(() => {
    blocks = Array.from({ length: 24 }, (_, i) => ({ x: (i % 6) * 1.4 - 3.5, z: Math.floor(i / 6) * 1.4 - 4, hit: false }))
  })
  const onHit = (b: B) => {
    if (game.state !== 'playing') return
    b.hit = true; game.score += 1
    if (blocks.every((b) => b.hit)) game.state = 'level-complete'
  }
</script>

{#each blocks as block (block)}<Block position={block} size={1.2} hit={block.hit} onHit={() => onHit(block)} />{/each}
```
Advance states from input (inside Canvas):
```ts
useTask(() => {
  if (!input.action('advance').justPressed) return
  if (game.state === 'menu') game.start()
  else if (game.state === 'level-complete') game.nextLevel()
}, { after: input.task })
```

## P9 — Spawn queue + handle registry (sensors that filter)

```ts
// gameState.svelte.ts
class GameState { score = $state(0); holding = $state(false); charge = $state(0) }
export const gameState = new GameState()
export const ballRegistry = new Map<number, () => void>()   // collider.handle → despawn
export const spawnQueue = {
  spawn: (x: number, y: number, vx: number, vy: number) => {},
  despawn: (id: number) => {}
}
```
```svelte
<!-- Balls.svelte -->
<script lang="ts">
  import { SvelteSet } from 'svelte/reactivity'
  import Ball from './Ball.svelte'
  import { spawnQueue } from './gameState.svelte'
  type B = { id: number; position: [number,number,number]; linearVelocity: [number,number,number] }
  const balls = new SvelteSet<B>()
  let nextId = 0
  spawnQueue.spawn = (x, y, vx, vy) => balls.add({ id: nextId++, position: [x, y, 0], linearVelocity: [vx, vy, 0] })
  spawnQueue.despawn = (id) => { for (const b of balls) if (b.id === id) { balls.delete(b); return } }
</script>
{#each balls as ball (ball.id)}<Ball {...ball} />{/each}
```
```svelte
<!-- Ball.svelte -->
<script lang="ts">
  import { untrack } from 'svelte'
  import { T } from '@threlte/core'
  import { Collider, CollisionGroups, RigidBody } from '@threlte/rapier'
  import type { Collider as RC, RigidBody as RB } from '@dimforge/rapier3d-compat'
  import { ballRegistry, spawnQueue } from './gameState.svelte'

  let { id, position, linearVelocity }:
    { id: number; position: [number,number,number]; linearVelocity: [number,number,number] } = $props()
  let collider = $state.raw<RC>(), rigidBody = $state.raw<RB>()
  const despawn = () => spawnQueue.despawn(id)

  $effect(() => { untrack(() => rigidBody?.setLinvel({ x: linearVelocity[0], y: linearVelocity[1], z: 0 }, true)) })
  $effect(() => {
    if (!collider) return
    ballRegistry.set(collider.handle, despawn)
    return () => { ballRegistry.delete(collider.handle) }
  })
</script>

<CollisionGroups memberships={[1]} filter={[0, 1]}>
  <T.Group {position}>
    <RigidBody type="dynamic" bind:rigidBody ccd onsleep={despawn}
      enabledTranslations={[true, true, false]} enabledRotations={[false, false, true]}
      linearDamping={0.05} angularDamping={0.4}>
      <Collider bind:collider shape="ball" args={[0.14]} restitution={0.55} friction={0.15} density={3} />
      <T.Mesh castShadow><T.SphereGeometry args={[0.14, 16, 12]} /><T.MeshStandardMaterial metalness={0.9} roughness={0.18} /></T.Mesh>
    </RigidBody>
  </T.Group>
</CollisionGroups>
```
```svelte
<!-- Pocket sensor: only reacts to registered balls -->
<Collider sensor shape="cuboid" args={[0.4, 0.18, 0.2]}
  onsensorenter={({ targetCollider }) => {
    const despawn = ballRegistry.get(targetCollider.handle)
    if (!despawn) return          // not a ball → ignore
    despawn()
    gameState.score += 50
  }} />