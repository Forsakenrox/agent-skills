# @threlte/core

```ts
import { Canvas, T, extend, useTask, useThrelte, useStage, useLoader,
         useParent, useCache, injectPlugin, isInstanceOf, observe, asyncWritable } from '@threlte/core'
import type { Props, Task } from '@threlte/core'
```

## Canvas

| Prop             | Type                                                          | Notes                                              |
| ---------------- | ------------------------------------------------------------- | -------------------------------------------------- |
| `autoRender`     | `boolean` (default `true`)                                    | `false` → you render (postprocessing, multi-scene) |
| `toneMapping`    | `NoToneMapping`, `ACESFilmicToneMapping`, `AgXToneMapping`, … | from `three`                                       |
| `createRenderer` | `(canvas) => Renderer`                                        | custom renderer options                            |

```svelte
<Canvas createRenderer={(canvas) => new WebGLRenderer({ canvas, antialias: false, stencil: true })}>
  <Scene />
</Canvas>
```
Parent element must have a size. → recipe **B1**.

## `<T>`

Forms: `<T.Mesh>`, `<T is={Mesh}>` (class, use `args`), `<T is={instance}>` (adopt object).

| Prop                  | Meaning                                                                                                                                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `is`                  | Three.js class or instance                                                                                                                                                                              |
| `args={[…]}`          | constructor args; change ⇒ recreate                                                                                                                                                                     |
| `attach`              | auto `"geometry"`/`"material"`; explicit `"map"`, `"background"`, `"fog"`, `{object3D}`, `{false}`                                                                                                      |
| `makeDefault`         | cameras: become the rendering camera                                                                                                                                                                    |
| `manual`              | cameras: skip auto aspect/projection updates (FBO/secondary cameras)                                                                                                                                    |
| `bind:ref`            | underlying instance (`$state.raw`)                                                                                                                                                                      |
| `oncreate={(ref)=>…}` | once after creation (`ref.lookAt(...)`)                                                                                                                                                                 |
| `dispose`             | `false` ⇒ keep shared/cached assets alive                                                                                                                                                               |
| any prop              | `position`, `rotation`, `scale`, `quaternion`, `visible`, `color`, `intensity`, `castShadow`, `receiveShadow`, `renderOrder`, `frustumCulled`, `matrixAutoUpdate`, `raycast={() => null}`, `userData.*` |
| pierced               | `position.y`, `shadow.camera.left`, `shadow.mapSize.width`, `material.envMapIntensity`, `uniforms.uTime.value`, `map.wrapS`                                                                             |
| scalar shorthand      | `position={5}` ⇒ x=y=z=5                                                                                                                                                                                |
| events                | `onclick`, `onpointerdown/up/enter/leave/over/out/move/missed` (need `interactivity()`)                                                                                                                 |

Children snippet gets the ref:
```svelte
<T.Group>
  {#snippet children({ ref })}<TransformControls object={ref} />{/snippet}
</T.Group>
```
Attach examples:
```svelte
<T.MeshBasicMaterial><T is={texture} attach="map" flipY={false} /></T.MeshBasicMaterial>
<T.Color args={['#0e0e12']} attach="background" />
<T.Mesh attach={otherScene}>…</T.Mesh>
```

### extend — custom classes
```ts
import { extend } from '@threlte/core'
import { RoundedBoxGeometry } from 'three/examples/jsm/geometries/RoundedBoxGeometry.js'
extend({ RoundedBoxGeometry })
```
```svelte
<T.RoundedBoxGeometry args={[1, 1, 1, 4, 0.1]} />
```
→ recipe **B5**.

### Typing wrappers
```ts
import type { Props } from '@threlte/core'
let { children, ...rest }: Props<Group> = $props()
// class + snippet params: Props<typeof Mesh, [{ getPoints(): Vector3[] }]>
```
→ recipe **B7**.

## useTask

```ts
const { task, start, stop } = useTask((delta) => { … }, options)
```
| Option             | Meaning                                                  |
| ------------------ | -------------------------------------------------------- |
| `stage`            | run in a stage (`{ stage: renderStage }`)                |
| `before` / `after` | order vs other task(s); accepts array                    |
| `running`          | `() => boolean` reactive gate                            |
| `autoInvalidate`   | default `true` keeps loop hot; `false` for passive tasks |

