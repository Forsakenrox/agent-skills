# @threlte/core — Framework Core

The `@threlte/core` package is the main Threlte package. It provides `<Canvas>`, `<T>` and hooks for interacting with Threlte state.

## Installation

```bash
npm install @threlte/core three @types/three
```

---

## `<Canvas>`

The root component of any Threlte scene. Creates a `THREE.WebGLRenderer` (or WebGPU renderer) and provides context for all child components. **All other components and hooks must be children of `<Canvas>`.**

### Props

| Prop                     | Type                                            | Default                   | Description                                                                      |
| ------------------------ | ----------------------------------------------- | ------------------------- | -------------------------------------------------------------------------------- |
| `dpr`                    | `number \| [min: number, max: number]`          | `window.devicePixelRatio` | Number sets pixel ratio explicitly; tuple `[min, max]` clamps `devicePixelRatio` |
| `toneMapping`            | `THREE.ToneMapping`                             | `THREE.AgXToneMapping`    | `renderer.toneMapping`                                                           |
| `colorSpace`             | `THREE.ColorSpace`                              | `'srgb'`                  | Color space                                                                      |
| `colorManagementEnabled` | `boolean`                                       | `true`                    | Enable color management                                                          |
| `renderMode`             | `'always' \| 'on-demand' \| 'manual'`           | `'on-demand'`             | Render mode                                                                      |
| `autoRender`             | `boolean`                                       | `true`                    | Automatic render every frame. `false` — for custom render pipelines              |
| `shadows`                | `boolean \| THREE.ShadowMapType`                | `THREE.PCFSoftShadowMap`  | Shadows                                                                          |
| `createRenderer`         | `(canvas: HTMLCanvasElement) => THREE.Renderer` | —                         | Custom renderer (e.g. for stencil buffer or WebGPU)                              |

### Size

By default `<canvas>` takes 100% of the parent's width and height and reacts to its size changes. The size is set via the parent element's layout:

```svelte
<div style="width: 300px; height: 300px;">
  <Canvas>
    <Scene />
  </Canvas>
</div>
```

Uses `offsetWidth` and `offsetHeight` of the parent.

### DOM reference

The `<Canvas>` context contains a `dom` element — the DOM element into which the view is rendered (usually a wrapper around the `canvas` element).

### Example

```svelte
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import Scene from './Scene.svelte'
</script>

<Canvas>
  <Scene />
</Canvas>
```

---

## `<T>` — component

The main building block of Threlte. Allows using **any Three.js export** as a Svelte component: creates class instances, adds them to the scene graph, attaches them to parent properties and registers event handlers.

### Two ways to use it

```svelte
<script>
  import { T } from '@threlte/core'
</script>

<!-- 1. Dot notation: any class from 'three' -->
<T.Mesh>
  <T.BoxGeometry />
  <T.MeshBasicMaterial color="red" />
</T.Mesh>

<!-- 2. Prop `is`: any value (class, instance, etc.) -->
<script lang="ts">
  import { Mesh } from 'three'
</script>
<T is={Mesh} />
```

Both approaches are **equivalent**. The `is` prop allows using classes not from `'three'`:

```svelte
<script>
  import { T } from '@threlte/core'
  import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
</script>

<T is={OrbitControls} />
```

### What happens under the hood (prop `is`)

- **Class** (e.g. `THREE.Mesh`) → an instance is created (`ref`).
- **Class instance or any other value** → used as-is.

