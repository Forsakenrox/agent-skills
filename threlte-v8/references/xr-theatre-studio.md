# XR, Theatre, Studio (X1–X13)

## X1 — VR / AR entry + desktop fallback

```svelte
<!-- App.svelte -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { VRButton } from '@threlte/xr'   // ARButton for AR
  import Scene from './Scene.svelte'
</script>
<div><Canvas><Scene /></Canvas><VRButton /></div>
<style>div { height: 100%; }</style>
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { OrbitControls } from '@threlte/extras'
  import { XR, Controller, Hand } from '@threlte/xr'
</script>

<XR>
  <Controller left /><Controller right />
  <Hand left /><Hand right />
  {#snippet fallback()}
    <T.PerspectiveCamera makeDefault position={[0, 1.8, 1.5]} oncreate={(r) => r.lookAt(0, 1.8, 0)}>
      <OrbitControls target={[0, 1.8, 0]} enablePan={false} enableZoom={false} />
    </T.PerspectiveCamera>
  {/snippet}
</XR>

<T.Mesh rotation.x={-Math.PI / 2} receiveShadow>
  <T.CircleGeometry args={[5, 64]} /><T.MeshStandardMaterial color="#333" />
</T.Mesh>
<T.Mesh position={[0, 1.5, -1]}><T.BoxGeometry args={[0.3,0.3,0.3]} /><T.MeshStandardMaterial color="hotpink" /></T.Mesh>
<T.AmbientLight /><T.DirectionalLight position={[2, 4, 2]} />
```

## X2 — Controller events, ray label, haptics

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { Text } from '@threlte/extras'
  import { Controller, useController, type XRControllerEvent } from '@threlte/xr'
  import { BufferGeometry, Vector3 } from 'three'

  let { hand }: { hand: 'left' | 'right' } = $props()
  let label = $state('')
  const controller = useController(hand)
  const ray = new BufferGeometry().setFromPoints([new Vector3(0,0,0), new Vector3(0,0,-1000)])

  const onEvent = (e: XRControllerEvent) => {
    label = `${e.data.handedness} ${e.type}`
    if (e.type === 'selectstart') {
      controller.current?.inputSource.gamepad?.hapticActuators[0]?.pulse(0.8, 80)
    }
  }
</script>