`delta` is seconds. Pass `task` around to order other tasks against it.

## useThrelte

```ts
const { scene, camera, renderer, size, dom, invalidate, autoRender,
        renderStage, mainStage, scheduler, shouldRender, autoRenderTask } = useThrelte()
```
- `scene` — root `THREE.Scene` (plain object)
- `camera`, `size`, `autoRender` — stores: `$camera`, `$size.width`, `autoRender.set(false)`; also `.current`
- `invalidate()` — request a frame in on-demand mode
- `renderer.toneMappingExposure = x`, `renderer.setClearColor(c)`

## Stages & scheduler

Default order: `mainStage` → … → `renderStage`. Insert stages when order matters:
```ts
const resizeStage = useStage(Symbol('resize'), { after: mainStage, before: renderStage })
const alignStage  = useStage(Symbol('align'),  { after: resizeStage, before: renderStage })
const afterRender = useStage('after-render', { after: renderStage })
scheduler.createStage(Symbol('viewport'), { before: renderStage })
scheduler.removeStage(key)   // scheduler.stages is iterable
```
Usually task-level ordering is enough: `useTask(fn, { after: input.task })`.
→ recipes **U11** (resize→align), **B4** (render activity).

## Render modes

- **always** (default): renders while any task auto-invalidates.
- **on-demand**: `invalidate()` on changes; controls `onchange={invalidate}`; passive tasks
  `{ autoInvalidate: false }`. → recipe **B4**.
- **custom rendering**:
  ```ts
  $effect(() => {
    const last = autoRender.current
    autoRender.set(false)
    return () => autoRender.set(last)
  })
  useTask((delta) => composer.render(delta), { stage: renderStage })
  ```
  → recipes **R3–R6**, **R10**.

## useLoader

```ts
const { load } = useLoader(RGBELoader, {
  extend(loader) { loader.setPath('/hdr/') },   // configure once
  // args: [renderer]                         // ctor args if needed
})
const one = load('env.hdr', { transform(t) { t.mapping = EquirectangularReflectionMapping; return t } })
const many = load({ a: 'a.hdr', b: 'b.hdr' }, { transform })   // → promise of record
```
Prefer extras wrappers `useTexture` / `useGltf` / `useDraco`. Results are promise-stores.

## Utilities

```ts
isInstanceOf(child, 'Mesh')                  // 'Object3D', 'MeshStandardMaterial', 'Material', …
const parent = useParent()                   // store: isInstanceOf($parent, 'Object3D')
observe(() => [a, b], ([a, b]) => { … })      // observation outside $effect
const { remember } = useCache()
const data = asyncWritable(remember(() => fetch(url).then(r => r.json()), ['key']))
```

## injectPlugin — add props to every `<T>`

```ts
injectPlugin<{ lookAt?: [number, number, number] }>('lookAt', (args) => {
  if (!isInstanceOf(args.ref, 'Object3D') || !args.props.lookAt) return
  useTask(() => {
    if (args.props.lookAt) args.ref.lookAt(...args.props.lookAt)
  }, { autoInvalidate: false })
  return { pluginProps: ['lookAt'] }
})
```
```svelte
<T.Group lookAt={[x, y, z]}>…</T.Group>
```
Call the injector once in a component inside Canvas. → recipe **B6**.
(Do not assume `lookAt` exists by default — use `oncreate={(r) => r.lookAt(...)}` or this plugin.)

## WebGPU

```ts
import { Canvas, T, useTask, useThrelte } from '@threlte/core/webgpu'
import { OrbitControls, Grid, Float, Environment } from '@threlte/extras/webgpu'
import { Mesh, MeshStandardMaterial, BundleGroup } from 'three/webgpu'
import { Fn, If, uniform, positionLocal, output, vec4 } from 'three/tsl'
```
Node materials: `<T.MeshPhysicalNodeMaterial outputNode={fn()} castShadowNode={fn()} />`.
`BundleGroup` batches thousands of static-transform meshes. → recipe **R8**.