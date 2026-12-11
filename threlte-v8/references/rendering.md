# Rendering, shaders, WebGPU (R1–R11)

## R1 — Render-to-texture screen

```svelte
<script lang="ts">
  import { T, useTask, useThrelte } from '@threlte/core'
  import { OrbitControls, Sky, useFBO, useGltf } from '@threlte/extras'
  import { CameraHelper, Group, Mesh, MeshStandardMaterial, PerspectiveCamera, PlaneGeometry } from 'three'

  const { renderer, scene } = useThrelte()
  const gltf = useGltf('https://threejs.org/examples/models/gltf/DamagedHelmet/glTF/DamagedHelmet.gltf')
  const fbo = useFBO(() => ({ size: { width: 1024, height: 1024 } }))

  const subject = new Group()
  const cctv = new PerspectiveCamera(40, 1, 2, 20)
  const helper = new CameraHelper(cctv)
  const screen = new Mesh(new PlaneGeometry(), new MeshStandardMaterial({ map: fbo.texture }))
  screen.position.setZ(-6); screen.scale.setScalar(6)

  let t = 0
  useTask((delta) => {
    t += delta * 0.2
    cctv.position.set(5 * Math.cos(t), 2, 5 * Math.sin(t))
    cctv.lookAt(subject.position)
    screen.visible = false; helper.visible = false
    const last = renderer.getRenderTarget()
    renderer.setRenderTarget(fbo)
    renderer.render(scene, cctv)
    renderer.setRenderTarget(last)
    screen.visible = true; helper.visible = true
  })
</script>

<T.PerspectiveCamera makeDefault position={[5, 5, 10]}><OrbitControls /></T.PerspectiveCamera>
<T.AmbientLight /><Sky />
<T is={cctv} manual />
<T is={helper} attach={scene} />
<T is={screen} />
<T is={subject}>
  <T.Group position.y={-1}>{#await gltf then { scene }}<T is={scene} />{/await}</T.Group>
</T>
```
Pixel readback (average screen color, arcade glow):
```ts
const pixels = new Uint8Array(w * h * 4)
const gl = renderer.getContext()
gl.readPixels(0, 0, w, h, gl.RGBA, gl.UNSIGNED_BYTE, pixels)
```

## R2 — CubeCamera reflections

```svelte
<script lang="ts">
  import { T, useLoader, useTask } from '@threlte/core'
  import { CubeCamera, Environment, Grid, OrbitControls } from '@threlte/extras'
  import { EquirectangularReflectionMapping, type Group } from 'three'
  import { RGBELoader } from 'three/examples/jsm/Addons.js'

  const groups = $state<Group[]>([])
  const colors = ['#ff00ff', '#ffff00', '#00ffff']
  let t = 0
  useTask((delta) => {
    t += delta
    groups.forEach((g, i) => g?.position.setY(2 * Math.sin(t + i)))
  })
  const bg = useLoader(RGBELoader).load('https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr', {
    transform: (tex) => { tex.mapping = EquirectangularReflectionMapping; return tex }
  })
</script>

<T.PerspectiveCamera makeDefault position={[8, 5, 8]} />
<OrbitControls enableDamping enablePan={false} />
<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" />
<Grid position.y={-3} cellColor="#fff" sectionColor="#fff" />

{#await bg then background}
  {#each colors as color, index}
    {@const a = (2 * Math.PI / colors.length) * index}
    <T.Mesh position={[3 * Math.cos(a), index, 3 * Math.sin(a)]}>
      <T.SphereGeometry /><T.MeshStandardMaterial {color} />
    </T.Mesh>
    <T.Group bind:ref={groups[index]} position={[3 * Math.cos(a + Math.PI), 0, 3 * Math.sin(a + Math.PI)]}>
      <CubeCamera resolution={256} near={0.1} far={1000} frames={Infinity} {background}>
        {#snippet children({ renderTarget })}
          <T.Mesh>
            <T.SphereGeometry />
            <T.MeshStandardMaterial metalness={1} roughness={0} envMap={renderTarget.texture} />
          </T.Mesh>
        {/snippet}
      </CubeCamera>
    </T.Group>
  {/each}
{/await}
```

