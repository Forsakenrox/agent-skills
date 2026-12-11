# Models & animation (M1–M8)

All scenes plug into **B1**.

## M1 — GLTF + environment + controls

```svelte
<script lang="ts">
  import { prefersReducedMotion } from 'svelte/motion'
  import { T } from '@threlte/core'
  import { Environment, GLTF, OrbitControls } from '@threlte/extras'
</script>

<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" />

<T.PerspectiveCamera makeDefault position={[5, 2, 5]} fov={25}>
  <OrbitControls autoRotate={!prefersReducedMotion.current} enableDamping enableZoom={false} />
</T.PerspectiveCamera>
<T.AmbientLight />

<GLTF url="https://threejs.org/examples/models/gltf/DamagedHelmet/glTF/DamagedHelmet.gltf"
  oncreate={(scene) => scene.traverse((c) => { c.castShadow = true })} />
```
Ground-projected skybox variant:
```svelte
<Environment isBackground url="…" ground={{ height: 15, radius: 100 }} bind:skybox />
```

## M2 — useGltf typed nodes + texture attach

```svelte
<!-- Mesh.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { DoubleSide, type BufferGeometry, type Texture } from 'three'
  let { geometry, texture, visible, wireframe }:
    { geometry: BufferGeometry; texture: Texture; visible: boolean; wireframe: boolean } = $props()
</script>

<T.Mesh {geometry} {visible}>
  <T.MeshBasicMaterial {wireframe} side={DoubleSide}>
    <T is={texture} attach="map" flipY={false} />
  </T.MeshBasicMaterial>
</T.Mesh>
```

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { OrbitControls, useDraco, useGltf, useTexture } from '@threlte/extras'
  import type { Mesh } from 'three'
  import Part from './Mesh.svelte'

  const gltf = useGltf<{ nodes: { Turtle: Mesh; Heart: Mesh }; materials: {} }>('/models/cards.glb', {
    dracoLoader: useDraco()
  })
  const texture = useTexture('/models/map.png')
  let showHeart = $state(true)
</script>

<T.PerspectiveCamera makeDefault position={[3, 0, 3]} fov={25}>
  <OrbitControls enableDamping />
</T.PerspectiveCamera>
<T.AmbientLight />

