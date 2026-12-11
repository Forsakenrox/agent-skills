# Basics (B1–B8)

## B1 — App shell + first scene

```svelte
<!-- App.svelte -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import Scene from './Scene.svelte'
</script>

<div><Canvas><Scene /></Canvas></div>

<style>
  div { height: 100%; }
  :global(html, body) { height: 100%; margin: 0; }
</style>
```

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  let rotation = $state(0)
  useTask((delta) => { rotation += delta })
</script>

<T.PerspectiveCamera makeDefault position={[10, 10, 10]}
  oncreate={(ref) => ref.lookAt(0, 1, 0)} />

<T.DirectionalLight position={[0, 10, 10]} castShadow />

<T.Mesh position.y={1} rotation.y={rotation} castShadow>
  <T.BoxGeometry args={[1, 2, 1]} />
  <T.MeshStandardMaterial color="hotpink" />
</T.Mesh>

<T.Mesh rotation.x={-Math.PI / 2} receiveShadow>
  <T.CircleGeometry args={[4, 40]} />
  <T.MeshStandardMaterial color="white" />
</T.Mesh>
```
Progression to remember: mesh → args/position → camera `makeDefault` → events → `useTask` →
`MeshStandardMaterial` + light → `castShadow`/`receiveShadow`.
Full-viewport variant: `div { position: fixed; inset: 0; }`.

## B2 — Hover / click with Spring

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { Grid, OrbitControls, interactivity, useCursor } from '@threlte/extras'
  import { Spring } from 'svelte/motion'
  import type { Vector2Tuple } from 'three'

  interactivity()
  const { hovering, onPointerEnter, onPointerLeave } = useCursor()
  const scale = new Spring(1)
  const pos = new Spring<Vector2Tuple>([0, 0])
  const rand = () => 10 * Math.random() - 5
</script>

<T.OrthographicCamera makeDefault zoom={40} position={10}>
  <OrbitControls enableZoom={false} />
</T.OrthographicCamera>
<T.AmbientLight intensity={0.4} />
<T.DirectionalLight position={[1, 2, 5]} />

<T.Mesh
  scale={scale.current}
  position.x={pos.current[0]}
  position.y={0.5 * scale.current}
  position.z={pos.current[1]}
  onclick={() => { pos.target = [rand(), rand()] }}
  onpointerenter={() => { onPointerEnter(); scale.target = 2 }}
  onpointerleave={() => { onPointerLeave(); scale.target = 1 }}
>
  <T.BoxGeometry />
  <T.MeshStandardMaterial color={$hovering ? '#fe3d00' : 'white'} />
</T.Mesh>

<Grid position.y={-0.5} cellColor="white" sectionColor="white" sectionThickness={0} fadeDistance={25} />
```
`scale.target = x` animates; `scale.set(x)` animates with options; `scale.current` reads.

## B3 — Per-frame animation & Tween

```svelte
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { Float } from '@threlte/extras'
  import { Tween, prefersReducedMotion } from 'svelte/motion'
  import { cubicInOut } from 'svelte/easing'

  let spin = $state(0)
  let active = $state(false)
  const lift = Tween.of(() => (active ? 2 : 0), { duration: 800, easing: cubicInOut })

  useTask((delta) => { spin += delta }, { running: () => !prefersReducedMotion.current })
</script>

<T.PerspectiveCamera makeDefault position={[6, 4, 6]} oncreate={(r) => r.lookAt(0, 1, 0)} />
<T.DirectionalLight position={[3, 8, 5]} castShadow />
<T.AmbientLight intensity={0.3} />

<Float floatIntensity={1} floatingRange={[0, 0.4]}>
  <T.Mesh position.y={lift.current} rotation.y={spin} castShadow
    onclick={() => (active = !active)}>
    <T.TorusKnotGeometry args={[0.6, 0.2, 128, 32]} />
    <T.MeshStandardMaterial color="#6c5ce7" />
  </T.Mesh>
</Float>

<T.Mesh rotation.x={-Math.PI / 2} receiveShadow>
  <T.PlaneGeometry args={[10, 10]} /><T.MeshStandardMaterial color="#f0ebe3" />
</T.Mesh>
```
One-shot tween with per-call options: `const t = new Tween(0); t.set(1, { duration: 300 }).then(...)`.
Frame-rate independent factor: `const f = 1 / 60 / delta`.

## B4 — On-demand rendering + activity monitor

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Grid, OrbitControls, interactivity } from '@threlte/extras'
  import { Spring } from 'svelte/motion'
  import RenderIndicator from './RenderIndicator.svelte'
  interactivity()
  const scale = new Spring(1)
</script>

<T.PerspectiveCamera makeDefault position={[10, 10, 10]}>
  <OrbitControls />   <!-- invalidates on change by itself -->
</T.PerspectiveCamera>
<T.DirectionalLight position={[3, 10, 7]} intensity={Math.PI} />
<T.AmbientLight intensity={0.3} />

<T.Group scale={scale.current}
  onpointerenter={() => scale.set(1.5)} onpointerleave={() => scale.set(1)}>
  <T.Mesh position.y={1}>
    <T.SphereGeometry /><T.MeshStandardMaterial color="#FE3D00" toneMapped={false} />
  </T.Mesh>
