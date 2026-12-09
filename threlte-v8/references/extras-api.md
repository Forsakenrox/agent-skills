# @threlte/extras — Additional Components and Plugins

The `@threlte/extras` package provides ready-made abstractions, utilities and plugins. Most components are **abstractions over `<T>`**, forwarding all props and events to the inner `<T>`.

## Installation

```bash
npm install @threlte/extras
```

For WebGPU: import from `'@threlte/extras/webgpu'` if `<Canvas>` is from `@threlte/core/webgpu`.

---

## `interactivity` plugin

Adds click, pointer and wheel events to the application. Called at the top level of a component (usually `Scene.svelte`).

```svelte
<script>
  import { interactivity } from '@threlte/extras'
  interactivity()
</script>
```

### Available events

```svelte
<T.Mesh
  onclick={(e) => console.log('click')}
  oncontextmenu={(e) => console.log('context menu')}
  ondblclick={(e) => console.log('double click')}
  onwheel={(e) => console.log('wheel')}
  onpointerup={(e) => console.log('up')}
  onpointerdown={(e) => console.log('down')}
  onpointerover={(e) => console.log('over')}
  onpointerout={(e) => console.log('out')}
  onpointerenter={(e) => console.log('enter')}
  onpointerleave={(e) => console.log('leave')}
  onpointermove={(e) => console.log('move')}
  onpointermissed={(e) => console.log('missed')}
/>
```

### Event data

All events contain `THREE.Intersection` data plus:

- `eventObject` — the object that registered the event
- `intersections` — all intersections (including handler objects)
- `camera` — camera used for raycasting
- `delta` — distance in pixels between pointerdown and current event (0 = not a click)
- `nativeEvent` — original DOM event
- `pointer` — pointer position in NDC
- `ray` — ray for raycasting
- `stopPropagation()` / `stopImmediatePropagation()` / `stopped`

### Propagation

The event is delivered to the closest object to the camera, then bubbles up through ancestors (like DOM), then to the next object, etc. Objects are **transparent** to events by default. `e.stopPropagation()` stops delivery to farther objects. For an object to block events behind it — a handler with `stopPropagation()` is required:

```svelte
<T.Mesh onclick={(e) => e.stopPropagation()} />
```

### Touch devices

The browser may cancel `pointermove` during a navigation gesture. If the canvas is the primary interaction surface, set `touch-action: none` on the `<Canvas>` parent:

```svelte
<div style="touch-action: none;">
  <Canvas><Scene /></Canvas>
</div>
```

⚠️ Only for fullscreen experiences; on scrollable pages use `pan-y` etc.

### Target and compute

By default events are listened to on the renderer's `domElement` (canvas). Different target:

```ts
interactivity({ target: document })
// or at runtime: const { target } = interactivity(); target.set(document)
```

If target != canvas size — use a `compute(event, state)` function to update `state.pointer` and the raycaster.

---

## `<GLTF>`

Loading a single model by URL. The `url` prop is reactive — on change it loads new content and swaps it in after loading completes. Supports interactivity events.

```svelte
<script>
  import { GLTF, useDraco } from '@threlte/extras'
  const dracoLoader = useDraco() // cached DRACOLoader (Google CDN by default)
</script>

<GLTF url="/models/helmet/DamagedHelmet.gltf" {dracoLoader} />
```

### Compression

- **DRACO**: `useDraco()` or your own `DRACOLoader` instance → prop `dracoLoader`.
- **KTX2**: `useKtx2('path/to/transcoder')` → prop `ktx2Loader`.
- **Meshopt**: `useMeshopt()` → prop `meshoptDecoder`.

---

## Loading hooks (extras)

### `useGltf`

Loading GLTF with caching (uses `useLoader` internally). Returns `AsyncWritable`:

```svelte
<script>
  import { useGltf } from '@threlte/extras'
  const model = useGltf('/model.glb')
</script>

{#await model}
  <LoadingPlaceholder />
{:then value}
  <T is={value} />
{/await}
```

### `useGltfAnimations`

Access to animations and mixer of a loaded GLTF:

```ts
export const { actions, mixer } = useGltfAnimations(() => $gltf, () => ref)
```