## R3 — Bloom (`npm i postprocessing`)

```svelte
<!-- PostFX.svelte: sibling of Scene inside Canvas -->
<script lang="ts">
  import { useTask, useThrelte } from '@threlte/core'
  import { BloomEffect, EffectComposer, EffectPass, RenderPass } from 'postprocessing'

  const { renderer, scene, camera, size, autoRender, renderStage } = useThrelte()
  const composer = new EffectComposer(renderer)
  const renderPass = new RenderPass(scene)
  const bloom = new BloomEffect({ intensity: 1.2, luminanceThreshold: 0.2, mipmapBlur: true })
  const effectPass = new EffectPass(undefined, bloom)
  composer.addPass(renderPass); composer.addPass(effectPass)

  $effect(() => { renderPass.mainCamera = $camera; effectPass.mainCamera = $camera })
  $effect(() => { composer.setSize($size.width, $size.height) })
  $effect(() => {
    const last = autoRender.current
    autoRender.set(false)
    return () => { autoRender.set(last); composer.removeAllPasses(); composer.dispose() }
  })
  useTask((delta) => composer.render(delta), { stage: renderStage })
</script>
```
Stack more effects the same way (arcade look):
```ts
composer.addPass(new EffectPass($camera, new ChromaticAberrationEffect({ offset: new Vector2(0.0005, 0.0005) })))
composer.addPass(new EffectPass($camera, new BrightnessContrastEffect({ brightness: 0, contrast: 0.1 })))
composer.addPass(new EffectPass($camera, new SMAAEffect({ preset: SMAAPreset.LOW })))
```

## R4 — Outline selection

```svelte
<script lang="ts">
  import type { Mesh } from 'three'
  import { useTask, useThrelte } from '@threlte/core'
  import { BlendFunction, EffectComposer, EffectPass, OutlineEffect, RenderPass } from 'postprocessing'
  let { mesh }: { mesh: Mesh } = $props()

  const { scene, renderer, camera, size, autoRender, renderStage } = useThrelte()
  const composer = new EffectComposer(renderer)
  const renderPass = new RenderPass(scene)
  const outline = new OutlineEffect(scene, undefined, {
    blendFunction: BlendFunction.ALPHA, edgeStrength: 100, pulseSpeed: 0, xRay: true, blur: true
  })
  const outlinePass = new EffectPass(undefined, outline)
  composer.addPass(renderPass); composer.addPass(outlinePass)

  $effect(() => { outline.selection.add(mesh); return () => outline.selection.clear() })
  $effect(() => {
    renderPass.mainCamera = $camera; outline.mainCamera = $camera; outlinePass.mainCamera = $camera
  })
  $effect(() => { composer.setSize($size.width, $size.height) })
  $effect(() => {
    const last = autoRender.current; autoRender.set(false)
    return () => { autoRender.set(last); composer.removeAllPasses(); composer.dispose() }
  })
  useTask((delta) => composer.render(delta), { stage: renderStage, autoInvalidate: false })
</script>
```

## R5 — Full-screen custom shader pass