</T.Group>
<Grid cellColor="#FE3D00" sectionColor="#FE3D00" />
<RenderIndicator />
```

```svelte
<!-- RenderIndicator.svelte -->
<script lang="ts">
  import { useStage, useTask, useThrelte } from '@threlte/core'
  const { shouldRender, renderStage } = useThrelte()
  const afterRender = useStage('after-render', { after: renderStage })
  let log = $state.raw<number[]>(Array(100).fill(0))
  useTask(() => { log = [...log.slice(1), shouldRender() ? 1 : 0] },
    { autoInvalidate: false, stage: afterRender })
</script>

<p>frames rendered: {log.filter(Boolean).length}/100</p>
```
Passive tasks must use `{ autoInvalidate: false }`, otherwise they keep the loop hot.

## B5 — extend() a class

```svelte
<script lang="ts">
  import { T, extend } from '@threlte/core'
  import { RoundedBoxGeometry } from 'three/examples/jsm/geometries/RoundedBoxGeometry.js'
  extend({ RoundedBoxGeometry })
</script>

<T.PerspectiveCamera makeDefault position={[4, 3, 4]} oncreate={(r) => r.lookAt(0, 0, 0)} />
<T.DirectionalLight position={[3, 6, 4]} />
<T.Mesh>
  <T.RoundedBoxGeometry args={[1.5, 1.5, 1.5, 4, 0.2]} />
  <T.MeshStandardMaterial color="#fe3d00" />
</T.Mesh>
```
Any Three.js class (including your own subclass) can be registered once, then used as `<T.Name>`.

## B6 — injectPlugin: `lookAt` prop

```ts
// lookAtPlugin.ts
import { injectPlugin, isInstanceOf, useTask } from '@threlte/core'

export const injectLookAtPlugin = () =>
  injectPlugin<{ lookAt?: [number, number, number] }>('lookAt', (args) => {
    if (!isInstanceOf(args.ref, 'Object3D') || !args.props.lookAt) return
    useTask(() => {
      if (args.props.lookAt) args.ref.lookAt(...args.props.lookAt)
    }, { autoInvalidate: false })
    return { pluginProps: ['lookAt'] }
  })
```

```svelte
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { injectLookAtPlugin } from './lookAtPlugin'
  injectLookAtPlugin()
  let pos = $state<[number, number, number]>([0, 0.8, 0])
  let t = 0
  useTask((dt) => { t += dt; pos = [2 * Math.sin(t), 0.8, 2 * Math.cos(t)] })
</script>

<T.OrthographicCamera makeDefault zoom={80} position={[0, 5, 10]} lookAt={[0, 2, 0]} />
<T.DirectionalLight position={[-3, 20, -10]} castShadow />
<T.Mesh position={pos} castShadow><T.BoxGeometry /><T.MeshStandardMaterial color="#FE3D00" /></T.Mesh>
<T.Group lookAt={pos} position={[0, 4, 0]}>
  <T.Mesh rotation.x={Math.PI / 2} castShadow>
    <T.ConeGeometry args={[1, 2]} /><T.MeshStandardMaterial flatShading color="#FE3D00" />
  </T.Mesh>
</T.Group>
```

## B7 — Reusable wrapper (`Props<T>` + snippet ref)

```svelte
<!-- Flower.svelte -->
<script lang="ts">
  import type { Snippet } from 'svelte'
  import { T, type Props } from '@threlte/core'
  import type { Group } from 'three'
  let { children, ...rest }: Props<Group> & { children?: Snippet } = $props()
</script>

<T.Group {...rest}>{@render children?.()}</T.Group>
```
```svelte
<!-- usage -->
<Flower position={[x, 0, z]} rotation.y={r} scale={s}><Blossom /><Stem /></Flower>
```
Exposing the instance to consumers:
```svelte
<T.Mesh {...rest}>{#snippet children({ ref })}{@render children?.({ ref })}{/snippet}</T.Mesh>
```

## B8 — Reset with `{#key}` + timed spawn/despawn

```svelte
<!-- App.svelte fragment -->
<script lang="ts">
  let version = $state(0)
</script>
<button onclick={() => version++}>Reset</button>
{#key version}<Scene />{/key}
```

```svelte
<!-- Emitter.svelte -->
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { SvelteSet } from 'svelte/reactivity'
  import { Quaternion, type Vector3Tuple, type QuaternionTuple } from 'three'

  type Body = { id: number; mounted: number; position: Vector3Tuple; quaternion: QuaternionTuple }
  const bodies = new SvelteSet<Body>()
  const q = new Quaternion()
  let nextId = 0, last = 0
  const everyMs = 400, lifeMs = 4000

  useTask(() => {
    const now = performance.now()
    if (last + everyMs < now) {
      bodies.add({ id: nextId++, mounted: now, position: [0, 6, 0], quaternion: q.random().toArray() })
      last = now
    }
    for (const b of bodies) if (b.mounted + lifeMs < now) bodies.delete(b)
  })
</script>

{#each bodies as body (body.id)}
  <T.Mesh position={body.position} quaternion={body.quaternion}>
    <T.BoxGeometry args={[0.3, 0.3, 0.3]} /><T.MeshStandardMaterial color="orange" />
  </T.Mesh>
{/each}
```
`SvelteSet`/`SvelteMap` are reactive collections — add/delete triggers updates.