# Instancing & effects (I1–I12)

## I1 — 2500 instances, per-instance hover

```ts
// BallInstance.ts
import { Spring } from 'svelte/motion'
import { Color } from 'three'
export class BallInstance {
  y = new Spring(0)
  scale = 1
  color: Color
  constructor(start: Color, end: Color, public x: number, public z: number, t = 0) {
    this.color = start.clone().lerp(end, t)
  }
}
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { Color, DirectionalLight } from 'three'
  import { T, useTask, useThrelte } from '@threlte/core'
  import { Instance, InstancedMesh, interactivity } from '@threlte/extras'
  import { BallInstance } from './BallInstance'

  const size = 20, gap = 2.5, limit = size * size
  const start = new Color('blue'), end = new Color('yellow')
  const items = Array.from({ length: limit }, (_, i) =>
    new BallInstance(start, end, (i % size) * gap - (size * gap) / 2,
      Math.floor(i / size) * gap - (size * gap) / 2, i / limit))

  interactivity({ filter: (hits) => hits.slice(0, 1) })
  const { size: viewport } = useThrelte()
  const zoom = $derived($viewport.width / (1.5 * gap * size))

  const light = new DirectionalLight()
  let t = 0
  useTask((delta) => { t += delta; light.position.set(10 * Math.cos(t), 5, 10 * Math.sin(t)); light.lookAt(0, 0, 0) })
</script>

<T.OrthographicCamera makeDefault {zoom} position={[size, size, size]} oncreate={(r) => r.lookAt(0, 0, 0)} />
<InstancedMesh limit={limit} range={items.length}>
  <T.SphereGeometry /><T.MeshToonMaterial />
  {#each items as item (item)}
    <Instance position={[item.x, item.y.current, item.z]} scale={item.scale} color={item.color}
      rotation.x={Math.PI / 2}
      onpointerenter={() => item.y.set(1)} onpointerleave={() => item.y.set(0)} />
  {/each}
</InstancedMesh>
<T is={light} />
```

## I2 — Instance a whole GLTF

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { InstancedMeshes, OrbitControls, Sky, useGltf } from '@threlte/extras'
  import { DoubleSide, MathUtils, Vector3, type Mesh } from 'three'

  const gltf = useGltf<{ nodes: { Blossom: Mesh; Stem: Mesh }; materials: {} }>('/models/Flower.glb')
  const v = new Vector3()
  const items = Array.from({ length: 500 }, () => {
    v.randomDirection().multiplyScalar(2.5)
    return { x: v.x, z: v.z, s: Math.random() * 0.5 + 0.5, r: Math.random() * Math.PI * 2 }
  })
</script>