---

## `<OrbitControls>`

Automatically uses the default camera and canvas DOM element; invalidates frame on-demand. All props/events are forwarded to the inner `<T>`:

```svelte
<T.PerspectiveCamera makeDefault position={[5, 5, 5]}>
  <OrbitControls onchange={(e) => console.log(e)} />
</T.PerspectiveCamera>
```

---

## `<CameraControls>`

Declarative wrapper over [camera-controls](https://github.com/yomotsu/camera-controls). If nested inside a camera — binds to it; otherwise you can pass `camera={...}`; otherwise — the default camera from `useThrelte`.

```svelte
<T.PerspectiveCamera makeDefault>
  <CameraControls />
</T.PerspectiveCamera>
```

Hook `useCameraControls()` — reactive accessor (`.current` — instance of the nearest `<CameraControls>` in `<Canvas>` or `undefined`):

```ts
const controls = useCameraControls()
controls.current?.setLookAt(5, 5, 5, 0, 0, 0, true)
```

SSR (SvelteKit/Vite): add `ssr: { noExternal: ['camera-controls'] }`.

---

## `<InstancedMesh>` and `<Instance>` — instancing

`<InstancedMesh>` wraps `THREE.InstancedMesh`; each nested `<Instance>` is one instance. Reduces draw calls.

```svelte
<InstancedMesh>
  <T.BoxGeometry />
  <T.MeshStandardMaterial />

  <Instance position.x={5} scale={1} />
  <Instance position.z={2} scale={2} color="red" />
</InstancedMesh>
```

- `limit` — maximum `<Instance>` (default 1000), size of the inner Float32Array.
- `range` — how many instances to render.
- Interactivity events work on `<Instance onclick={...} />`.
- Nesting: instances can be nested inside other objects, parent transforms are applied.
- Multiple `<InstancedMesh>` — via `id`; `<Instance id="tree" />` references the desired mesh.

### `<InstancedMeshes>` (multiple)

Creates one `THREE.InstancedMesh` per passed `THREE.Mesh`. Accepts a map (`$gltf.nodes`) or array:

```svelte
<InstancedMeshes meshes={$gltf.nodes}>
  {#snippet children({ components: { Cube } })}
    <Cube position.y={2} />
  {/snippet}
</InstancedMeshes>
```

⚠️ For large gltf files filter meshes beforehand — each mesh creates a separate InstancedMesh.

---

## `<Audio>` and `<AudioListener>`

**`<AudioListener>` is required** and must be mounted **before** any `<Audio>`/`<PositionalAudio>`. Usually — a child of the camera:

```svelte
<T.PerspectiveCamera makeDefault position={[3, 3, 3]}>
  <AudioListener />
</T.PerspectiveCamera>

<Audio src={'/audio/track.mp3'} />
```

`<Audio>` exports: `play(delay?)`, `pause()`, `stop()`. `<AudioListener>` has: `resumeContext()`, `audioContext`. Multiple listeners — via `id` (e.g. left-ear/right-ear), and `<Audio id="...">` connects to the desired one.

---

## `<Environment>` and `<CubeEnvironment>`

### `<Environment>`

Asynchronously loads an equirectangular texture and assigns `scene.environment` and/or `scene.background`. Loader is chosen by URL extension: `.exr` → EXRLoader, `.hdr` → RGBELoader, others → TextureLoader. Old texture is disposed on change/unmount.

- Prop `texture` — pre-loaded texture (bindable). If both `url` and `texture` are set — the url texture overwrites the prop after loading.
- Suspense: loading by `url` suspends — use with `<Suspense>` and snippet `fallback`.
- Grounded skybox: `ground={true}` or `{ height, radius, resolution }`; bindable `skybox` — a `GroundedSkybox` instance (recommended `position.y = height`). New instance is created when `ground` updates.
- Props are reactive, including `scene` — on scene change the original environment/background are restored.

### `<CubeEnvironment>`

Like `<Environment>`, but for `THREE.CubeTexture`: prop `urls` — six textures in order `[+X, -X, +Y, -Y, +Z, -Z]`. `.hdr` → HDRCubeTextureLoader, others → CubeTextureLoader. Does not support GroundedSkybox.

---

## `<Billboard>`

Port of drei's Billboard — rotates content toward the camera (or a specified object). Prop `follow={false}` disables tracking.

```svelte
<Billboard>
  <T.Mesh>
    <T.PlaneGeometry args={[2, 2]} />
    <T.MeshStandardMaterial />
  </T.Mesh>
</Billboard>
```

---

## `<Float>`

Port of drei's Float — "floating" content. Props: `floatIntensity`, `rotationSpeed`, `rotationIntensity` (both ≠ 0 for rotation), `floatingRange` (tuple along Y or array of three tuples per axis), `seed`.

---

## `<Align>`

Computes bounding box and aligns children along axes. Props `x`, `y`, `z`: number from -1 to 1 (-1 — left/bottom, 0 — center, 1 — right/top; `false` — ignore axis). Prop `auto` — re-alignment on child mount/unmount. Exports `align()` and snippet prop `align` (at most once per frame). Event `onalign` with bounding box data (`width`, `height`, `depth`, `boundingBox`, `center` etc.).

---

## `<Bounds>`

Automatically centers the camera on its children.

---

## `<Detailed>` — LOD

Wrapper over `THREE.LOD`. Children accept prop `distance` (visibility threshold, default 0) and `hysteresis` (flicker protection at boundaries, default 0). Distance is measured **to `<Detailed>` itself**, not to children.

```svelte
<Detailed>
  <T.Mesh><T.BoxGeometry /></T.Mesh>
  <T.Mesh distance={10}><T.BoxGeometry /></T.Mesh>
</Detailed>
```

---

## `<BakeShadows>`

Instantly "freezes" all shadow maps on mount (and unfreezes on unmount) — shadows are computed once. Perfect for static scenes. Inside `<Suspense>` freeze happens after exiting the suspended state.

---

## `<ContactShadows>`

Port of drei's ContactShadows — contact shadows directed upward (+Y). Props: `opacity`, `scale` (number or `[x, y]`), `blur`, `far`, `resolution`, `color`. `frames={1}` — render once; `bind:refresh` + `frames={0}` — manual refresh. ⚠️ Do not move along X/Z.

---

## `<CSM>` — Cascaded Shadow Maps

```svelte
<CSM cascades={4} maxFar={1000} lightDirection={[1, -1, 1]}>
  <!-- scene -->
</CSM>
```

- Shadows must be enabled (don't disable `shadows` on `<Canvas>`).
- All props are reactive; changing `cascades` recreates the instance.
- **WebGL**: patches material shaders, supports only `MeshStandardMaterial`/`MeshPhongMaterial`; wrapper is required.
- **WebGPU**: single DirectionalLight via shadow node — all materials work; wrapper not required (but snippet children works in both).
- ⚠️ `castShadow` on any lights inside `<CSM>` → crash.
- Custom splits: `mode={() => [0.05, 0.3, 1]}`.
- `bind:csm` — access to the instance (e.g. for CSMHelper).
- Fallback: `enabled={bool}` + snippet `fallback`.

---

## `<Grid>`

Robust grid implementation (`THREE.Mesh` + PlaneGeometry). Props:

- `type`: `'grid'` (default) | `'lines'` (+ prop `axis`) | `'circular'` (+ `maxRadius`) | `'polar'` (+ `cellDividers`, `sectionDividers`).
- `cellSize` / `sectionSize` — cell size (default 1) and section size (default 10).
- `cellColor`, `cellThickness`, `sectionColor`, `sectionThickness`.
- `gridSize` — PlaneGeometry size; `infiniteGrid={true}` — infinite grid.
- `fadeDistance`, `fadeStrength` (0 = no fade), `fadeOrigin`.
- Custom geometry via slot: `<Grid><T.BoxGeometry /></Grid>`.
- `followCamera` — grid follows the camera on the selected plane.
- `depthWrite={true}` — grid blocks transparent objects behind it (by default doesn't write to depth buffer).

---

## `<HTML>`

Port of drei's Html — binding HTML content to a scene object with projection. ⚠️ The `<Canvas>` container must have `position: relative|absolute|sticky|fixed`.

Props: `transform` (matrix3d), `occlude` (`true` | `'blending'`; blending requires `pointer-events: none` on canvas), `sprite`, `center`, `portal={document.body}`, `autoRender={false}` + export `render()`. Event `onvisibilitychange={(isVisible) => ...}`.

---

## `<HUD>`

Heads-up display — a separate scene with its own camera and Threlte context (the rest from `useThrelte` is reused). Recommendation: move HUD content into a separate `Scene` component.

---

## `<CubeCamera>`

Wrapper over Three.js CubeCamera with prop `renderTarget`. Children are hidden before rendering to target. Snippet prop `children({ renderTarget })` — use `renderTarget.texture` as envMap.

- `frames` (default Infinity) — how many times to render; for a static scene = number of CubeCameras in the scene.
- Manual control: `frames={0}` + export/snippet `update()` and `restart()`.
- Scene props: `background`, `fog` (only when rendering to target).
- Callbacks: `onupdatestart`, `onupdatestop`.

---

## `<Decal>`

Declarative DecalGeometry. By default uses the parent mesh as surface; projector must intersect the surface. Without rotation looks at parent center; single number = rotation along the surface. Slot material overrides the default.

---

## `<Edges>`

Abstraction over `THREE.EdgesGeometry` — automatically takes geometry from the parent. Edges are shown when the angle between faces exceeds `threshold`.

```svelte
<T.Mesh geometry={new BoxGeometry()} material={new MeshBasicMaterial()}>
  <Edges color="black" />
</T.Mesh>
```

---

## `<BackdropGeometry>`

Curved plane "studio backdrop" — breaks light and shadows more interestingly. ⚠️ Changing `segments` rebuilds geometry — don't update in hot-path (`useTask`).

---

## `bvh` plugin

Accelerates raycasting via [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh). All Mesh/BatchedMesh/Points created in the component and its children get BVH methods. Usually together with `interactivity`:

```svelte
<script lang="ts">
  import { bvh, interactivity, BVHSplitStrategy } from '@threlte/extras'

  const { raycaster } = interactivity()
  raycaster.firstHitOnly = true

  const options = $state({ enabled: true, strategy: BVHSplitStrategy.SAH /* ... */ })
  bvh(() => options)
</script>
```

Per-object options via prop `bvh={{ maxDepth: 10 }}` (types — via `Threlte.UserProps`). ⚠️ The bounding tree is **not** recalculated on geometry change — only on ref change; for geometry changes recreate the mesh (`{#key geometry}`).

---

## `layers` plugin

Inheritance of the `layers` prop on `<T>`: value on parent applies to all children without their own `layers`.

```svelte
<script>
  import { layers } from '@threlte/extras'
  layers()
</script>

<T.PerspectiveCamera layers={[4, 5]} />
<T.Group layers={4}>
  <T.Mesh><!-- layer 4 --></T.Mesh>
  <T.Mesh layers={'all'><!-- all layers --}></T.Mesh>
</T.Group>
```

---

## `<Mask>` and `useMask` — stencil masks

⚠️ Requires stencil buffer: from r163 default is `false` → `<Canvas createRenderer={(canvas) => new WebGLRenderer({ canvas, stencil: true })}>`.

```svelte
<Mask id={1}>
  <T.PlaneGeometry />
  <T.MeshBasicMaterial />
</Mask>

<script lang="ts">
  import { useMask } from '@threlte/extras'
  const stencil = useMask(1) // second argument true — inversion
</script>

<T.Mesh>
  <T.TorusKnotGeometry />
  <T.MeshStandardMaterial {...stencil} />
</T.Mesh>
```

Composite masks — repeated `id`. `colorWrite`/`depthWrite` on `<Mask>` — usage as a regular mesh.

---

## `<Gizmo>`

Gizmo for snap-to camera. Props `controls` (OrbitControls/CameraControls) or nesting inside the controls component. Axes `x, y, z, nx, ny, nz` (or `right, top, front, left, bottom, back` for `type="cube"`) accept `GizmoAxisOptions`: `{ enabled, label, color, labelColor, opacity, scale, line, border: { size, color }, hover: {...} }`.

---

## `<ImageMaterial>`

Shader image material with auto-cover (like CSS background: cover). Props: `url`, `radius`, `zoom`, `transparent`, `side`. Color correction: `brightness`, `contrast`, `hue` (0–1), `saturation`, `lightness`; monochrome — `monochromeColor` + `monochromeStrength`; advanced processing with texture `colorProcessingTexture` (R=hue, G=saturation, B=lightness, A=opacity) with `alphaThreshold` and `alphaSmoothing`. Works with instanced/batched meshes. Effect order: alpha override → brightness → contrast → HSL → monochrome → negative.

---

## `<AnimatedSpriteMaterial>`

Spritesheet animation (Aseprite JSON hash format supported). Props: `textureUrl`, `dataUrl` (+ `animation="Idle"` from tags) or without metadata: `totalFrames`, `rows`, `columns`, `startFrame`, `endFrame`. Exports: `play()`, `pause()`. Can be attached to `<T.Sprite>` and `<T.Mesh>` (with mesh — MeshBasicMaterial by default; custom type via `is={THREE.MeshStandardMaterial}`).

---

## `<InstancedSprite>` (experimental)

Efficient spawning of a large number of animated sprites. Required props: `count`, `spritesheet` (`{ spritesheet, texture }`; recommended utility `buildSpritesheet()`). Optional: `autoUpdate`, `billboarding`, `playmode` (`FORWARD|REVERSE|PAUSE|PINGPONG`), `fps`, `alphaTest`, `transparent`, `randomPlaybackOffset`, `hueShift`.

Hook `useInstancedSprite()` (in a child): `{ count, updatePosition(id, position, scale?), animationMap, sprite }`. API `sprite`: `play(name, loop?, playmode?).at(id)`, `animation.setAt(id, name)`, `loop.setAt`, `playmode.setAt`, `billboarding.setAll/setAt`. TS: `useInstancedSprite<AnimationNames>()`.

Slot component `<Instance id={i} position scale animationName playmode billboarding offset loop flipX flipY frameId />` — declarative alternative.

---

## `<LinearGradientTexture>`

Reactive linear gradient texture (OffscreenCanvas + CanvasTexture, renderer colorspace). Auto-attach to parent's `map` (`attach={false}` to disable; `bind:ref`). Props: `stops` (array of `{ color, offset }`, offset 0–1), `startX/startY/endX/endY`. If colors don't match — adjust toneMapping on `<Canvas>`.

---

## `<FakeGlowMaterial>`

Port of fake-glow-material-r3f — glowing outline via shader (without postprocessing). Props: `glowColor` etc. ⚠️ Requires sufficiently "smooth" mesh geometry; for cubes use a sphere on top.

---

## `<AsciiRenderer>`

Wrapper over Three.js AsciiEffect — renders the scene into an HTML table overlaying the canvas. Props: `characters` (sorted by increasing "density"), `fgColor`, `bgColor`, `options` (`{ color, block, invert, resolution, scale }`). On `options` change a new effect is created. Exports: `start()`, `stop()`, `getEffect()`; prop `autoRender={false}` to disable the render task. Parent element — `position: relative`.

---

## Other extras utilities/hooks

- **`useCameraControls()`** — see [`<CameraControls>`](#cameracontrols).
- **`useMask(id, invert?)`** — stencil props for material.
- **`useDraco()`, `useKtx2(path)`, `useMeshopt()`** — cached compression loaders for `<GLTF>`.
- **`buildSpritesheet()`** — building spritesheet metadata for `<InstancedSprite>`.

---

## Common Mistakes

1. **`interactivity()` not called** → click/pointer events on `<T>` won't work.
2. **Plugins outside scene root** → plugins are injected via context; call in `Scene.svelte`.
3. **`<AudioListener>` missing or mounted after `<Audio>`** → sound doesn't work.
4. **Stencil disabled (three r163+)** → `<Mask>` doesn't work without `stencil: true` in custom renderer.
5. **`castShadow` on lights inside `<CSM>`** → application crash.