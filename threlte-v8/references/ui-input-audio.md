# UI, input, audio (U1–U12)

## U1 — Text (SDF)

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { Grid, OrbitControls, Text } from '@threlte/extras'
</script>

<T.OrthographicCamera makeDefault zoom={80} position={[0, 5, 10]} oncreate={(r) => r.lookAt(0, 0, 0)} />
<OrbitControls enableDamping enableZoom={false} />

<Text
  font="/fonts/inter.ttf"
  text={'hello\nworld'}
  position.y={0.5}
  fontSize={1}
  maxWidth={20}
  lineHeight={1.15}
  letterSpacing={-0.02}
  textAlign="center"
  anchorX="center"
  anchorY="middle"
  color="#ffffff"
  outlineWidth={0.02}
  outlineColor="#000000"
  outlineOpacity={0.8}
/>
<Grid sectionColor="#FF3E00" />
```
Interactive text: add `interactive` + `onpointerenter/leave`. Non-blocking label: `ignorePointer`.

## U2 — Text3DGeometry + Align

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { Align, Environment, Float, OrbitControls, Text3DGeometry } from '@threlte/extras'
</script>

<Align>
  {#snippet children({ align })}
    <T.Mesh>
      <Text3DGeometry font="/fonts/Inter-semibold.blob" text={'Hello\nWorld'}
        size={5} depth={1} curveSegments={12} smooth={0.1}
        bevelEnabled bevelSize={0.2} bevelThickness={0.1} bevelSegments={20}
        oncreate={align} />
      <T.MeshStandardMaterial color="#FD3F00" toneMapped={false} metalness={1} roughness={0.1} />
    </T.Mesh>
  {/snippet}
</Align>

<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" />
<Float rotationIntensity={[0, 3, 0]} rotationSpeed={1} floatingRange={[-5, 5]}>
  <T.PerspectiveCamera makeDefault position={[0, 0, 20]} fov={90}>
    <OrbitControls enableDamping enablePan={false} enableZoom={false} />
  </T.PerspectiveCamera>
</Float>
```

## U3 — HTML in 3D

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { HTML, OrbitControls } from '@threlte/extras'
  import { Spring } from 'svelte/motion'
  let color = $state('#ff8800')
  let hovering = $state(false), down = $state(false)
  const z = Spring.of(() => (down ? -0.15 : hovering ? -0.075 : 0))
  const randomColor = () => `#${Math.floor(Math.random() * 0xffffff).toString(16).padStart(6, '0')}`
</script>

<T.PerspectiveCamera makeDefault fov={30} position={[10, 5, 10]} oncreate={(r) => r.lookAt(0, 0.75, 0)}>
  <OrbitControls target.y={0.75} enableZoom={false} />
</T.PerspectiveCamera>
<T.DirectionalLight position={[0, 10, 10]} /><T.AmbientLight intensity={0.3} /><T.GridHelper />

<T.Mesh position.y={0.5}>
  <T.SphereGeometry args={[0.5]} /><T.MeshStandardMaterial {color} />
  <HTML position.y={1.25} position.z={z.current} transform>
    <button
      onpointerenter={() => (hovering = true)}
      onpointerleave={() => { hovering = false; down = false }}
      onpointerdown={() => { down = true; color = randomColor() }}
      onpointerup={() => (down = false)}>
      I'm a regular HTML button
    </button>
  </HTML>
  <HTML position.x={0.75} transform pointerEvents="none">
    <p style="color:{color}">color: {color}</p>
  </HTML>
</T.Mesh>
```
Occluded iframe ("phone screen"):
```svelte
<HTML transform occlude="blending" rotation.y={Math.PI / 2} position.x={1.2}
  geometry={new RoundedPlaneGeometry(10.5, 21.3, 1.6)}>
  <div class="phone"><iframe title="app" src={window.origin} width="100%" height="100%"></iframe></div>