```svelte
<script lang="ts">
  import { T, useTask, useThrelte } from '@threlte/core'
  import { Environment, OrbitControls, useFBO, useGltf } from '@threlte/extras'
  import { FullScreenQuad } from 'three/examples/jsm/postprocessing/Pass.js'
  import { ShaderMaterial, Uniform } from 'three'

  const { camera, renderStage, renderer, scene } = useThrelte()
  const target = useFBO()
  const uScene = new Uniform(target.texture), uTime = new Uniform(0)

  const material = new ShaderMaterial({
    uniforms: { uScene, uTime },
    vertexShader: `varying vec2 vUv; void main(){ vUv = uv; gl_Position = vec4(position,1.0); }`,
    fragmentShader: `
      uniform sampler2D uScene; uniform float uTime; varying vec2 vUv;
      void main(){
        float radius = 1.0 - 0.5 * (1.0 + sin(uTime));
        gl_FragColor = length(vec2(0.5) - vUv) < radius ? texture2D(uScene, vUv) : vec4(0.0,0.0,0.0,1.0);
      }`
  })
  const quad = new FullScreenQuad(material)
  $effect(() => () => { quad.dispose(); material.dispose() })

  useTask((delta) => { uTime.value += delta })
  useTask(() => {
    const last = renderer.getRenderTarget()
    renderer.setRenderTarget(target)
    renderer.render(scene, camera.current)
    renderer.setRenderTarget(last)
    quad.render(renderer)
  }, { stage: renderStage })

  const gltf = useGltf('https://threejs.org/examples/models/gltf/DamagedHelmet/glTF/DamagedHelmet.gltf')
</script>

<!-- App.svelte uses <Canvas autoRender={false}> for this recipe -->
<T.PerspectiveCamera makeDefault position={5}><OrbitControls /></T.PerspectiveCamera>
{#await gltf then { scene }}<T is={scene} />{/await}
<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" isBackground />
```

## R6 — three-addons bloom + PMREM environment

```svelte
<script lang="ts">
  import { T, useTask, useThrelte } from '@threlte/core'
  import { OrbitControls } from '@threlte/extras'
  import { Color, PMREMGenerator, Vector2, type Group, type MeshStandardMaterial } from 'three'
  import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js'
  import { RenderPass } from 'three/addons/postprocessing/RenderPass.js'
  import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js'
  import { OutputPass } from 'three/addons/postprocessing/OutputPass.js'

  const { scene, size, camera, renderer, renderStage } = useThrelte()
  const pmrem = new PMREMGenerator(renderer)
  let ship = $state<Group>()
  let envRT: any

  const composer = new EffectComposer(renderer)
  const renderPass = new RenderPass(scene, $camera)
  const bloom = new UnrealBloomPass(new Vector2($size.width, $size.height), 0.275, 1, 0)
  composer.addPass(renderPass); composer.addPass(bloom); composer.addPass(new OutputPass())
  $effect(() => { composer.setSize($size.width, $size.height); bloom.resolution.set($size.width, $size.height) })
  $effect(() => { renderPass.camera = $camera })

  useTask(() => {
    // bake the scene (stars, lights) into an env map for the ship
    if (ship) {
      envRT?.dispose()
      ship.visible = false
      scene.background = null
      envRT = pmrem.fromScene(scene, 0, 0.1, 1000)
      scene.background = new Color('#598889').multiplyScalar(0.05)
      ship.visible = true
      ship.traverse((c: any) => {
        const m = c.material as MeshStandardMaterial
        if (m && 'envMapIntensity' in m) { m.envMap = envRT.texture; m.envMapIntensity = 100 }
      })
    }
    composer.render()
  }, { stage: renderStage })
</script>
<!-- App.svelte: <Canvas autoRender={false}> -->
```
Spring-by-hand motion (no Spring class):
```ts
acc += (target - value) * 0.002   // stiffness
acc *= 0.95                      // damping
value += acc
```

## R7 — Interactive ShaderMaterial (click pulse)