{#if $gltf}
  <InstancedMeshes castShadow meshes={$gltf.nodes}
    oncreate={() => $gltf.scene.traverse((c) => { c.castShadow = true; c.receiveShadow = true })}>
    {#snippet children({ components: { Blossom, Stem } })}
      {#each items as item}
        <T.Group position={[item.x, 0, item.z]} scale={item.s} rotation.y={item.r}>
          <Blossom /><Stem />
        </T.Group>
      {/each}
    {/snippet}
  </InstancedMeshes>
{/if}

<T.DirectionalLight position={[0, 3, -15]} castShadow
  shadow.camera.left={-2.5} shadow.camera.right={2.5} shadow.camera.top={2.5} shadow.camera.bottom={-2.5}
  shadow.mapSize={2048} />
<T.Mesh receiveShadow rotation.x={-Math.PI / 2}>
  <T.CircleGeometry args={[2.5]} /><T.MeshStandardMaterial color="#288278" side={DoubleSide} />
</T.Mesh>
<Sky elevation={2} /><T.AmbientLight intensity={0.5} />
<T.PerspectiveCamera makeDefault fov={20} position={[0.5, 0.8, 6.2]} oncreate={(r) => r.lookAt(0, 0.7, 0)}>
  <OrbitControls enableDamping enableZoom={false} target={[0, 0.7, 0]} />
</T.PerspectiveCamera>
```

## I3 — Animated sprite crowd (Aseprite)

```svelte
<!-- DudeSprites.svelte -->
<script lang="ts">
  import { InstancedSprite, buildSpritesheet } from '@threlte/extras'
  import WalkingBehaviour from './WalkingBehaviour.svelte'
  const sheet = buildSpritesheet.fromAseprite('/sprites/player.json', '/sprites/player.png')
</script>

{#await sheet then spritesheet}
  <InstancedSprite {spritesheet} count={1000} playmode="FORWARD" fps={10} billboarding castShadow>
    <WalkingBehaviour />
  </InstancedSprite>
{/await}
```
```svelte
<!-- WalkingBehaviour.svelte -->
<script lang="ts">
  import { useTask } from '@threlte/core'
  import { useInstancedSprite } from '@threlte/extras'
  import { Vector2 } from 'three'

  const { updatePosition, count, sprite } = useInstancedSprite()
  const px = Array.from({ length: count }, () => (Math.random() - 0.5) * 200)
  const pz = Array.from({ length: count }, () => (Math.random() - 0.5) * 200)
  type Agent = { action: 'Idle' | 'Run'; velocity: [number, number]; timer: number }
  const agents: Agent[] = Array.from({ length: count }, () => ({ action: 'Run', velocity: [0, 1], timer: 0.1 }))
  const helper = new Vector2()

  const pickAnimation = (a: Agent) => {
    const horizontal = Math.abs(a.velocity[0] * 2) > Math.abs(a.velocity[1])
    const dir = horizontal ? (a.velocity[0] > 0 ? 'Left' : 'Right') : (a.velocity[1] > 0 ? 'Forward' : 'Backward')
    return `${a.action}${dir}`
  }

  useTask((delta) => {
    for (let i = 0; i < count; i++) {
      const a = agents[i]!
      a.timer -= delta
      px[i]! += a.velocity[0] * delta
      pz[i]! += a.velocity[1] * delta
      if (a.timer < 0) {
        a.action = Math.random() < 0.7 ? 'Run' : 'Idle'
        a.timer = 5 + Math.random() * 5
        if (a.action === 'Run') {
          helper.set(Math.random() - 0.5, Math.random() - 0.5).normalize().multiplyScalar(3)
          a.velocity = helper.toArray()
        } else a.velocity = [0, 0]
        sprite.animation.setAt(i, pickAnimation(a))
      }
      updatePosition(i, [px[i]!, 0.5, pz[i]!])
    }
  })
</script>
```
Scene dressing (pixel-art look):
```svelte
<script lang="ts">
  import { useTexture, Sky } from '@threlte/extras'
  import { BackSide, NearestFilter, RepeatWrapping } from 'three'
  const pixel = (repeat: number) => (t: any) => {
    t.wrapS = t.wrapT = RepeatWrapping; t.repeat.set(repeat, repeat)
    t.minFilter = t.magFilter = NearestFilter; t.needsUpdate = true; return t
  }
  const grass = useTexture('/sprites/pixel-grass.png', { transform: pixel(100) })
  const sky = useTexture('/sprites/pixel-sky.png', { transform: pixel(10) })
</script>
{#if $sky}
  <T.Mesh position.y={-10} scale.y={0.5}>
    <T.SphereGeometry args={[110]} /><T.MeshBasicMaterial map={$sky} side={BackSide} />
  </T.Mesh>
{/if}
{#if $grass}
  <T.Mesh rotation.x={-Math.PI / 2} receiveShadow>
    <T.CircleGeometry args={[110]} /><T.MeshLambertMaterial map={$grass} />
  </T.Mesh>
{/if}
<Sky elevation={13.35} /><T.AmbientLight intensity={1} />
<T.DirectionalLight position={[0, 50, 30]} intensity={3} castShadow shadow.mapSize={[2048, 2048]}
  shadow.camera.left={-20} shadow.camera.right={20} shadow.camera.top={20} shadow.camera.bottom={-20} />
```

## I4 — Static sprite atlas (trees)

```svelte
<script lang="ts">
  import { InstancedSprite, buildSpritesheet, type SpritesheetMetadata } from '@threlte/extras'
  const meta = [{
    url: '/sprites/trees.png', type: 'rowColumn', width: 8, height: 3,
    animations: Array.from({ length: 24 }, (_, i) => ({ name: `tree_${i}`, frameRange: [i, i] }))
  }] as const satisfies SpritesheetMetadata
  const atlas = buildSpritesheet.from<typeof meta>(meta)

  const points = Array.from({ length: 400 }, () =>
    [(Math.random() - 0.5) * 200, (Math.random() - 0.5) * 200] as [number, number])
  let sprite = $state<any>()
  $effect(() => {
    if (!sprite) return
    for (let i = 0; i < points.length; i++) sprite.flipX.setAt(i, Math.random() > 0.6)
    sprite.update()      // required once for PAUSE + autoUpdate={false}
  })
</script>

{#await atlas.spritesheet then spritesheet}
  <InstancedSprite {spritesheet} count={points.length} playmode="PAUSE" autoUpdate={false}
    billboarding castShadow bind:ref={sprite}>
    {#snippet children({ Instance })}
      {#each points as [x, z], i}
        <Instance id={i} position={[x, 1.5, z]} scale={[3, 3]}
          animationName={`tree_${Math.floor(Math.random() * 24)}`} />
      {/each}
    {/snippet}
  </InstancedSprite>
{/await}
```
Freeze a raw frame instead of a named animation: `<Instance frameId={7} … />`.

## I5 — Typed spritesheet hook + flyers

```svelte
<!-- FlyerSprites.svelte -->
<script module lang="ts">
  import { buildSpritesheet, type SpritesheetMetadata } from '@threlte/extras'
  const meta = [{
    url: '/sprites/cacodaemon.png', type: 'rowColumn', width: 8, height: 4,
    animations: [
      { name: 'fly', frameRange: [0, 5] }, { name: 'attack', frameRange: [8, 13] },
      { name: 'idle', frameRange: [16, 19] }, { name: 'death', frameRange: [24, 31] }
    ]
  }] as const satisfies SpritesheetMetadata
  const sheet = buildSpritesheet.from<typeof meta>(meta)
  export const useDemonSprite = sheet.useInstancedSprite   // animation names autocomplete
</script>

<script lang="ts">
  import { InstancedSprite } from '@threlte/extras'
  import Flying from './Flying.svelte'
</script>

{#await sheet.spritesheet then spritesheet}
  <InstancedSprite {spritesheet} count={2000} billboarding castShadow
    hueShift={{ h: 0.3, s: 1.5, v: 1.5 }}>
    <Flying />
  </InstancedSprite>
{/await}
```
```svelte
<!-- Flying.svelte -->
<script lang="ts">
  import { useTask } from '@threlte/core'
  import { useDemonSprite } from './FlyerSprites.svelte'
  const { updatePosition, count, sprite, animationMap } = useDemonSprite()
  sprite.offset.randomizeAll()      // desync playback
  const px = Array.from({ length: count }, () => (Math.random() - 0.5) * 250)
  const py = Array.from({ length: count }, () => 2 + Math.random() * 15)
  const pz = Array.from({ length: count }, () => (Math.random() - 0.5) * 250)
  const vx = Array.from({ length: count }, () => (Math.random() - 0.5) * 4)
  let time = 0
  useTask((delta) => {
    if ($animationMap.size === 0) return
    time += delta
    for (let i = 0; i < count; i++) {
      px[i]! += vx[i]! * delta
      sprite.flipX.setAt(i, vx[i]! < 0)
      updatePosition(i, [px[i]!, py[i]! + Math.sin(time + i), pz[i]!], [5, 5])
      sprite.animation.setAt(i, 'fly')
    }
  })
</script>
```
Multiple files, one animation each:
```ts
const meta: SpritesheetMetadata = [
  { url: '/sprites/goblin/Idle.png', type: 'rowColumn', width: 4, height: 1, animations: [{ name: 'idle', frameRange: [0, 3] }] },
  { url: '/sprites/goblin/Run.png',  type: 'rowColumn', width: 8, height: 1, animations: [{ name: 'run',  frameRange: [0, 7] }] }
]
```
Raw imperative access: `bind:ref={mesh}` → `mesh.setMatrixAt(i, matrix)`, `mesh.animation.setAt(i, name)`,
`mesh.spritesheet.animations`.

## I6 — AnimatedSpriteMaterial

```svelte
<!-- Fire.svelte: sprite + flickering light -->
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { AnimatedSpriteMaterial } from '@threlte/extras'
  import { PointLight } from 'three'
  const light = new PointLight('#FF893D', 100)
  let acc = 0
  useTask((delta) => {
    acc += delta
    while (acc >= 0.1) { acc -= 0.1; light.intensity = Math.random() * 24 + 22 }
  })
</script>

<T.Sprite position.y={-2.3}>
  <AnimatedSpriteMaterial textureUrl="/sprites/fire.png" totalFrames={8} fps={10} />
  <T is={light} distance={1.8} decay={0.5} position={[-0.0, -0.2, 0.02]} />
</T.Sprite>
```
```svelte
<!-- Player.svelte: JSON-driven animations on a lit plane -->
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { AnimatedSpriteMaterial, Suspense } from '@threlte/extras'
  import { Mesh, MeshStandardMaterial } from 'three'
  import { useKeyboard } from '@threlte/extras'

  const kb = useKeyboard()
  const a = kb.key('a'), d = kb.key('d')
  let animation = $state('IdleRight')
  const mesh = new Mesh()
  let sprite = $state.raw<AnimatedSpriteMaterial>()

  useTask((delta) => {
    const dir = Number(d.pressed) - Number(a.pressed)
    animation = dir > 0 ? 'RunRight' : dir < 0 ? 'RunLeft' : animation.replace('Run', 'Idle')
    mesh.position.x += dir * delta * 2
  })
</script>

<Suspense>
  <T is={mesh}>
    <AnimatedSpriteMaterial is={new MeshStandardMaterial()} {animation}
      textureUrl="/sprites/player.png" dataUrl="/sprites/player.json" bind:this={sprite} />
    <T.PlaneGeometry args={[0.5, 0.5]} />
  </T>
</Suspense>
```
One-shot intro animation: `<AnimatedSpriteMaterial animation="In" autoplay loop={false} … />`.
Grass with staggered start: `delay={index * 40}`.

## I7 — MeshLine cursor trails

```svelte
<!-- CursorLine.svelte -->
<script lang="ts">
  import { Mesh, Vector3 } from 'three'
  import { T, useTask, type Props } from '@threlte/core'
  import type { Vector3Tuple } from 'three'

  let { cursorPosition, children, ...props }:
    Props<typeof Mesh, [{ getPoints(): Vector3[] }]> & { cursorPosition: Vector3Tuple } = $props()
  const count = 50
  const make = () => Array.from({ length: count }, () => new Vector3())
  let front = $state.raw(make()), back = make()

  useTask((delta) => {
    back[0]?.fromArray(cursorPosition)
    const alpha = 1e-6 ** delta
    for (let i = 1; i < count; i++) back[i]?.lerp(back[i - 1]!, alpha)
    const tmp = front; front = back; back = tmp
  })
</script>

<T.Mesh {...props}>
  {@render children?.({ getPoints: () => front })}
</T.Mesh>
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { MeshLineGeometry, MeshLineMaterial, interactivity } from '@threlte/extras'
  import { Spring } from 'svelte/motion'
  import type { Vector3Tuple } from 'three'
  import CursorLine from './CursorLine.svelte'
  interactivity()
  const cursor = new Spring<Vector3Tuple>([0, 0, 0])
  const colors = ['#0000ff', '#00ff00', '#00ffff', '#ff0000', '#ff00ff', '#ffff00']
</script>

{#each colors as color, i}
  {@const a = (2 * Math.PI / colors.length) * i}
  <CursorLine {color} cursorPosition={cursor.current}
    position={[0.5 * Math.cos(a), 0.5 * Math.sin(a), 0]}>
    {#snippet children({ getPoints })}
      <MeshLineGeometry points={getPoints()} shape="taper" />
      <MeshLineMaterial width={10} {color} attenuate={false} />
    {/snippet}
  </CursorLine>
{/each}

<T.OrthographicCamera makeDefault zoom={50} />
<T.Mesh visible={false} position.z={-10} scale={100}
  onpointermove={(e) => cursor.set(e.point.toArray())}>
  <T.PlaneGeometry />
</T.Mesh>
```
Dashed animated line: `<MeshLineMaterial dashArray={0.5} dashRatio={0.5} dashOffset={offset} transparent depthTest={false} />`
with `useTask((d) => offset += d / 2)`.

## I8 — Edges / Outlines / Wireframe

```svelte
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { Edges, Outlines, Wireframe } from '@threlte/extras'
  let rotation = $state(0)
  useTask((d) => { rotation += d })
</script>

<T.PerspectiveCamera makeDefault position={[0, 2, 12]} fov={30} />
<T.DirectionalLight position={[5, 5, 5]} />

<T.Group rotation.y={rotation} position.x={-3}>
  <T.Mesh>
    <T.TorusKnotGeometry args={[0.5, 0.15, 128, 64]} />
    <T.MeshToonMaterial color="#ff3e00" />
    <Outlines color="white" />
    <Outlines color="hotpink" thickness={0.05} />
    <Outlines color="yellow" thickness={0.1} />
  </T.Mesh>
</T.Group>

<T.Mesh rotation.y={rotation}>
  <T.BoxGeometry />
  <T.MeshBasicMaterial color="#ff3e00" toneMapped={false} />
  <Edges thresholdAngle={20} color="white" scale={1.01} raycast={() => null} />
</T.Mesh>

<T.Mesh rotation.y={rotation} position.x={3}>
  <T.IcosahedronGeometry args={[1, 1]} />
  <T.MeshToonMaterial color="turquoise" />
  <Outlines color="white" screenspace thickness={3} />
  <Wireframe thickness={0.7} fill="lightgreen" stroke="red" squeeze dash dashRepeats={4} />
</T.Mesh>
```

## I9 — Glow, refraction, discard, contact shadows

```svelte
<script lang="ts">
  import { T, useLoader } from '@threlte/core'
  import { ContactShadows, Environment, FakeGlowMaterial, Float, Grid,
           MeshDiscardMaterial, MeshRefractionMaterial, OrbitControls } from '@threlte/extras'
  import { RGBELoader } from 'three/examples/jsm/Addons.js'
  const env = useLoader(RGBELoader).load('https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr')
</script>

<T.PerspectiveCamera makeDefault position={[0, 7, -8]} fov={60}>
  <OrbitControls enableDamping enablePan={false} />
</T.PerspectiveCamera>
<Grid infiniteGrid cellColor="#46536b" sectionThickness={0} cellSize={5} />
<ContactShadows frames={200} scale={12} blur={2} far={3} opacity={0.5} />

<!-- glow: core + larger shell -->
<T.Group position={[-3, 2, 0]}>
  <T.Mesh><T.IcosahedronGeometry args={[1, 4]} /><T.MeshBasicMaterial color="green" /></T.Mesh>
  <T.Mesh><T.IcosahedronGeometry args={[2, 4]} /><FakeGlowMaterial /></T.Mesh>
</T.Group>

<!-- refraction -->
<Float floatIntensity={5} rotationIntensity={1}>
  <T.Mesh position={[0, 2, 0]} scale={1.5} castShadow>
    <T.OctahedronGeometry args={[1, 0]} />
    {#await env then e}
      <MeshRefractionMaterial envMap={e} ior={2.75} bounces={3} aberrationStrength={0.04} fresnel={0.5} color="#ffdddd" />
    {/await}
  </T.Mesh>
</Float>

<!-- invisible but casts shadow -->
<T.Mesh position={[3, 1, 0]} castShadow>
  <T.SphereGeometry /><MeshDiscardMaterial />
</T.Mesh>

<T.Mesh rotation.x={-Math.PI / 2} receiveShadow>
  <T.CircleGeometry args={[8, 64]} /><T.MeshStandardMaterial color="white" />
</T.Mesh>
```

## I10 — Gradient textures + Wobble

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { LinearGradientTexture, RadialGradientTexture, OrbitControls, Wobble } from '@threlte/extras'
  import { DoubleSide } from 'three'
</script>

<T.PerspectiveCamera makeDefault position={[0, 3, 8]}><OrbitControls enableDamping /></T.PerspectiveCamera>
<T.DirectionalLight position={[2, 6, 3]} intensity={3} castShadow />

<T.Mesh position={[-2.5, 1.5, 0]} scale={2}>
  <T.PlaneGeometry />
  <T.MeshBasicMaterial side={DoubleSide}>
    <LinearGradientTexture width={512} height={512} startX={0} startY={0} endX={0} endY={512}
      stops={[{ offset: 0, color: '#ff00ff' }, { offset: 1, color: '#ffff00' }]} />
  </T.MeshBasicMaterial>
</T.Mesh>

<!-- soft radial ground fade -->
<T.Mesh rotation.x={-Math.PI / 2} receiveShadow>
  <T.CircleGeometry args={[6, 64]} />
  <T.MeshStandardMaterial transparent roughness={0}>
    <RadialGradientTexture outerRadius={256}
      stops={[{ offset: 0, color: 'white' }, { offset: 0.7, color: 'rgba(255,255,255,0)' }]} />
  </T.MeshStandardMaterial>
</T.Mesh>

<T.Mesh position={[2.5, 1.5, 0]} castShadow>
  <T.SphereGeometry args={[1, 32, 32]} />
  <T.MeshStandardMaterial color="#ff7755" roughness={0.1} />
  <Wobble speed={2.5} factor={3} frequency={1} noise={0.1} pulse={0.1} drift={0.1} bendiness={0.5} />
</T.Mesh>
```
Plant preset: `speed={2.5} factor={0.3} noise={0.4} pulse={0.4} drift={0.4} bendiness={0.4} anchor={0.76}`.

## I11 — 3D transitions

```ts
// transitions.ts
import { isInstanceOf } from '@threlte/core'
import { createTransition } from '@threlte/extras'
import { cubicIn, cubicOut } from 'svelte/easing'

export const fade = () => createTransition((ref) => {
  if (!isInstanceOf(ref, 'Material')) return
  ref.transparent = true
  return { duration: 500, tick: (t) => { ref.opacity = t } }
})

export const scale = (from = 0) => createTransition((ref, { direction }) => {
  if (!isInstanceOf(ref, 'Object3D')) return
  return {
    duration: 300,
    easing: direction === 'in' ? cubicOut : cubicIn,
    tick: (t) => ref.scale.setScalar(from + (1 - from) * t)
  }
})
```
```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { Environment, Grid, OrbitControls, ShadowAlpha, transitions, global } from '@threlte/extras'
  import { fade, scale } from './transitions'
  transitions()
  let red = $state(true), blue = $state(true)
</script>

{#if red}
  <T.Mesh castShadow position={[-1.5, 1, 0]} transition={scale(0)}>
    <T.SphereGeometry /><T.MeshStandardMaterial color="red" transparent /><ShadowAlpha />
  </T.Mesh>
{/if}
{#if blue}
  <T.Mesh castShadow position={[1.5, 1, 0]} in={global(scale())} out={global(scale())}>
    <T.SphereGeometry /><T.MeshToonMaterial color="blue" transparent transition={fade()} /><ShadowAlpha />
  </T.Mesh>
{/if}

<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" />
<T.PerspectiveCamera makeDefault position={[0, 3, 10]} fov={30}>
  <OrbitControls enableDamping target={[0, 0.8, 0]} enableZoom={false} />
</T.PerspectiveCamera>
<T.DirectionalLight position={[10, 10, 10]} intensity={Math.PI / 2} castShadow />
<T.Mesh receiveShadow rotation.x={-Math.PI / 2} scale={20}>
  <T.PlaneGeometry /><T.MeshStandardMaterial color="#0F141F" />
</T.Mesh>
```
Stagger per item: `delay: index * 10 + (direction === 'in' ? 200 : 0)` inside `createTransition`.

## I12 — Random / Poisson placement

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { Instance, InstancedMesh, OrbitControls, useGltf } from '@threlte/extras'
  import type { Mesh } from 'three'

  let { regen, count }: { regen: number; count: number } = $props()
  const gltf = useGltf<{ nodes: { Bush: Mesh }; materials: {} }>('/models/Bush.gltf')
</script>

<T.PerspectiveCamera makeDefault position={[20, 20, 20]}><OrbitControls maxPolarAngle={1.56} /></T.PerspectiveCamera>
<T.DirectionalLight position={[3, 10, 7]} castShadow shadow.camera.left={-10} shadow.camera.right={10}
  shadow.camera.top={10} shadow.camera.bottom={-10} />
<T.AmbientLight />
<T.Mesh rotation.x={-Math.PI / 2} receiveShadow>
  <T.PlaneGeometry args={[20, 20]} /><T.MeshStandardMaterial color="green" />
</T.Mesh>

{#key regen}
  {#if $gltf}
    <InstancedMesh castShadow receiveShadow>
      <T is={$gltf.nodes.Bush.geometry} />
      <T.MeshStandardMaterial color="#3d7a3a" />
      {#each Array.from({ length: count }, () => [Math.random(), Math.random(), Math.random(), Math.random()]) as r}
        {@const x = r[0]! * 20 - 10}
        {@const z = r[1]! * 20 - 10}
        <T.Group position={[x, 0, z]} rotation.y={r[2]! * Math.PI * 2} scale={r[3]! * 2 + 0.5}>
          <Instance rotation={[1.96, -0.48, -0.85]} />
        </T.Group>
      {/each}
    </InstancedMesh>
  {/if}
{/key}
```
Poisson-disc (no overlaps): implement/inline a sampler producing `[x, y]` points with a minimum
distance, then feed the same `<Instance>` loop. Variable-radius variant: run the sampler per size
class (large → medium → small) and render one `InstancedMesh` per class.