</HTML>
```
`geometry` must match the surface for blending occlusion (rounded plane = custom `ShapeGeometry`).

## U4 — HUD overlay selector

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T, useTask, useThrelte } from '@threlte/core'
  import { Float, HUD, OrbitControls } from '@threlte/extras'
  import { Quaternion } from 'three'
  import HudScene from './HudScene.svelte'
  let selected = $state('box')
  const quaternion = new Quaternion()
  const { camera } = useThrelte()
  useTask(() => { quaternion.copy(camera.current.quaternion).invert() }, { autoInvalidate: false })
</script>

<T.PerspectiveCamera makeDefault fov={30} position={[11, 5, 11]}>
  <OrbitControls enableZoom={false} />
</T.PerspectiveCamera>
<T.DirectionalLight position={[0, 10, 10]} /><T.AmbientLight intensity={0.6} />
<HUD><HudScene {quaternion} onselect={(s) => (selected = s)} /></HUD>
<Float speed={8}>
  <T.Mesh position.y={0.8} scale={2}>
    {#if selected === 'box'}<T.BoxGeometry args={[0.5,0.5,0.5]} />
    {:else if selected === 'torus'}<T.TorusGeometry args={[0.25,0.1]} />
    {:else}<T.TorusKnotGeometry args={[0.215,0.08,256]} />{/if}
    <T.MeshToonMaterial color="turquoise" />
  </T.Mesh>
</Float>
```
```svelte
<!-- HudScene.svelte -->
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { interactivity, useCursor, useViewport } from '@threlte/extras'
  import type { Mesh, Quaternion } from 'three'
  let { quaternion, onselect }: { quaternion: Quaternion; onselect: (s: string) => void } = $props()
  const viewport = useViewport()
  const meshes: Mesh[] = []
  const cursor = useCursor()
  interactivity()
  useTask(() => { for (const m of meshes) m?.quaternion.copy(quaternion) }, { autoInvalidate: false })
</script>

<T.OrthographicCamera makeDefault zoom={80} position={[0, 0, 10]} />
<T.AmbientLight intensity={Math.PI / 2} />
<T.PointLight position={[10, 10, 10]} decay={0} intensity={Math.PI * 2} />

{#each ['box', 'torus', 'knot'] as kind, i (kind)}
  <T.Mesh bind:ref={meshes[i]}
    position={[$viewport.width / 2 - 1 - i, $viewport.height / 2 - 1, 0]}
    scale={$cursor.hovering ? 1.1 : 1}
    onpointerenter={cursor.onPointerEnter} onpointerleave={cursor.onPointerLeave}
    onclick={() => onselect(kind)}>
    {#if kind === 'box'}<T.BoxGeometry args={[0.5,0.5,0.5]} />
    {:else if kind === 'torus'}<T.TorusGeometry args={[0.25,0.1]} />
    {:else}<T.TorusKnotGeometry args={[0.215,0.08,256]} />{/if}
    <T.MeshToonMaterial color={$cursor.hovering ? 'hotpink' : 'gray'} />
  </T.Mesh>
{/each}
```
Copying the inverse camera quaternion keeps 3D HUD icons facing the viewer.

## U5 — View: scroll page + minimap

```svelte
<!-- scroll page of independent views -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { View } from '@threlte/extras'
  import Scene from './Scene.svelte'
  import * as THREE from 'three'
  const items = Array.from({ length: 20 }, () => ({
    dom: undefined as HTMLDivElement | undefined,
    geometry: new THREE.BoxGeometry(1, 1, 1),
    material: new THREE.MeshStandardMaterial({ color: new THREE.Color().setHSL(Math.random(), 1, 0.7), flatShading: true })
  }))
</script>

<div id="container">
  <div id="content">
    {#each items as item, i}
      <div class="card"><div class="slot" bind:this={item.dom}></div><p>Scene {i + 1}</p></div>
    {/each}
  </div>
  <div id="canvas">
    <Canvas>{#each items as item}<View dom={item.dom}><Scene {...item} /></View>{/each}</Canvas>
  </div>
</div>

<style>
  #container { height: 100%; position: relative; }
  #content { position: relative; z-index: 1; height: 100%; overflow-y: scroll; }
  #canvas { position: absolute; inset: 0; }
  .card { display: inline-block; margin: 1rem; padding: 1rem; box-shadow: 0 2px 6px rgb(0 0 0 / .15); }
  .slot { width: 200px; height: 200px; }
</style>
```
```svelte
<!-- Scene.svelte (per view) -->
<script lang="ts">
  import { T, useTask, useThrelte } from '@threlte/core'
  import { OrbitControls } from '@threlte/extras'
  import { Color } from 'three'
  let { geometry, material } = $props()
  const { scene } = useThrelte()
  scene.background = new Color(0xe0e0e0)
  let rotation = $state(0)
  useTask((d) => { rotation += d })
</script>
<T.PerspectiveCamera makeDefault position={[0, 0, 2]} fov={50} near={1} far={10}>
  <OrbitControls minDistance={2} maxDistance={5} enablePan={false} />
</T.PerspectiveCamera>
<T.HemisphereLight args={[0xaaaaaa, 0x444444, 3]} />
<T.DirectionalLight args={[0xffffff, 1.5]} position={[1, 1, 1]} />
<T.Mesh rotation.y={rotation}><T is={geometry} /><T is={material} /></T.Mesh>
```
Minimap of the same scene:
```svelte
<View dom={minimapElement} {scene}><OrbitControls autoRotate /></View>
```