```svelte
<script lang="ts">
  import { T } from '@threlte/core'
  import { OrbitControls, interactivity } from '@threlte/extras'
  import { PlaneGeometry, Vector3 } from 'three'
  import { SimplexNoise } from 'three/examples/jsm/Addons.js'
  import { Tween } from 'svelte/motion'
  import { quadOut } from 'svelte/easing'
  import vertexShader from './vertex.glsl?raw'
  import fragmentShader from './fragment.glsl?raw'

  const geometry = new PlaneGeometry(30, 30, 100, 100)
  const noise = new SimplexNoise()
  const pos = geometry.getAttribute('position')
  for (let i = 0; i < pos.count; i++) {
    const x = pos.getX(i), y = pos.getY(i)
    pos.setZ(i, noise.noise(x / 5, y / 5) * 2 + noise.noise(x / 40, y / 40) * 3)
  }
  geometry.computeVertexNormals()

  interactivity()
  const pulsePosition = new Vector3()
  const pulseTimer = new Tween(0, { easing: quadOut })
</script>

<T.PerspectiveCamera makeDefault position={[-70, 50, 10]} fov={15}>
  <OrbitControls target.y={1.5} />
</T.PerspectiveCamera>

<T.Mesh {geometry} rotation.x={-Math.PI / 2}
  onclick={({ point }) => {
    pulsePosition.copy(point)
    pulseTimer.set(0, { duration: 0 }).then(() => pulseTimer.set(1, { duration: 2000 }))
  }}>
  <T.ShaderMaterial {vertexShader} {fragmentShader}
    uniforms={{ pulseTimer: { value: 0 }, pulsePosition: { value: new Vector3() } }}
    uniforms.pulseTimer.value={pulseTimer.current}
    uniforms.pulsePosition.value={pulsePosition} />
</T.Mesh>
```
Uniforms are pierced props — declare the object once, then drive `.value` reactively.

## R8 — WebGPU + TSL slice material

```svelte
<!-- SliceMaterial.svelte -->
<script lang="ts">
  import { T } from '@threlte/core/webgpu'
  import { atan, Fn, frontFacing, If, output, PI2, positionLocal, uniform, vec4 } from 'three/tsl'
  import { Color } from 'three/webgpu'

  let { arcAngle = Math.PI / 2, startAngle = 0, sliceColor = 'black', ref = $bindable(), ...props } = $props()
  const uArc = uniform(arcAngle), uStart = uniform(startAngle), uColor = uniform(new Color(sliceColor))
  const angle = atan(positionLocal.y, positionLocal.x).sub(uStart).mod(PI2)
  const inAngle = angle.greaterThan(0).and(angle.lessThan(uArc))

  const outputNode = Fn(() => {
    inAngle.discard()
    If(frontFacing.not(), () => { output.assign(vec4(uColor, 1.0)) })
    return output
  })
  const castShadowNode = Fn(() => { inAngle.discard(); return vec4(0.0, 0.0, 0.0, 1.0) })

  $effect(() => { uArc.value = arcAngle; uStart.value = startAngle; uColor.value.set(sliceColor) })
</script>

<T.MeshPhysicalNodeMaterial outputNode={outputNode()} castShadowNode={castShadowNode()} bind:ref {...props} />
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T, useTask } from '@threlte/core/webgpu'
  import { Environment, OrbitControls, useDraco, useGltf } from '@threlte/extras'
  import { DoubleSide, Group, type Mesh } from 'three/webgpu'
  import SliceMaterial from './SliceMaterial.svelte'

  const gltf = useGltf<{ nodes: { outerHull: Mesh; axle: Mesh; gears: Mesh }; materials: {} }>(
    '/models/gears.glb', { dracoLoader: useDraco() })
  let rotation = $state(0)
  useTask((d) => { rotation += 0.1 * d })
  const group = new Group()
</script>

<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" isBackground />
<T.PerspectiveCamera makeDefault position={[-5, 5, 12]}><OrbitControls enableDamping enableZoom={false} /></T.PerspectiveCamera>
<T.DirectionalLight castShadow intensity={4} position={[6.25, 3, 4]} shadow.mapSize.x={2048} shadow.mapSize.y={2048} />

<T is={group} rotation.y={rotation}>
  {#await gltf then { nodes }}
    <T is={nodes.axle} castShadow receiveShadow><T.MeshPhysicalMaterial metalness={0.5} roughness={0.25} color="#858080" /></T>
    <T is={nodes.gears} castShadow receiveShadow><T.MeshPhysicalMaterial metalness={0.5} roughness={0.25} color="#858080" /></T>
    <T is={nodes.outerHull} castShadow receiveShadow>
      <SliceMaterial arcAngle={Math.PI / 2} startAngle={0} sliceColor="#ff4500"
        metalness={0.5} roughness={0.25} color="#858080" side={DoubleSide} />
    </T>
  {/await}
</T>
```
WebGPU batching of thousands of meshes:
```ts
import { BundleGroup, Mesh, MeshToonNodeMaterial } from 'three/webgpu'
const group = new BundleGroup()
// add meshes with baked matrices; group.add(child)
```
```svelte
<T is={group} />
```