{#await gltf then { nodes }}
  {#await texture then map}
    <Part geometry={nodes.Turtle.geometry} texture={map} visible wireframe={false} />
    <Part geometry={nodes.Heart.geometry} texture={map} visible={showHeart} wireframe={false} />
  {/await}
{/await}
```

## M3 — useGltfAnimations: play / stop / reset

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Environment, OrbitControls, useDraco, useGltf, useGltfAnimations } from '@threlte/extras'
  const gltf = useGltf('https://threejs.org/examples/models/gltf/LittlestTokyo.glb', { dracoLoader: useDraco() })
  export const { actions, mixer } = useGltfAnimations<'Take 001'>(() => $gltf)
</script>

<T.PerspectiveCamera makeDefault position={[600, 200, -600]} near={10} far={10000}>
  <OrbitControls enableDamping target={[-60, -75, 0]} />
</T.PerspectiveCamera>
<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" isBackground />
{#await gltf then { scene }}<T is={scene} />{/await}
```
```svelte
<!-- App.svelte fragment -->
<script lang="ts">
  import Scene from './Scene.svelte'
  let scene = $state<Scene>()
  const action = $derived(scene?.actions ? $derivedActions?.['Take 001'] : undefined)
</script>
```
Simpler and safe: keep the controls inside the scene component:
```svelte
<script lang="ts">
  const { actions } = useGltfAnimations<'Take 001'>(() => $gltf)
  let playing = $state(false)
  $effect(() => { $actions['Take 001']?.play(); playing = true })
</script>
<button onclick={() => { $actions['Take 001']?.play(); playing = true }}>play</button>
<button onclick={() => { $actions['Take 001']?.stop(); playing = false }}>stop</button>
<button onclick={() => $actions['Take 001']?.reset()}>reset</button>
```

## M4 — Character idle / walk / run crossfade

```svelte
<!-- Character.svelte -->
<script lang="ts">
  import { GLTF, useGltfAnimations, type ThrelteGltf } from '@threlte/extras'

  type Action = 'idle' | 'walk' | 'run'
  let { action = 'idle' }: { action?: Action } = $props()

  let gltf = $state<ThrelteGltf>()
  const { actions } = useGltfAnimations(() => gltf)
  let current: Action = 'idle'

  $effect(() => { $actions.idle?.play() })   // default pose once loaded

  $effect(() => {
    const cur = $actions[current]
    const next = $actions[action]
    if (!next || cur === next) return
    next.enabled = true
    cur?.crossFadeTo(next, 0.3, true)
    next.play()
    current = action
  })
</script>

<GLTF bind:gltf url="https://threejs.org/examples/models/gltf/Xbot.glb"
  oncreate={(scene) => scene.traverse((c) => { c.castShadow = true })} />
```

## M5 — Skinned clones (many animated characters)

```svelte
<!-- Robot.svelte -->
<script lang="ts">
  import { Group, type SkinnedMesh, type Mesh, type Bone } from 'three'
  import { clone as cloneSkeleton } from 'three/examples/jsm/utils/SkeletonUtils.js'
  import { T, type Props } from '@threlte/core'
  import { useGltf, useGltfAnimations } from '@threlte/extras'

  type ActionName = 'Idle' | 'Walking' | 'Running' | 'Dance' | 'Wave'
  let { action = 'Idle', ref = $bindable(), ...props }:
    Props<Group> & { action?: ActionName; ref?: Group } = $props()

  ref = new Group()
  const gltf = useGltf<{
    nodes: { HandR_1: SkinnedMesh; HandL_1: SkinnedMesh; Bone: Bone }
    materials: { Main: any; Grey: any }
  }>('/models/RobotExpressive.glb')

  const cloneNodes = (scene: Group) => {
    const clone = cloneSkeleton(scene)
    const nodes: Record<string, any> = {}
    clone.traverse((c) => { if (c.name) nodes[c.name] = c })
    return nodes
  }

  const { actions } = useGltfAnimations<ActionName>(() => $gltf, () => ref)
  $effect(() => { $actions[action]?.play() })
</script>

<T is={ref} dispose={false} {...props}>
  {#await gltf then g}
    {@const n = cloneNodes(g.scene)}
    <T.Group rotation={[-Math.PI / 2, 0, 0]} scale={100}><T is={n.Bone} /></T.Group>
    <T.Group position={[0, 2.37, -0.02]} rotation={[-Math.PI / 2, 0, 0]} scale={100}>
      <T.SkinnedMesh geometry={g.nodes.HandR_1.geometry} material={g.materials.Main} skeleton={n.HandR_1.skeleton} />
      <T.SkinnedMesh geometry={g.nodes.HandL_1.geometry} material={g.materials.Main} skeleton={n.HandL_1.skeleton} />
    </T.Group>
  {/await}
</T>
```
```svelte
<Robot action="Walking" position={[-4, 0, 0]} oncreate={(r) => r.lookAt(0, 0, 0)} />
<Robot action="Running" />
<Robot action="Dance" position={[4, 0, 0]} />
```
Key points: geometry/material come from the cached GLTF, **skeleton comes from the clone**;
root uses `dispose={false}`.

## M6 — Suspense + loading overlay

```svelte
<!-- Spaceship.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Float, useGltf, useSuspense } from '@threlte/extras'
  let { name, ...rest }: { name: string } & Record<string, any> = $props()
  const suspend = useSuspense()
  const gltf = suspend(useGltf(`/models/spaceships/${name}.gltf`))
</script>

{#await gltf then { scene }}
  <T.Group {...rest}><Float floatIntensity={3} speed={3}><T is={scene} /></Float></T.Group>
{/await}
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Suspense, Text, BakeShadows } from '@threlte/extras'
  import Spaceship from './Spaceship.svelte'
</script>

<T.OrthographicCamera makeDefault position={[-40, 25, 40]} zoom={30}
  oncreate={(r) => r.lookAt(0, 0, -8)} />
<T.DirectionalLight position={[5, 10, 3]} intensity={2.5} castShadow />

<Suspense final>
  {#snippet fallback()}
    <Text text="Loading..." fontSize={1} color="white" anchorX="50%" anchorY="50%" />
  {/snippet}
  {#snippet error({ errors })}
    <Text text={errors.join(', ')} fontSize={1} color="red" />
  {/snippet}
  <Spaceship name="Bob" position={[-12, 0, 3]} />
  <Spaceship name="Challenger" position={[10, 5, 6]} />
  <BakeShadows />
</Suspense>
```
```svelte
<!-- App.svelte: DOM progress overlay -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { useProgress } from '@threlte/extras'
  import { fromStore } from 'svelte/store'
  import { Tween } from 'svelte/motion'
  import Scene from './Scene.svelte'
  const p = fromStore(useProgress().progress)
  const smooth = Tween.of(() => p.current, { duration: 150 })
</script>

<div class="main"><Canvas><Scene /></Canvas></div>
{#if smooth.current < 1}
  <div class="overlay"><div class="bar" style="width:{smooth.current * 100}%"></div></div>
{/if}

<style>
  .main { height: 100%; }
  .overlay { position: absolute; inset: 0; display: grid; place-items: center; background: white; }
  .bar { height: 8px; background: black; }
</style>
```

## M7 — Character controller (WASD / arrows / gamepad)

```svelte
<script lang="ts">
  import { MathUtils } from 'three'
  import { T, useTask } from '@threlte/core'
  import { Grid, useInputMap, useKeyboard, useGamepad } from '@threlte/extras'
  import Character from './Character.svelte'   // M4

  const keyboard = useKeyboard(() => ({ capture: true }))
  const gamepad = useGamepad()
  const input = useInputMap(({ key, gamepadButton, gamepadAxis }) => ({
    left:    [key('a'), key('ArrowLeft'),  gamepadButton('directionalLeft'),   gamepadAxis('leftStick','x',-1)],
    right:   [key('d'), key('ArrowRight'), gamepadButton('directionalRight'),  gamepadAxis('leftStick','x', 1)],
    forward: [key('w'), key('ArrowUp'),    gamepadButton('directionalTop'),    gamepadAxis('leftStick','y',-1)],
    back:    [key('s'), key('ArrowDown'),  gamepadButton('directionalBottom'), gamepadAxis('leftStick','y', 1)],
    sprint:  [key('Shift'), gamepadButton('leftBumper')]
  }), { keyboard, gamepad })

  keyboard.on('keydown', (e) => { if (e.key.startsWith('Arrow')) e.preventDefault() })

  const sprinting = $derived(input.action('sprint').pressed)
  const mx = $derived(input.axis('left', 'right'))
  const mz = $derived(input.axis('forward', 'back'))
  const moving = $derived(mx !== 0 || mz !== 0)
  const action = $derived<'idle' | 'walk' | 'run'>(moving ? (sprinting ? 'run' : 'walk') : 'idle')

  let x = $state(0), z = $state(0), rotation = $state(0)
  let targetRotation = 0

  useTask((delta) => {
    const speed = sprinting ? 4.5 : 2
    x += mx * speed * delta
    z += mz * speed * delta
    if (moving) targetRotation = Math.atan2(mx, mz)
    let diff = MathUtils.euclideanModulo(targetRotation - rotation + Math.PI, Math.PI * 2) - Math.PI
    rotation += diff * Math.min(1, 10 * delta)
  }, { after: input.task })
</script>

<T.PerspectiveCamera makeDefault fov={50} position={[0, 4, 5]} oncreate={(r) => r.lookAt(0, 1, 0)} />
<T.DirectionalLight position={[5, 10, 5]} intensity={1.5} castShadow />
<T.AmbientLight intensity={0.4} />
<Grid infiniteGrid cellColor="#444" sectionColor="#ff3e00" cellSize={1} sectionSize={5} fadeDistance={12} />
<T.Mesh rotation.x={-Math.PI / 2} position.y={-0.01} receiveShadow>
  <T.CircleGeometry args={[15, 72]} /><T.MeshStandardMaterial color="white" />
</T.Mesh>

<T.Group position={[x, 0, z]} rotation.y={rotation}><Character {action} /></T.Group>
```

## M8 — Third-person follow camera

```svelte
<script lang="ts">
  import { Group, MathUtils, Vector3, type Mesh } from 'three'
  import { T, useTask } from '@threlte/core'
  import { CameraControls, CameraControlsRef, Grid, useFollow } from '@threlte/extras'
  import Character from './Character.svelte'
  // …input map from M7 (keyboard, gamepad, input, mx, mz, sprinting, action)…

  const character = new Group()
  let controls = $state.raw<CameraControlsRef>()
  let pillars = $state<Mesh[]>([])
  let rotation = $state(0), targetRotation = 0
  const worldMove = new Vector3()

  const follow = useFollow(() => ({
    target: character,
    controls,
    lookAtOffset: [0, 1, 0],
    deadZone: [0, 0],
    lookAhead: 0,
    followSmoothTime: 0.15,
    trackRotation: false
  }))

  useTask((delta) => {
    const speed = sprinting ? 4.5 : 2
    follow.getInputDirection(mx, -mz, worldMove)
    character.position.addScaledVector(worldMove, speed * delta)
    if (mx || mz) targetRotation = Math.atan2(worldMove.x, worldMove.z)
    let diff = MathUtils.euclideanModulo(targetRotation - rotation + Math.PI, Math.PI * 2) - Math.PI
    rotation += diff * Math.min(1, 10 * delta)
  }, { after: input.task, before: follow.task })

  // gamepad right stick orbits the camera
  const stick = gamepad.stick('rightStick')
  useTask((delta) => {
    if (!controls || (stick.x === 0 && stick.y === 0)) return
    controls.rotate(-stick.x * 2.8 * delta, -stick.y * 2.8 * delta, true)
  }, { after: [gamepad.task, follow.task] })
</script>

<T.PerspectiveCamera makeDefault fov={55} position={[0, 3, 6]} />
<CameraControls bind:ref={controls} smoothTime={0.2} distance={6} pointerLock
  minPolarAngle={0.3} maxPolarAngle={1.5}
  colliderMeshes={pillars.filter(Boolean)}
  mouseButtons.wheel={CameraControlsRef.ACTION.NONE} />

<T.DirectionalLight position={[5, 10, 5]} intensity={1.5} castShadow />
<T.AmbientLight intensity={0.4} />
<Grid infiniteGrid cellColor="#444" sectionColor="#ff3e00" fadeDistance={15} />

{#each Array.from({ length: 8 }, (_, i) => {
  const a = ((i + 0.5) * Math.PI * 2) / 8; return [Math.cos(a) * 5, Math.sin(a) * 5]
}) as [x, z], i (i)}
  <T.Mesh bind:ref={pillars[i]} position={[x, 1.5, z]} castShadow receiveShadow>
    <T.BoxGeometry args={[1, 3, 1]} /><T.MeshStandardMaterial color="#4a90d9" />
  </T.Mesh>
{/each}

<T is={character} rotation.y={rotation}><Character {action} /></T>
```
Presets (set on CameraControls + useFollow):
| Preset       | distance | polar min/max | azimuth  | lookAtOffset | deadZone  | lookAhead | followSmooth | trackRotation   |
| ------------ | -------- | ------------- | -------- | ------------ | --------- | --------- | ------------ | --------------- |
| Third person | 6        | 0.3 / 1.5     | free     | [0,1,0]      | [0,0]     | 0         | 0.15         | false           |
| Fixed / tank | 5        | 0.4 / 1.4     | free     | [0,1,0]      | [0,0]     | 0         | 0            | true (offset π) |
| Top-down     | 11       | 0.6 / 0.6     | locked 0 | [0,0,0]      | [0,0]     | 0         | 0            | false           |
| Sidescroller | 7        | π/2 / π/2     | locked 0 | [0,1,0]      | [1.5,0.5] | 0         | 0.1          | false           |
| Racing       | 6        | 1 / 1         | locked 0 | [0,0.8,0]    | [0,0]     | 0.4       | 0.05         | false           |
| Cinematic    | 14       | 0.8 / 0.8     | locked 0 | [0,1.2,0]    | [0,0]     | 0         | 0.5          | false           |

Azimuth lock: `minAzimuthAngle={0} maxAzimuthAngle={0}`; free: `-Infinity` / `Infinity`.
Tank controls movement: `rotation -= mx * 2.5 * delta; follow.getTargetDirection(0, -mz, worldMove)`.