## U6 — Flex 3D window

```svelte
<!-- Window.svelte -->
<script lang="ts">
  import type { Snippet } from 'svelte'
  import { T } from '@threlte/core'
  import { RoundedBoxGeometry } from '@threlte/extras'
  import { Box, Flex, tailwindParser } from '@threlte/flex'
  import Label from './Label.svelte'
  let { title, width = 500, height = 400, children }:
    { title: string; width?: number; height?: number; children?: Snippet<[{ width: number; height: number }]> } = $props()
</script>

<Flex classParser={tailwindParser} {width} {height} class="flex-col gap-1 p-1">
  <T.Mesh><RoundedBoxGeometry args={[width, height, 20]} radius={6} /><T.MeshBasicMaterial color="#0A0F19" /></T.Mesh>
  <Box class="h-26 w-full items-center justify-start gap-5 pl-8 pr-53">
    {#snippet children({ width, height })}
      <T.Mesh position.z={20}><RoundedBoxGeometry args={[width, height, 20]} radius={5} /><T.MeshBasicMaterial color="#ddd" /></T.Mesh>
      {#each ['#FF6057', '#FDBD2E', '#27C840'] as color}
        <Box class="h-10 w-10">
          <T.Mesh position.z={30.01}><T.CircleGeometry args={[5]} /><T.MeshBasicMaterial {color} /></T.Mesh>
        </Box>
      {/each}
      <Box class="h-full w-auto flex-1 items-center justify-center">
        <Label text={title} z={30.01} color="#454649" />
      </Box>
    {/snippet}
  </Box>
  <Box class="h-auto w-auto flex-1">
    {#snippet children({ width, height })}{@render children?.({ width, height })}{/snippet}
  </Box>
</Flex>
```
```svelte
<!-- Label.svelte -->
<script lang="ts">
  import { Text } from '@threlte/extras'
  import { useReflow } from '@threlte/flex'
  let { text, z = 0, color = 'white' }: { text: string; z?: number; color?: string } = $props()
  const reflow = useReflow()
</script>
<Text font="/fonts/inter.ttf" {text} {color} position.z={z} fontSize={10} anchorX="50%" anchorY="50%" onsync={reflow} />
```
```svelte
<!-- Scene.svelte: paged grid -->
<script lang="ts">
  import { interactivity } from '@threlte/extras'
  import { Box } from '@threlte/flex'
  import Window from './Window.svelte'
  import Cell from './Cell.svelte'
  interactivity()
  let page = $state(1)
  const rows = 4, columns = 4
</script>

<Window title="Gallery" width={600} height={600}>
  <Box class="h-full w-full flex-col items-stretch gap-10 p-10">
    {#each Array(rows) as _, r}
      <Box class="h-auto w-full flex-1 items-center justify-evenly gap-10">
        {#each Array(columns) as _, c}
          <Box class="h-full w-full flex-1">
            {#snippet children({ width, height })}
              <Cell {width} {height} index={(page - 1) * rows * columns + r * columns + c} />
            {/snippet}
          </Box>
        {/each}
      </Box>
    {/each}
    <Box order={999} class="h-40 w-auto items-center justify-center gap-10">
      <button onclick={() => (page = Math.max(1, page - 1))}>prev</button>
      <button onclick={() => (page = page + 1)}>next</button>
    </Box>
  </Box>
</Window>
```
App uses `<Canvas toneMapping={NoToneMapping}>` + `<T.OrthographicCamera makeDefault position.z={1000} zoom={innerWidth/1200} />`.

## U7 — Custom flex class parser