## R9 — CSS2DRenderer labels

```svelte
<!-- App.svelte -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import Scene from './Scene.svelte'
  let element = $state<HTMLElement>()
</script>
<div id="css" bind:this={element}></div>
<div id="main"><Canvas>{#if element}<Scene {element} />{/if}</Canvas></div>
<style>
  #main { height: 100%; }
  #css { position: absolute; top: 0; left: 0; pointer-events: none; }
</style>
```
```svelte
<!-- CssObject.svelte -->
<script lang="ts">
  import type { Snippet } from 'svelte'
  import { T, type Props } from '@threlte/core'
  import { CSS2DObject } from 'three/examples/jsm/renderers/CSS2DRenderer.js'
  let { content, pointerEvents = false, children, ...props }:
    Omit<Props<typeof CSS2DObject>, 'pointerEvents'> & { content?: Snippet; pointerEvents?: boolean } = $props()
  let element = $state<HTMLElement>()
</script>

<div bind:this={element} style:pointer-events={pointerEvents ? 'auto' : 'none !important'}>
  {@render content?.()}
</div>
{#if element}<T {...props} is={CSS2DObject} args={[element]} />{/if}
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T, useTask, useThrelte } from '@threlte/core'
  import { OrbitControls } from '@threlte/extras'
  import { CSS2DRenderer } from 'three/addons/renderers/CSS2DRenderer.js'
  import CssObject from './CssObject.svelte'
  let { element }: { element: HTMLElement } = $props()

  const { autoRenderTask, camera, scene, size } = useThrelte()
  const cssRenderer = new CSS2DRenderer({ element })
  $effect(() => { cssRenderer.setSize($size.width, $size.height) })

  // two renderers → update world matrices exactly once
  const last = scene.matrixWorldAutoUpdate
  scene.matrixWorldAutoUpdate = false
  $effect(() => () => { scene.matrixWorldAutoUpdate = last })
  useTask(() => scene.updateMatrixWorld(), { before: autoRenderTask })
  useTask(() => cssRenderer.render(scene, camera.current), { after: autoRenderTask, autoInvalidate: false })
</script>

<T.PerspectiveCamera makeDefault position={[5, 5, 5]}><OrbitControls enableDamping /></T.PerspectiveCamera>
<T.DirectionalLight position={[0, 10, 10]} />
<CssObject position={[-1, 2, 1]} center={[0, 0.5]}>
  {#snippet content()}<button style="pointer-events:auto">Hello</button>{/snippet}
  <T.Mesh><T.SphereGeometry args={[0.25]} /><T.MeshStandardMaterial color="#4F6FF6" /></T.Mesh>
</CssObject>
```

## R10 — Two scenes, scissor split