<Controller {...{ [hand]: true }}
  onconnected={onEvent} ondisconnected={onEvent}
  onselect={onEvent} onselectstart={onEvent} onselectend={onEvent}
  onsqueeze={onEvent} onsqueezestart={onEvent} onsqueezeend={onEvent}>
  {#snippet targetRay()}
    <Text anchorX="center" fontSize={0.05} text={label} position.y={0.2} />
    <T.Line><T is={ray} /><T.LineBasicMaterial color="hotpink" /></T.Line>
  {/snippet}
</Controller>
```
Simplest form: `<Controller left />` / `<Controller right />`.
Ray direction for spawning particles: `controller.current?.targetRay.getWorldDirection(v).negate()`.

## X3 — Hand pinch → spawn objects

```svelte
<script lang="ts">
  import { Mesh } from 'three'
  import { T } from '@threlte/core'
  import { XR, Hand, Controller, type XRHandEvent } from '@threlte/xr'
  const boxes = $state<Mesh[]>([])
  const onPinchEnd = (e: XRHandEvent) => {
    const tip = e.target?.joints['index-finger-tip']
    if (!tip) return
    const box = new Mesh()
    box.position.copy(tip.position)
    box.quaternion.copy(tip.quaternion)
    boxes.push(box)
  }
</script>

<XR>
  {#each ['left', 'right'] as hand (hand)}
    <Hand {...{ [hand]: true }} onpinchend={onPinchEnd} />
    <Controller {...{ [hand]: true }} />
  {/each}
  {#snippet fallback()}
    <T.PerspectiveCamera makeDefault position={[0, 1.8, 1]} oncreate={(r) => r.lookAt(0, 1.8, 0)} />
  {/snippet}
</XR>

<T.Mesh rotation={[-Math.PI / 2, 0, 0]}><T.CircleGeometry args={[1]} /><T.MeshBasicMaterial /></T.Mesh>
<T.AmbientLight /><T.DirectionalLight />
{#each boxes as box (box.uuid)}
  <T is={box}><T.BoxGeometry args={[0.05,0.05,0.05]} /><T.MeshStandardMaterial color={Math.random() * 0xffffff} /></T>
{/each}
```

## X4 — Hand joints as physics colliders

```svelte
<!-- JointBody.svelte -->
<script lang="ts">
  import { useTask } from '@threlte/core'
  import { handJoints, useHandJoint } from '@threlte/xr'
  import { Collider, RigidBody } from '@threlte/rapier'
  import type { RigidBody as RapierRigidBody } from '@dimforge/rapier3d-compat'

  let { jointIndex, hand }: { jointIndex: number; hand: 'left' | 'right' } = $props()
  let body = $state.raw<RapierRigidBody>()
  const joint = useHandJoint(hand, handJoints[jointIndex]!)
  const radius = $derived($joint?.jointRadius)

  useTask(() => {
    if (!joint.current || !body) return
    const { x, y, z } = joint.current.position
    body.setNextKinematicTranslation({ x, y, z })
  }, { running: () => !!body && !!$joint && radius !== undefined })
</script>

{#if radius}
  <RigidBody bind:rigidBody={body} type="kinematicPosition">
    <Collider shape="ball" args={[radius]} />
  </RigidBody>
{/if}
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Text } from '@threlte/extras'
  import { Attractor, Debug } from '@threlte/rapier'
  import { XR, Hand, useXR } from '@threlte/xr'
  import JointBody from './JointBody.svelte'
  const { isHandTracking } = useXR()
  let debug = $state(false)
</script>

{#if debug}<Debug />{/if}
<XR>
  <Hand left onpinchend={() => (debug = !debug)} />
  <Hand right onpinchend={() => (debug = !debug)} />
  {#if $isHandTracking}
    {#each Array(25) as _, jointIndex}
      <JointBody {jointIndex} hand="left" /><JointBody {jointIndex} hand="right" />
    {/each}
  {/if}
  <Text position={[0, 1.7, -1]} text="Pinch to toggle physics debug." />
</XR>
<Attractor range={50} strength={0.000001} position={[0, 1.7, 0]} />
<T.PerspectiveCamera makeDefault position={[0, 1, 1]} oncreate={(r) => r.lookAt(0, 1.8, 0)} />
<T.AmbientLight />
```
App wraps Canvas content in `<World gravity={[0,0,0]}>`. Add a cloud of small dynamic cubes
(`InstancedMesh` + `RigidBody` + `Instance`) for the hands to push.

## X5 — pointerControls with per-hand hover

```svelte
<script lang="ts">
  import { Mesh } from 'three'
  import { T, useTask } from '@threlte/core'
  import { interactivity } from '@threlte/extras'
  import { Controller, Hand, pointerControls, useXR } from '@threlte/xr'
  import { Spring } from 'svelte/motion'
  import { Vector3 } from 'three'

  interactivity()
  pointerControls('left'); pointerControls('right')
  const { isPresenting } = useXR()

  const hovering = $state({ left: false, right: false, desktop: false })
  const happy = $derived(hovering.left || hovering.right || hovering.desktop)
  const sourceOf = (e: { handedness?: 'left' | 'right' }) => e.handedness ?? 'desktop'
  const scale = new Spring(1)
  const mesh = new Mesh()
  const point = new Vector3(0, 1.5, 1), lookAt = new Vector3()

  useTask(() => { lookAt.lerp(point, happy ? 0.5 : 0.2); mesh.lookAt(lookAt.x, lookAt.y, 1) })
</script>

<Controller left /><Controller right /><Hand left /><Hand right />

<T.Group position={[0, 1.5, -0.5]} scale={$isPresenting ? 0.1 : 1}>
  <T is={mesh} scale={scale.current}
    onclick={() => scale.set(1.5)}
    onpointermove={(e) => point.copy(e.point)}
    onpointerenter={(e) => { hovering[sourceOf(e)] = true; scale.set(1.1) }}
    onpointerleave={(e) => { hovering[sourceOf(e)] = false; if (!happy) scale.set(1) }}
    onpointermissed={() => scale.set(0.5)}>
    <T.BoxGeometry /><T.MeshStandardMaterial color="hotpink" />
    <T.Mesh position={[-0.3, 0.25, 0.5]} raycast={() => null}>
      <T.BoxGeometry args={[0.1, 0.325, 0.1]} /><T.MeshStandardMaterial color="#444" />
    </T.Mesh>
    <T.Mesh position={[0.05, 0.25, 0.5]} raycast={() => null}>
      <T.BoxGeometry args={[0.1, 0.325, 0.1]} /><T.MeshStandardMaterial color="#444" />
    </T.Mesh>
  </T>
</T.Group>
```
**Never** use a single boolean hover flag with two hands — one leaving clobbers the other.

## X6 — touchControls poke buttons

```svelte
<!-- Button.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Spring } from 'svelte/motion'
  let { color, position, onclick }:
    { color: string; position: [number, number, number]; onclick?: () => void } = $props()
  const hovering = $state({ left: false, right: false })
  const pressed = $state({ left: false, right: false })
  const isHovered = $derived(hovering.left || hovering.right)
  const isPressed = $derived(pressed.left || pressed.right)
  const press = new Spring(0)
  const z = $derived(position[2] - press.current * 0.03)
</script>

<T.Mesh position={[position[0], position[1], z]} {onclick}
  onpointerenter={(e) => (hovering[e.handedness] = true)}
  onpointerleave={(e) => (hovering[e.handedness] = false)}
  onpointerdown={(e) => { pressed[e.handedness] = true; press.set(1) }}
  onpointerup={(e) => { pressed[e.handedness] = false; if (!isPressed) press.set(0) }}>
  <T.BoxGeometry args={[0.08, 0.08, 0.04]} />
  <T.MeshStandardMaterial {color} emissive={color} emissiveIntensity={isHovered ? 0.4 : 0.1} />
</T.Mesh>
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { touchControls, Controller, Hand } from '@threlte/xr'
  import Button from './Button.svelte'
  touchControls('left'); touchControls('right')
</script>
<Controller left /><Controller right /><Hand left /><Hand right />
<Button position={[-0.18, 1.3, -0.25]} color="#e11d48" />
<Button position={[-0.06, 1.3, -0.25]} color="#16a34a" />
<Button position={[0.06, 1.3, -0.25]} color="#2563eb" />
```
Debug the touch thresholds by drawing spheres at `useHand(hand).current.hand.joints['index-finger-tip']`
world position with radii ≈ 0.03 (hover) and 0.01 (down).

## X7 — Teleport surfaces & blockers

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { Sky, useDraco, useGltf } from '@threlte/extras'
  import { XR, Controller, Hand, teleportControls } from '@threlte/xr'
  teleportControls('left'); teleportControls('right')
  const gltf = useGltf('/models/ruins.glb', { dracoLoader: useDraco() })
  let showHelpers = $state(false)
</script>

<XR>
  <Controller left /><Controller right /><Hand left /><Hand right />
  {#snippet fallback()}
    <T.PerspectiveCamera makeDefault position={[0, 1.8, 1.5]} oncreate={(r) => r.lookAt(0, 1.8, 0)} />
  {/snippet}
</XR>

{#await gltf then { scene, nodes }}
  <T is={scene} />
  {#each [1,2,3] as n}
    <T is={nodes[`teleportSurface${n}`]} visible={showHelpers} teleportSurface />
  {/each}
  {#each [1,2,3,4,5] as n}
    <T is={nodes[`teleportBlocker${n}`]} visible={showHelpers} teleportBlocker />
  {/each}
{/await}

<Sky elevation={-3} rayleigh={8} azimuth={-90} />
<T.AmbientLight intensity={0.25} />
<T.DirectionalLight intensity={0.5} position={[5, 5, 1]} castShadow />
```
Simple floor: `<T.Mesh teleportSurface>…</T.Mesh>`.

## X8 — XROrigin + useTeleport + useHeadset

```svelte
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { OrbitControls, Text, interactivity } from '@threlte/extras'
  import { Controller, Hand, XR, XROrigin, pointerControls, useHeadset, useTeleport } from '@threlte/xr'
  import { Group } from 'three'

  const pads = [
    { id: 'rose', color: '#fb7185', position: [-1.8, 0, -2.1] as [number,number,number] },
    { id: 'cyan', color: '#22d3ee', position: [0, 0, -3.2] as [number,number,number] },
    { id: 'amber', color: '#f59e0b', position: [1.9, 0, -1.75] as [number,number,number] }
  ]
  const teleport = useTeleport()
  const headset = useHeadset()
  const feet = new Group()
  let active = $state('cyan')
  interactivity()
  pointerControls('left'); pointerControls('right')
  useTask(() => feet.position.set(headset.position.x, 0.02, headset.position.z))
</script>

<XR>
  {#snippet fallback()}
    <T.PerspectiveCamera makeDefault position={[0.2, 2.1, 3.8]} oncreate={(r) => r.lookAt(0, 0.75, -1.6)}>
      <OrbitControls target={[0, 0.7, -1.6]} enablePan={false} />
    </T.PerspectiveCamera>
  {/snippet}
  <!-- rig parent may be rotated/translated; teleport still lands in world space -->
  <T.Group position={[0.75, 0, 0.55]} rotation.y={Math.PI / 5}>
    <XROrigin>
      <Controller left /><Controller right /><Hand left /><Hand right />
    </XROrigin>
  </T.Group>
</XR>

<T is={feet}>
  <T.Mesh rotation.x={-Math.PI / 2} raycast={() => null}>
    <T.RingGeometry args={[0.09, 0.14, 48]} />
    <T.MeshStandardMaterial color="#ecfeff" emissive="#22d3ee" emissiveIntensity={0.9} side={2} />
  </T.Mesh>
</T>

<T.Mesh receiveShadow rotation.x={-Math.PI / 2}>
  <T.CircleGeometry args={[8, 96]} /><T.MeshStandardMaterial color="#0f172a" />
</T.Mesh>

{#each pads as pad (pad.id)}
  <T.Group position={pad.position} onclick={() => { active = pad.id; teleport(pad.position) }}>
    <T.Mesh position.y={0.012} rotation.x={-Math.PI / 2}>
      <T.CircleGeometry args={[0.38, 48]} />
      <T.MeshStandardMaterial color={active === pad.id ? pad.color : '#111827'}
        emissive={pad.color} emissiveIntensity={active === pad.id ? 1.1 : 0.25} />
    </T.Mesh>
  </T.Group>
{/each}

<T.AmbientLight intensity={0.65} />
<T.DirectionalLight castShadow intensity={1.8} position={[3, 5, 2]} />
```

## X9 — AR hit-test placement

```svelte
<script lang="ts">
  import { Mesh, MeshPhongMaterial, CylinderGeometry, type Matrix4 } from 'three'
  import { T } from '@threlte/core'
  import { XR, Controller, Hand, useHitTest } from '@threlte/xr'

  const geometry = new CylinderGeometry(0.1, 0.1, 0.2, 32).translate(0, 0.1, 0)
  let meshes = $state<Mesh[]>([])
  const cursors = { left: new Mesh(), right: new Mesh() }
  const hands = ['left', 'right'] as const
  type Hand = (typeof hands)[number]

  const place = (hand: Hand) => () => {
    if (!cursors[hand].visible) return
    const mesh = new Mesh(geometry, new MeshPhongMaterial({ color: 0xffffff * Math.random() }))
    cursors[hand].matrix.decompose(mesh.position, mesh.quaternion, mesh.scale)
    mesh.scale.y = Math.random() * 2 + 1
    meshes.push(mesh)
  }
  const onHit = (hand: Hand) => (matrix: Matrix4, hit: XRHitTestResult | undefined) => {
    cursors[hand].visible = !!hit
    if (hit) cursors[hand].matrix.copy(matrix)
  }
  useHitTest(onHit('left'), { source: 'leftInput' })
  useHitTest(onHit('right'), { source: 'rightInput' })
</script>

<XR>
  {#each hands as hand}
    <Controller {...{ [hand]: true }} onselect={place(hand)} />
    <Hand {...{ [hand]: true }} onpinchend={place(hand)} />
  {/each}
</XR>

{#each hands as hand}
  <T is={cursors[hand]} matrixAutoUpdate={false}>
    <T.RingGeometry args={[0.15, 0.2, 32]} oncreate={(r) => r.rotateX(-Math.PI / 2)} />
    <T.MeshBasicMaterial />
  </T>
{/each}
<T.HemisphereLight args={[0xffffff, 0xbbbbff, 1]} position={[0.5, 1, 0.25]} />
<T.AmbientLight intensity={0.5} />
{#each meshes as mesh (mesh)}<T is={mesh} />{/each}
```
App uses `<ARButton />`.

## X10 — Theatre quickstart + Sync + select

```svelte
<!-- App.svelte -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { Sequence, Theatre } from '@threlte/theatre'
  import Scene from './Scene.svelte'
  import state from './state.json'
</script>
<div>
  <Canvas>
    <Theatre config={{ state }}>
      <Sequence autoplay iterationCount={Infinity}><Scene /></Sequence>
    </Theatre>
  </Canvas>
</div>
<style>div { height: 100%; }</style>
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { RoundedBoxGeometry, interactivity, useCursor } from '@threlte/extras'
  import { SheetObject } from '@threlte/theatre'
  interactivity()
  const cursor = useCursor()
</script>

<SheetObject key="Directional Light">
  {#snippet children({ Sync, Transform })}
    <Transform><T.DirectionalLight castShadow><Sync intensity color /></T.DirectionalLight></Transform>
  {/snippet}
</SheetObject>
<SheetObject key="Ambient Light">
  {#snippet children({ Sync })}<T.AmbientLight><Sync intensity color /></T.AmbientLight>{/snippet}
</SheetObject>

<T.PerspectiveCamera makeDefault position={[5, 5, 5]} oncreate={(r) => r.lookAt(0, 0, 0)} />

<SheetObject key="Box">
  {#snippet children({ Sync, Transform, select, deselect })}
    <Transform>
      <T.Mesh castShadow onclick={select} onpointermissed={deselect}
        onpointerenter={cursor.onPointerEnter} onpointerleave={cursor.onPointerLeave}>
        <RoundedBoxGeometry radius={0.1} />
        <T.MeshStandardMaterial transparent>
          {#snippet children({ ref })}
            <Sync type={ref} color roughness metalness side opacity />
          {/snippet}
        </T.MeshStandardMaterial>
      </T.Mesh>
    </Transform>
  {/snippet}
</SheetObject>

<T.Mesh receiveShadow position.y={-1} rotation.x={-Math.PI / 2}>
  <T.CircleGeometry args={[1.4, 48]} /><T.MeshStandardMaterial />
</T.Mesh>
```
Editing workflow: add `<Studio />` from `@threlte/theatre` (dev), keyframe, export `state.json`,
then remove Studio and ship with `config={{ state }}`.

## X11 — Sequence playback UI + scrub

```svelte
<!-- App.svelte -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { Project, Sequence, Sheet, type SequenceController } from '@threlte/theatre'
  import Scene from './Scene.svelte'
  import Controller from './Controller.svelte'
  import state from './state.json'
  let sequence = $state<SequenceController>()
  let position = $state(0), playing = $state(false), rate = $state(1)
  let play = $state<(o?: {}) => Promise<boolean>>()
  let pause = $state<(o?: {}) => Promise<boolean>>()
</script>

<div>
  <Canvas>
    <Project config={{ state }}>
      <Sheet>
        <Scene />
        <Sequence bind:sequence bind:playing bind:position bind:play bind:pause
          autoplay iterationCount={3} direction="alternate" delay={1000} {rate} />
      </Sheet>
    </Project>
  </Canvas>
  <Controller bind:position bind:rate {playing} {play} {pause} />
</div>
<style>div { height: 100%; }</style>
```
```svelte
<!-- Controller.svelte -->
<script lang="ts">
  let { position = $bindable(), rate = $bindable(1), playing, play, pause }:
    { position?: number; rate?: number; playing: boolean;
      play?: (o?: {}) => Promise<boolean>; pause?: (o?: {}) => Promise<boolean> } = $props()
</script>

<menu>
  <button onclick={() => (playing ? pause?.() : play?.())}>{playing ? '❚❚' : '▶'}</button>
  <button onclick={() => (rate = rate === 1 ? 0.5 : rate === 0.5 ? 2 : 1)}>x{rate.toFixed(1)}</button>
  <input type="range" min={0} max={1} step={0.01} bind:value={position} />
  <span>{position.toFixed(2)}</span>
</menu>
<style>menu { position: absolute; top: 0; width: 100%; display: flex; gap: 1rem; padding: 1rem; color: white; }</style>
```
Scrub by dragging a 3D object (`useSequence`):
```svelte
<script lang="ts">
  import { interactivity } from '@threlte/extras'
  import { useSequence } from '@threlte/theatre'
  interactivity()
  const { play, pause, position, length } = useSequence()
  let baseline = $state<number>()
</script>

<T.Group
  onpointerenter={pause}
  onpointerleave={() => { play(); baseline = undefined }}
  onpointerdown={(e) => (baseline = e.intersections[0]?.point.y)}
  onpointermove={(e) => {
    if (baseline === undefined) return
    const current = e.intersections[0]?.point.y ?? 0
    $position = $position + ((baseline - current) / 2) * $length
    baseline = current
  }}
  onpointerup={() => (baseline = undefined)}>
  <!-- model here -->
</T.Group>
```
Programmatic config: `const { config, play } = useSequence(); config({ iterationCount: Infinity, rate: 0.3 }); play()`.

## X12 — Theatre action on DOM

```svelte
<!-- App.svelte -->
<script lang="ts">
  import { Project, Sequence, Sheet, Studio } from '@threlte/theatre'
  import Scene from './Scene.svelte'
  import state from './state.json'
</script>
<Studio />
<Project config={{ state }}><Sheet><Sequence /><Scene /></Sheet></Project>
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { createSheetObjectAction, useSequence } from '@threlte/theatre'
  const action = createSheetObjectAction()
  const { position, playing, pause, play } = useSequence()
</script>

<div>
  <button
    onclick={() => ($playing ? pause() : play())}
    use:action={{
      key: 'button',
      props: { x: 0, y: 0, bold: false },
      callback: (node, { x, y, bold }) => {
        node.style.transform = `translateX(${x}px) translateY(${y}px)`
        node.style.fontWeight = bold ? 'bold' : 'normal'
      }
    }}>
    Click Me! {$position.toFixed(2)}
  </button>
</div>
<style>div { height: 100%; display: flex; align-items: center; justify-content: center; }</style>
```

## X13 — Studio StaticState config

```svelte
<!-- App.svelte -->
<script>
  import { Canvas } from '@threlte/core'
  import { Studio } from '@threlte/studio'
  import { NoToneMapping } from 'three'
  import Scene from './Scene.svelte'
</script>
<div><Canvas toneMapping={NoToneMapping}><Studio transient><Scene /></Studio></Canvas></div>
<style>div { width: 100%; height: 100%; }</style>
```
```ts
// config.svelte.ts
import { StaticState } from '@threlte/studio'
export class SceneConfig extends StaticState {
  /**
   * @min 1.5
   * @max 5
   */
  gap = $state(2)
  color = $state('#fe3d00')
  opacity = $state(1)
  showBox = $state(true)
  directionalLightIntensity = $state(2.7)
  ambientLightIntensity = $state(0.13)
}
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { useStaticState } from '@threlte/studio/extensions'
  import { SceneConfig } from './config.svelte'
  import Box from './Box.svelte'
  import Sphere from './Sphere.svelte'

  const ext = useStaticState()
  ext.enableEditor()
  const config = new SceneConfig()
</script>

<T.PerspectiveCamera makeDefault fov={33.75} position={[0, 2, 10]} oncreate={(r) => r.lookAt(0, 0, 0)} />
<T.DirectionalLight position={[3, 10, 7]} intensity={config.directionalLightIntensity} />
<T.AmbientLight intensity={config.ambientLightIntensity} />
<Sphere position={[-config.gap, 0, 0]} />
{#if config.showBox}<Box position={[0, 0, 0]} />{/if}
<Sphere position={[config.gap, 0, 0]} />
```
```svelte
<!-- Box.svelte -->
<script lang="ts">
  import { T, type Props } from '@threlte/core'
  import { RoundedBoxGeometry } from '@threlte/extras'
  import type { Mesh } from 'three'
  import { SceneConfig } from './config.svelte'
  let { ...props }: Props<typeof Mesh> = $props()
  const config = new SceneConfig()
</script>

<T.Mesh {...props}>
  <RoundedBoxGeometry radius={0.3} args={[1.3, 1.3, 1.3]} />
  <T.MeshStandardMaterial color={config.color} transparent opacity={config.opacity} alphaToCoverage />
</T.Mesh>
```
Name objects (`name="Box"`) for a readable hierarchy in the editor. `transient` ⇒ no code write-back.