```svelte
<script lang="ts">
  import { Box, Flex, createClassParser } from '@threlte/flex'
  import Plane from './Plane.svelte'
  const classParser = createClassParser((string, props) => {
    for (const cls of string.split(' ')) {
      switch (cls) {
        case 'container':
          props.flexDirection = 'Row'; props.justifyContent = 'Center'
          props.alignItems = 'Stretch'; props.gap = 10; props.padding = 10; break
        case 'item':
          props.width = 'auto'; props.height = 'auto'; props.flex = 1; break
      }
    }
    return props
  })
</script>

<Flex width={300} height={150} {classParser} class="container">
  {#each ['#EB1688', '#113BFA', '#590C65'] as color}
    <Box class="item">
      {#snippet children({ width, height })}<Plane {color} {width} {height} depth={1} />{/snippet}
    </Box>
  {/each}
</Flex>
```
```svelte
<!-- Plane.svelte: depth-layered plane -->
<script lang="ts">
  import { T } from '@threlte/core'
  let { color = 'white', width = 1, height = 1, depth = 0 } = $props()
</script>
<T.Mesh position.z={depth * 20} renderOrder={depth}>
  <T.PlaneGeometry args={[width, height]} /><T.MeshBasicMaterial {color} transparent opacity={0.6} />
</T.Mesh>
```

## U8 — Keyboard visualizer

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { Edges, Text, useKeyboard } from '@threlte/extras'
  import { Spring } from 'svelte/motion'
  const kb = useKeyboard()
  const keys = [
    { k: kb.key('w'), label: 'W', x: 0, y: 1.15 },
    { k: kb.key('a'), label: 'A', x: -1.1, y: 0 },
    { k: kb.key('s'), label: 'S', x: 0, y: 0 },
    { k: kb.key('d'), label: 'D', x: 1.1, y: 0 },
    { k: kb.key('Space'), label: 'Space', x: 0, y: -1.15 }
  ]
  const springs = keys.map(() => Spring.of(() => 0, { stiffness: 0.3, damping: 0.6 }))
  $effect(() => { keys.forEach((k, i) => springs[i]!.target = k.k.pressed ? -0.1 : 0) })
</script>

<T.OrthographicCamera makeDefault zoom={90} position={[5, 5, 8]} oncreate={(r) => r.lookAt(0, 0, 0)} />
<T.AmbientLight intensity={0.6} /><T.DirectionalLight position={[5, 5, 5]} intensity={0.8} />

{#each keys as { k, label, x, y }, i}
  <T.Group position={[x, y, springs[i]!.current]}>
    <T.Mesh>
      <T.BoxGeometry args={[label === 'Space' ? 3.2 : 1, 1, 0.3]} />
      <T.MeshStandardMaterial color={k.pressed ? '#ff3e00' : '#1a1a1a'} />
      <Edges color={k.pressed ? '#ff3e00' : 'rgba(255,255,255,0.2)'} />
    </T.Mesh>
    <Text text={label} fontSize={0.35} anchorX="center" anchorY="middle" position.z={0.16}
      color={k.pressed ? 'white' : '#aaa'} />
  </T.Group>
{/each}
<Text text="Press WASD or Space" fontSize={0.25} color="#666" anchorX="center" position={[0, 2.4, 0]} />
```
`justPressed` / `justReleased` are one-frame flags — render badges from them with Svelte transitions.

## U9 — Gamepad visualizer

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { Edges, Text, useGamepad } from '@threlte/extras'
  import { Color } from 'three'
  const gp = useGamepad()
  const { connected } = gp
  const buttons = [
    { b: gp.button('clusterBottom'), label: 'A', x: 2, y: -0.6 },
    { b: gp.button('clusterRight'), label: 'B', x: 2.65, y: 0 },
    { b: gp.button('clusterLeft'), label: 'X', x: 1.35, y: 0 },
    { b: gp.button('clusterTop'), label: 'Y', x: 2, y: 0.6 },
    { b: gp.button('directionalTop'), label: '▲', x: -2, y: 0.6 },
    { b: gp.button('directionalBottom'), label: '▼', x: -2, y: -0.6 },
    { b: gp.button('directionalLeft'), label: '◀', x: -2.6, y: 0 },
    { b: gp.button('directionalRight'), label: '▶', x: -1.4, y: 0 }
  ]
  const lt = gp.button('leftTrigger'), rt = gp.button('rightTrigger')
  const c1 = new Color(), c2 = new Color()
</script>

<T.OrthographicCamera makeDefault zoom={70} position={[7, 5, 8]} oncreate={(r) => r.lookAt(0, 0, 0)} />
<T.AmbientLight intensity={0.6} /><T.DirectionalLight position={[3, 5, 5]} intensity={0.8} />

<T.Mesh><T.BoxGeometry args={[7, 3, 0.8]} /><T.MeshStandardMaterial color="#eedbcb" /><Edges color="black" /></T.Mesh>

{#each [{ t: lt, x: -2.25, label: 'LT' }, { t: rt, x: 2.25, label: 'RT' }] as { t, x, label }}
  <T.Mesh position={[x, 1.6 - t.value * 0.1, 0]}>
    <T.BoxGeometry args={[1.8, 0.2, 0.5]} />
    <T.MeshStandardMaterial color={c1.set('#555').lerp(c2.set('#ff3e00'), t.value).getHex()} />
    <Text text={label} fontSize={0.18} anchorX="center" position={[0, 0.11, 0]} rotation={[-Math.PI / 2, 0, 0]} />
  </T.Mesh>
{/each}

{#each buttons as { b, label, x, y }}
  <T.Mesh position={[x, y, 0.5 - (b.pressed ? 0.06 : 0)]}>
    <T.BoxGeometry args={[0.6, 0.6, 0.25]} />
    <T.MeshStandardMaterial color={b.pressed ? '#ff3e00' : '#111'} />
    <Edges color="black" />
    <Text text={label} fontSize={0.3} anchorX="center" anchorY="middle" position.z={0.14} color="white" />
  </T.Mesh>
{/each}

<Text text={$connected ? 'Gamepad connected' : 'Connect a gamepad'} fontSize={0.25}
  color={$connected ? '#4a9' : '#888'} anchorX="center" position={[0, -2.25, 0]} />
```
Sticks: `gp.stick('leftStick').x/.y` — map to any indicator.

## U10 — Positional audio + analyser

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T, useThrelte } from '@threlte/core'
  import { AudioListener, Environment, OrbitControls, interactivity } from '@threlte/extras'
  import Turntable from './Turntable.svelte'
  let volume = $state(0), playing = $state(false)
  const { size } = useThrelte()
  const zoom = $derived($size.width / 18)
  interactivity({ filter: (hits) => hits.slice(0, 1) })