```svelte
<script lang="ts">
  import { T, useTask, useThrelte } from '@threlte/core'
  import { Environment } from '@threlte/extras'
  import { Color, PerspectiveCamera, Scene } from 'three'

  const scenes = { left: new Scene(), right: new Scene() }
  scenes.left.background = new Color('red')
  scenes.right.background = new Color('green')

  const { autoRender, renderer, size, renderStage } = useThrelte()
  const camera = new PerspectiveCamera()
  camera.position.setZ(10)

  useTask(() => {
    const half = 0.5 * size.current.width
    renderer.setViewport(0, 0, half, size.current.height)
    renderer.setScissor(0, 0, half, size.current.height)
    renderer.render(scenes.left, camera)
    renderer.setViewport(half, 0, half, size.current.height)
    renderer.setScissor(half, 0, half, size.current.height)
    renderer.render(scenes.right, camera)
  }, { autoInvalidate: false, stage: renderStage })

  $effect(() => { camera.aspect = 0.5 * ($size.width / $size.height); camera.updateProjectionMatrix() })
  $effect(() => {
    const lastAuto = autoRender.current, lastScissor = renderer.getScissorTest()
    autoRender.set(false); renderer.setScissorTest(true)
    return () => { autoRender.set(lastAuto); renderer.setScissorTest(lastScissor) }
  })
</script>

<T.AmbientLight attach={scenes.right} />
<T.Mesh attach={scenes.left}><T.TorusKnotGeometry /><T.MeshStandardMaterial metalness={1} roughness={0} /></T.Mesh>
<T.Mesh attach={scenes.right}><T.TorusKnotGeometry /><T.MeshStandardMaterial metalness={1} roughness={0} /></T.Mesh>
<Environment url="https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr" scene={scenes.left} />
```

## R11 — Trail texture: displacement & reveal

```svelte
<!-- displacement -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { useTrailTexture, interactivity } from '@threlte/extras'
  import { Color, DoubleSide, ShaderMaterial, type Texture } from 'three'
  import { circOut } from 'svelte/easing'
  interactivity()

  let amount = $state(0.15)
  const { texture, onPointerMove } = useTrailTexture(() => ({
    size: 64, radius: 0.3, maxAge: 750, intensity: 0.2, interpolate: 0, smoothing: 0, minForce: 0.3, ease: circOut
  }))

  const material = new ShaderMaterial({
    uniforms: { map: { value: texture }, color: { value: new Color('turquoise') },
                color2: { value: new Color('magenta') }, amount: { value: amount } },
    vertexShader: `
      uniform sampler2D map; uniform float amount; varying float vD;
      void main(){ float d = texture2D(map, uv).r; vD = d;
        vec3 p = position; p.z += d * amount;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(p,1.0); }`,
    fragmentShader: `
      uniform vec3 color; uniform vec3 color2; varying float vD;
      void main(){ gl_FragColor = vec4(mix(color, color2, vD), 1.0); }`,
    wireframe: true, side: DoubleSide
  })
  $effect(() => { material.uniforms.amount!.value = amount })
</script>

<T.PerspectiveCamera makeDefault position={[0, 0, 2.5]} fov={45} />
<T.Group rotation.x={-Math.PI * 0.3}>
  <T.Mesh onpointermove={onPointerMove}>
    <T.PlaneGeometry args={[2, 2, 32, 32]} /><T is={material} />
  </T.Mesh>
</T.Group>
```
Programmatic reveal (no pointer): drive `setTrail(x, y)` from noise and use the texture as `alphaMap`
on the top layer:
```ts
const { texture: trail, setTrail } = useTrailTexture(() => ({ size: 256, radius: 0.2, maxAge: 3500, intensity: 1, interpolate: 2, smoothing: 0.9 }))
useTask((delta) => { time += delta * 0.5; setTrail(0.5 + noise.noise(time, 0) * 0.4, 0.5 + noise.noise(0, time) * 0.4) })
```
```svelte
<T.Mesh position.z={0.001}>
  <T.PlaneGeometry args={[1.6, 1.6]} />
  <T.MeshBasicMaterial map={nextImage} transparent alphaMap={trail} />
</T.Mesh>