Behavior depends on the value:
- Value inherits from `THREE.Object3D` → added to the scene graph.
- Value is disposable → disposed on unmount or when `args` changes.
- Has `addEventListener` → [events](#events) are available.
- Inherits from `THREE.Camera` → camera props (`makeDefault`, `manual`) are available.

### Extending the component catalog

```svelte
<script>
  import { T, extend } from '@threlte/core'
  import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

  extend({ OrbitControls })
</script>

<T.OrbitControls />
```

Types for the extended catalog — via `Threlte.UserCatalogue` in `src/app.d.ts`:

```ts
import type { UserCatalogue } from '@threlte/core'

declare global {
  namespace Threlte {
    interface UserCatalogue {
      CustomMesh: typeof CustomMesh
    }
  }
}

export {}
```

### `<T>` component props

#### Fixed props

| Prop          | Description                                                                      |
| ------------- | -------------------------------------------------------------------------------- |
| `is`          | Class, instance or any value for creating/using an object                        |
| `args`        | Constructor arguments array. Changing `args` recreates the instance — avoid this |
| `attach`      | Attachment to a parent property (see below)                                      |
| `manual`      | For cameras: disable automatic projection matrix recalculation on resize         |
| `makeDefault` | For cameras: make it the default render camera (**common mistake — forget!**)    |
| `dispose`     | Control object disposal                                                          |

#### Arbitrary props

Any property of the underlying Three.js object is available as a reactive prop:

```svelte
<T.Mesh position={[0, 1, 0]}>
  <T.BoxGeometry />
  <T.MeshBasicMaterial color="red" />
</T.Mesh>
```

**Pierced props** (dot notation) — update only the specified nested path:

```svelte
<!-- Updates only the y coordinate -->
<T.Mesh position.y={1}>
  <T.BoxGeometry />
</T.Mesh>
```

⚠️ **The inferred prop type must be constant** — the prop type must not change during the component's lifetime.

### attach

Automatically: all materials get `attach="material"`, geometries get `attach="geometry"`. Explicit specification is not required, but possible:

```svelte
<T.Mesh>
  <T.MeshBasicMaterial attach="material" />
  <T.BoxGeometry attach="geometry" />
</T.Mesh>
```

Nested paths via dot notation:

```svelte
<T.DirectionalLight>
  <T.OrthographicCamera
    args={[-1, 1, 1, -1, 0.1, 100]}
    attach="shadow.camera"
  />
</T.DirectionalLight>
```

Attach function (receives `{ ref, parent, parentObject3D }`, may return cleanup):

```svelte
<T.OrthographicCamera
  args={[-1, 1, 1, -1, 0.1, 100]}
  attach={({ ref, parent }) => {
    parent.shadow.camera = ref
    return () => {
      parent.shadow.camera = null
    }
  }}
/>
```

Also: `attach={otherObject3D}` — portal to a specific object; `attach={false}` — disable attachment.

### Events

#### Object events

Event handler on the component → handler on the Three.js instance:

```svelte
<T is={OrbitControls} onchange={(e) => console.log('change:', e)} />
```

#### Create event

`oncreate` is called when the instance is created. Argument — reference to the object; may return a cleanup function:

```svelte
<T.PerspectiveCamera
  oncreate={(ref) => {
    ref.lookAt(0, 0, 0)
    return () => { /* cleanup on unmount or recreation */ }
  }}
/>
```

#### Interaction events

By default `<T>` has **no** click/pointer/wheel events. Enable the [`interactivity`](extras-api.md#interactivity-plugin) plugin from `@threlte/extras`.

### Snippet props and bindings

Object reference is available as snippet prop `ref` and binding `bind:ref`:

```svelte
<T.PerspectiveCamera>
  {#snippet children({ ref: camera })}
    <T is={OrbitControls} args={[camera, renderer.domElement]} />
  {/snippet}
</T.PerspectiveCamera>

<!-- or -->
<script lang="ts">
  let camera = $state<THREE.PerspectiveCamera>()
</script>
<T.PerspectiveCamera bind:ref={camera} />
```

### Custom prop types (for plugins)

```ts
// src/app.d.ts
declare global {
  namespace Threlte {
    interface UserProps {
      myProp?: string
    }
  }
}

export {}
```

---

## `useThrelte`

Hook for consuming the main Threlte context (`ThrelteContext`), scoped to the root `<Canvas>`. Only inside child components of `<Canvas>`.

```ts
const {
  dom,                      // HTMLElement
  size,                     // Readable<DOMRect>
  canvas,                   // HTMLCanvasElement
  camera,                   // CurrentWritable<Camera>
  scene,                    // Scene
  dpr,                      // CurrentWritable<number>
  renderer,                 // WebGLRenderer
  renderMode,               // CurrentWritable<'always' | 'on-demand' | 'manual'>
  autoRender,               // CurrentWritable<boolean>
  invalidate,               // () => void
  advance,                  // () => void
  scheduler,                // Scheduler
  mainStage,                // Stage
  renderStage,              // Stage
  autoRenderTask,           // Task
  shouldRender,             // () => boolean
  colorManagementEnabled,   // CurrentReadable<boolean>
  colorSpace,               // CurrentWritable<ColorSpace>
  toneMapping,              // CurrentWritable<ToneMapping>
  shadows                   // CurrentWritable<boolean | ShadowMapType>
} = useThrelte()
```

### invalidate / advance

With `renderMode="on-demand"` — invalidate the frame manually after changes:

```ts
const { invalidate } = useThrelte()
invalidate()
```

With `renderMode="manual"` — rendering is triggered only via `advance()`:

```ts
const { advance } = useThrelte()
advance()
```

### Updating render properties

```ts
const { toneMapping } = useThrelte()
toneMapping.set(THREE.LinearToneMapping)
```

---

## `useStage` and `useTask` — Task Scheduling System

### Concept

- **Stage** — a group of tasks executed in a specific order.
- **Task** — a function executed every frame (or according to the stage schedule).

### useStage

Creates a stage (if it doesn't exist) or returns an existing one:

```ts
const { renderStage } = useThrelte()

// All tasks of this stage run after renderStage tasks
const afterRenderStage = useStage('after-render', {
  after: renderStage
})
```

The `before` option — the stage runs before the specified one. The `callback(delta, runTasks)` callback allows manual task execution control (conditionally or multiple times per frame):

```ts
const conditionalStage = useStage('after-render', {
  after: renderStage,
  callback: (delta, runTasks) => {
    if (condition) {
      runTasks() // can pass a number — will be used as delta
    }
  }
})
```

`useStage` never removes a stage. Removal is done via `removeStage` on the scheduler from `useThrelte`.

### useTask

Creates a task executed every frame:

```ts
// Anonymous task in mainStage (default)
const { task, started } = useTask((delta) => {
  // runs every frame; delta — time since last frame
})
```

Returns: `started` (Readable<boolean>), `task`.

**Keyed task** — first argument is a string/symbol for key-based reference:

```ts
const { task, started } = useTask('some-task', (delta) => {})
```

**Task in a stage:**

```ts
useTask((delta) => {}, { stage: afterRenderStage })
```

### Task dependencies (`before` / `after`)

Control execution order within a stage. Can be a task, key or array. Tasks must be in the same stage. When passing **by reference** the task automatically enters the dependency's stage; when passing **a key** — the stage must be specified explicitly (unless it's `mainStage`). Dependencies can be declared before creating the task itself (by key).

### useTask options

| Option           | Description                                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------------------- |
| `stage`          | Stage for the task (value or key)                                                                           |
| `running`        | Run-state auto-start. `{ running: () => myFlag }` — start/stop via rune variable change                     |
| `autoInvalidate` | Default `true` — task automatically invalidates the frame. `false` — invalidate manually via `invalidate()` |

```ts
// Controlling execution
let running = $state(false)
useTask((delta) => {}, { running: () => running })
running = true  // start
running = false // stop

// Manual invalidation
const { invalidate } = useThrelte()
useTask(
  (delta) => {
    if (someCondition) invalidate()
  },
  { autoInvalidate: false }
)
```

### Updating objects every frame

```svelte
<script lang="ts">
  import { T, useTask } from '@threlte/core'
  import type { Mesh } from 'three'

  let mesh = $state.raw<Mesh>()

  useTask((delta) => {
    if (!mesh) return
    mesh.rotation.y += delta * 0.5
  })
</script>

<T.Mesh bind:ref={mesh}>
  <T.BoxGeometry />
</T.Mesh>
```

### Custom render pipeline

Add a task to `renderStage` and disable auto-render:

```svelte
<script>
  import { useTask, useThrelte } from '@threlte/core'

  const { renderStage, autoRender } = useThrelte()

  $effect(() => {
    let before = autoRender.current
    autoRender.set(false)
    return () => autoRender.set(before)
  })

  useTask(
    (delta) => { /* render scene manually */ },
    { stage: renderStage, autoInvalidate: false }
  )
</script>
```

Or disable auto-render on `<Canvas autoRender={false} />`.

### Postprocessing (example with `postprocessing`)

1. `<Renderer>` component: create `EffectComposer`, configure passes for `$camera` and `$size`, disable `autoRender`, add task to `renderStage` with `autoInvalidate: false`:

```svelte
<script>
  import { useThrelte, useTask } from '@threlte/core'
  import { EffectComposer, EffectPass, RenderPass, SMAAEffect, SMAAPreset, BloomEffect, KernelSize } from 'postprocessing'

  const { scene, renderer, camera, size, renderStage, autoRender } = useThrelte()
  const composer = new EffectComposer(renderer)

  $effect(() => {
    composer.removeAllPasses()
    composer.addPass(new RenderPass(scene, $camera))
    composer.addPass(new EffectPass($camera, new BloomEffect({ intensity: 1, luminanceThreshold: 0.15 })))
    composer.addPass(new EffectPass($camera, new SMAAEffect({ preset: SMAAPreset.LOW })))
  })

  $effect(() => {
    composer.setSize($size.width, $size.height)
  })

  $effect(() => {
    let before = autoRender.current
    autoRender.set(false)
    return () => autoRender.set(before)
  })

  useTask((delta) => composer.render(delta), { stage: renderStage, autoInvalidate: false })
</script>
```

2. In SvelteKit add `ssr: { noExternal: ['postprocessing'] }` to `vite.config.js`.

---

## `useLoader`

Loading data with any Three.js loader class with **app-wide caching**. Repeated calls with the same arguments return the same result (same reference). Supports async (`loadAsync`) and sync/callback loaders; uses async by default.

### Instantiating a loader

The loader must be created **at the top level of the component** (depends on app-wide cache):

```svelte
<script>
  import { useLoader } from '@threlte/core'
  import { TextureLoader } from 'three'

  const loader = useLoader(TextureLoader)
</script>
```

Extending a loader (e.g. DRACO for GLTFLoader, custom headers):

```ts
const loader = useLoader(CustomTextureLoader, {
  extend: (loader) => { /* ... */ }
})
```

Constructor arguments — via `args`:

```ts
const loader = useLoader(SplatLoader, { args: [renderer] })
// equivalent to new SplatLoader(renderer)
```

### Loading an asset

```svelte
<script>
  const texture = useLoader(TextureLoader).load('path/to/texture.png')

  // Outside top level — via the load method:
  const { load } = useLoader(TextureLoader)
  const onSomeEvent = () => {
    const texture = load('path/to/texture.png')
  }
</script>
```

Returns **`AsyncWritable`** — a custom Threlte store (initial value `undefined`, updated after loading). Supports `then`/`catch` and `{#await}`:

```svelte
{#await load('path/to/texture.png') then map}
  <T.MeshStandardMaterial {map} />
{/await}
```

### Loading multiple assets

Array of paths → array of results; object (map) → map of results. The store updates when **all** assets are loaded:

```ts
const textures = load(['texture1.png', 'texture2.png']) // [$textures] => [Texture, Texture]
const byName = load({ texture1: 'texture1.png' })       // { texture1: Texture }
```

### Result transformation

Second argument of `load` — `{ transform: (result) => transformed }`. The transformed result is also cached. The return type of `transform` determines the return type of `load`.

---

## `useThrelteUserContext`

Store, scoped to the root `<Canvas>`, for storing arbitrary data between components (great for reusable components and inter-component communication). Contains `UserContextEntries` in namespaces.

```svelte
<script>
  import { useThrelteUserContext } from '@threlte/core'

  // Entire store:
  const userCtx = useThrelteUserContext()
  console.log($userCtx) // -> { 'some-context': { foo: 'bar' } }

  // Specific namespace (derived store):
  const ctx = useThrelteUserContext('some-context')
</script>
```

Setting a value — passing a getter as the second argument:

```ts
const getCtx = () => ({ foo: 'bar' })
const ctx = useThrelteUserContext('some-context', getCtx)
```

Re-setting to the same namespace is ignored unless the `existing` option is specified: `'skip'` (default) | `'merge'` (shallow-merge) | `'replace'`.

---

## Plugins: `injectPlugin`

Adds a plugin to all child `<T>` components of the calling component — plugins can be scoped to part of the scene graph. Works only inside `<Canvas>`. Repeated call with the same name overrides the namespace further down the tree.

```ts
import { injectPlugin } from '@threlte/core'

injectPlugin('plugin-name', (args) => {
  // args is reactive: ref, makeDefault, args, attach, manual, dispose and all <T> props
  $effect(() => console.log(args.ref))
  onMount(() => console.log('mounted'))

  return {
    // Reserved plugin props — <T> doesn't act on them
    pluginProps: ['plugin-prop-a', 'plugin-prop-b']
  }
})
```

---

## Utilities

### `watch`

Watches one/multiple stores, calls callback on change (immediately with current value). Call during component initialization. Callback may return a cleanup function:

```ts
const store = writable(0)
watch(store, (value) => {
  console.log(value) // 0
  return () => console.log('cleanup')
})

// Multiple stores
watch([store1, store2], ([v1, v2]) => {})
```

### `observe` / `observe.pre`

Runes analog of `watch`: watches reactive values and stores; callback is called **in the next microtask** (not synchronously), inside `$effect` (`$effect.pre` for `.pre`).

```ts
let count = $state(0)
const iteration = writable(0)

observe(() => [count, iteration], ([c, i]) => {
  // called only when count or iteration changes
})
```

### `asyncWritable`

Writable store initialized with a promise; implements `then`/`catch`, works with `{#await}`. Error is logged to console and available via `store.error` (also a store). This is the return type of `load` from [`useLoader`](#useloader).

```ts
const store = asyncWritable(asyncOperation())
// {#await store then data} ... {/await}
// store.error — store with error
```

### `currentWritable`

Writable store with a `.current` property, updated synchronously. For non-reactive contexts (loops, every frame) instead of expensive `get(store)`:

```ts
const store = currentWritable(0)
useTask(() => console.log(store.current)) // 0
```

### `isInstanceOf`

Check for a THREE class instance via the `isFoo` property — type guard, faster and more reliable than `instanceof`:

```ts
if (isInstanceOf(obj, 'Object3D')) {
  obj.position.x = 5
}
```

---

## WebGPU

The `'@threlte/core/webgpu'` export mirrors the regular library, but: default renderer is `WebGPURenderer`, internally awaits `renderer.init()`, `<T>` points to `three/webgpu` (node materials work out of the box). `useThrelte` types are updated for `WebGPURenderer`.

```svelte
<script>
  import { Canvas } from '@threlte/core/webgpu'
</script>

<Canvas>
  <Scene />
</Canvas>
```

```svelte
<!-- Scene.svelte -->
<script>
  import { T } from '@threlte/core/webgpu'
</script>

<T.Mesh>
  <T.BoxGeometry />
  <T.MeshPhysicalNodeMaterial />
</T.Mesh>
```

### Custom renderer (e.g. forceWebGL)

```svelte
<Canvas
  createRenderer={(canvas) => {
    return new WebGPURenderer({ canvas, antialias: true, forceWebGL: false })
  }}
>
  <Scene />
</Canvas>
```

### Vite

WebGPU uses top-level async. Add to config:

```js
optimizeDeps: { esbuildOptions: { target: 'esnext' } },
build: { target: 'esnext' }
```

### Extras for WebGPU

If `<Canvas>` is from `@threlte/core/webgpu` — import extras from `'@threlte/extras/webgpu'`. Most components are renderer-agnostic; some are rewritten in TSL, the rest throw an error until migrated.

---

## Common Mistakes

1. **Forgot `makeDefault` on camera** → scene renders through Threlte's default camera, not yours.
2. **Hooks outside `<Canvas>`** → `useThrelte`, `injectPlugin` and context hooks work only inside `<Canvas>`.
3. **Changing `args`** → recreates the Three.js object instance; avoid in hot-path.
4. **Loader not at component top level** → `useLoader` must be called at top level (app-wide cache).
5. **Prop type changes** → inferred prop type of `<T>` must remain constant for the component's lifetime.
6. **Lowercase tags for Three.js objects** (`<mesh>`, `<ambientLight>`, `<directionalLight>`) → Svelte treats any lowercase tag as a native HTML element, NOT a Three.js instance. Props like `attach="shadow.camera"` or pierced props will fail at runtime with errors like `"Cannot resolve property path ... is undefined"`. Always use `<T.Mesh>`, `<T.AmbientLight>` etc., or register custom classes via `extend()`.