</script>

<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" />
<T.OrthographicCamera makeDefault {zoom} position={[6, 9, 9]} oncreate={(r) => r.lookAt(0, 1.5, 0)}>
  <OrbitControls enableDamping autoRotate={playing} autoRotateSpeed={0.5} target.y={1.5} />
  <AudioListener autoResume />
</T.OrthographicCamera>
<T.Mesh rotation.x={-Math.PI / 2} receiveShadow>
  <T.CircleGeometry args={[10, 64]} /><T.MeshStandardMaterial color="#333" />
</T.Mesh>
<Turntable bind:playing bind:volume />
<T.DirectionalLight castShadow position={[10, 20, 8]} intensity={0.3} />
```
```svelte
<!-- Turntable.svelte (essentials) -->
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import { PositionalAudio, useAudioListener, useCursor } from '@threlte/extras'
  import { Spring, Tween } from 'svelte/motion'
  import { PositionalAudio as ThreePositionalAudio } from 'three'

  let { playing = $bindable(false), volume = $bindable(0) } = $props()
  let started = $state(false)
  let audio = $state.raw<ThreePositionalAudio>()
  const speed = new Tween(0, { duration: 1000 })
  const { context } = useAudioListener()
  const analyser = context.createAnalyser()
  const pcm = new Float32Array(analyser.fftSize)
  const cursor = useCursor()

  $effect(() => { audio?.getOutput().connect(analyser) })
  useTask(() => {
    if (!audio) return
    analyser.getFloatTimeDomainData(pcm)
    let sum = 0
    for (const a of pcm) sum += a * a
    volume = Math.sqrt(sum / pcm.length)     // RMS → drive visuals
  })

  const toggle = async () => {
    if (!started) { await context.resume(); started = true }
    playing = !playing
    speed.set(playing ? 1 : 0)
  }
</script>

<T.Mesh position.y={0.5} castShadow receiveShadow
  onclick={toggle} onpointerenter={cursor.onPointerEnter} onpointerleave={cursor.onPointerLeave}>
  <T.BoxGeometry args={[6, 1, 4.4]} /><T.MeshStandardMaterial color="#eedbcb" />
</T.Mesh>

{#if started}
  <PositionalAudio autoplay loop bind:ref={audio} src="/audio/side_a.mp3"
    refDistance={15} playbackRate={speed.current}
    directionalCone={{ coneInnerAngle: 90, coneOuterAngle: 220, coneOuterGain: 0.3 }} />
{/if}
```
Speaker reacts to `volume`: `scale={1 + volume}` on the cone, plus a jump tween when `volume > 0.25`.

## U11 — Align + Resize stages

```svelte
<script lang="ts">
  import { T, useStage, useThrelte } from '@threlte/core'
  import { Align, Edges, Grid, MeshDiscardMaterial, OrbitControls, Resize } from '@threlte/extras'
  let { auto, showCylinder }: { auto: boolean; showCylinder: boolean } = $props()

  const { renderStage, mainStage } = useThrelte()
  const resizeStage = useStage(Symbol('resize'), { after: mainStage, before: renderStage })
  const alignStage = useStage(Symbol('align'), { after: resizeStage, before: renderStage })
</script>

<T.PerspectiveCamera makeDefault position={5}><OrbitControls /></T.PerspectiveCamera>
<T.DirectionalLight position={[5, 10, 4]} intensity={Math.PI} /><T.AmbientLight intensity={0.2} />
<Grid cellColor="#1F3153" sectionColor="#1F3153" cellSize={0.5} sectionThickness={3} />

<!-- unit box reference -->
<T.Mesh position.y={0.5}>
  <MeshDiscardMaterial /><T.BoxGeometry /><Edges color="white" />
</T.Mesh>

<Align stage={alignStage} y={1} auto>
  <Resize stage={resizeStage} {auto}>
    <T.Mesh><T.BoxGeometry /><T.MeshStandardMaterial color="hotpink" /></T.Mesh>
    <T.Mesh position.y={1.5}><T.SphereGeometry /><T.MeshStandardMaterial color="cyan" /></T.Mesh>
    {#if showCylinder}
      <T.Mesh position.y={3}><T.CylinderGeometry args={[1, 1.5, 1]} /><T.MeshStandardMaterial color="yellow" /></T.Mesh>
    {/if}
  </Resize>
</Align>
```
Align with bounding-box feedback:
```svelte
<Align {x} {y} {z} precise auto={autoAlign}
  onalign={({ boundingBox, center }) => { box.copy(boundingBox); c = center }}>
  {#snippet children({ align })}
    <TransformControls onobjectChange={align}>…</TransformControls>
  {/snippet}
</Align>
```
`auto` is not reactive → wrap in `{#key autoAlign}`.

## U12 — Stencil Mask

```svelte
<!-- App.svelte -->
<Canvas createRenderer={(canvas) => new WebGLRenderer({ canvas, stencil: true })}><Scene /></Canvas>
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { Float, Grid, Mask, OrbitControls, TransformControls, useMask } from '@threlte/extras'
  let inverse = $state(true)
  const torusStencil = $derived(useMask(1, inverse))
  const boxStencil = $derived(useMask(2, inverse))
</script>

<T.PerspectiveCamera makeDefault fov={15} position={[3, 4, 15]}>
  <OrbitControls enableDamping target={[0, 0.5, 0]} />
</T.PerspectiveCamera>
<T.DirectionalLight intensity={3} position={[5, 10, 0]} /><T.AmbientLight intensity={0.6} />
<Grid gridSize={[8, 8]} cellColor="#46536b" sectionThickness={0} position.y={-0.3} />

<T.Group position={[0, 1, 2]}>
  {#snippet children({ ref })}
    <Mask id={1}><T.CircleGeometry args={[0.65]} /><T.MeshBasicMaterial /></Mask>
    <T.Mesh><T.RingGeometry args={[0.6, 0.7, 50]} /><T.MeshBasicMaterial /></T.Mesh>
    <TransformControls object={ref} showZ={false} />
  {/snippet}
</T.Group>

<Float floatIntensity={1} floatingRange={[0, 1]}>
  <T.Mesh position={[0, 0.3, 0]}>
    <T.TorusKnotGeometry args={[0.5, 0.15, 100, 12, 2, 3]} />
    <T.MeshStandardMaterial color="#F85122" {...torusStencil} />
  </T.Mesh>
</Float>
<T.Mesh position={[-1.5, 0.5, -2]}>
  <T.BoxGeometry /><T.MeshStandardMaterial color="#0059BA" {...boxStencil} />
</T.Mesh>