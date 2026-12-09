# @threlte/studio — Visual Scene Editor

**Threlte Studio** is a spatial programming toolset. Consists of two parts: GUI for scene inspection and editing + Vite plugin for real-time change synchronization with code. Supports extension via custom extensions.

## Installation

```bash
npm install @threlte/studio
```

---

## Quick Start

Wrap the entire scene in the [`<Studio>`](#studio) component:

```svelte
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { Studio } from '@threlte/studio'
  import Scene from './Scene.svelte'
</script>

<Canvas>
  <Studio>
    <Scene />
  </Studio>
</Canvas>
```

For auto-sync add the Threlte Studio Vite plugin **before all other plugins** in config:

```js title=vite.config.js
import { sveltekit } from '@sveltejs/kit/vite'
import { threlteStudio } from '@threlte/studio/vite'

export default {
  plugins: [threlteStudio(), sveltekit()]
}
```

---

## `<Studio>` — component

Props:

| Prop         | Type                | Default     | Description                                                                                                                        |
| ------------ | ------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `extensions` | `SvelteComponent[]` | —           | Array of extension components                                                                                                      |
| `transient`  | `boolean`           | `false`     |                                                                                                                                    |
| `namespace`  | `string`            | `'default'` | Namespace for persistent Studio state (editor camera position, workspace). Useful when running multiple Threlte apps on one origin |

---

## Tips and Tricks

### Hiding from hierarchy tree

```svelte
<T.Mesh userData={{ hideInTree: true }} />
```

### Disabling selection

Objects are selectable by default. To prevent:

```svelte
<T.Mesh userData={{ selectable: false }} />
```

---

## Static State — static scene state

Extend the `StaticState` class to create a class with scene configuration or other **static values** (that don't change in production). Properties are automatically integrated into Studio UI for manipulation and visualization; changes are automatically reflected in the scene and **written to disk**.

> ℹ️ Available for classes defined in `*.svelte`, `*.svelte.ts` and `*.svelte.js` files.

```ts
class SceneConfig extends StaticState {
  /**
   * @min 0
   * @max 10
   * @step 0.1
   */
  directionalLightIntensity = $state(3.1)
  color = $state('#fe3d00')
  showBox = $state(true)
}
```

### Example: configuring gap between objects

```svelte title="Scene.svelte"
<script>
  import { StaticState } from '@threlte/studio'
  import Icosahedron from './Icosahedron.svelte'
  import Sphere from './Sphere.svelte'
  import Box from './Box.svelte'

  class SceneConfig extends StaticState {
    /**
     * @min 1.5
     * @max 5
     */
    gap = $state(2)
  }

  const sceneConfig = new SceneConfig()
</script>

<Icosahedron position={[-sceneConfig.gap, 0, 0]} />
<Sphere position={[0, 0, 0]} />
<Box position={[sceneConfig.gap, 0, 0]} />
```

JSDoc tags (`@min`, `@max`, `@step`) configure the UI (e.g. slider). Properties **must** use `$state` for reactivity. Changes in Studio UI are reflected in the scene and saved to disk automatically.

---

## Authoring Extensions — creating extensions

**All** Studio functionality is provided by Studio Extensions. You can add your own: toolbar items, custom panels, access to the scene, state of other extensions and their actions.

> ⚠️ Although technically possible to extend Studio from anywhere, **strongly recommended** to follow the extensions pattern — this allows easily removing Studio (along with all extensions) from production.

### Directory structure

```plaintext
extensions/
  my-extension/
    MyExtension.svelte
    (types.ts)        # optional: state and actions types
    (useMyExtension.ts) # optional: hook — public API
```

### Types (optional)

```ts title="types.ts"
export const extensionScope = 'my-extension'

export type ExtensionState = {
  enabled: boolean
  count: number
}

export type ExtensionActions = {
  setEnabled: (enabled: boolean) => void
  toggleEnabled: () => void
  increment: () => void
  decrement: () => void
}
```

### Extension Svelte file

Full access to the Threlte application. **`<slot />` element is required** for scene rendering:

```svelte title="MyExtension.svelte"
<script lang="ts">
  import { useStudio, ToolbarItem, HorizontalButtonGroup, ToolbarButton } from '@threlte/studio/extend'
  import { extensionScope, type ExtensionState, type ExtensionActions } from './types'

  const { createExtension } = useStudio()

  const extension = createExtension<ExtensionState, ExtensionActions>({
    scope: extensionScope, // unique string — identifies state and actions
    state({ persist }) {   // initial state; persist() — auto-save between sessions
      return {
        enabled: persist(true),
        count: persist(0)
      }
    },
    actions: {             // functions for mutating state
      toggleEnabled({ state }) { state.enabled = !state.enabled },
      setEnabled({ state }, enabled) { state.enabled = enabled },
      increment({ state }) { state.count++ },
      decrement({ state }) { state.count-- }
    },
    keyMap({ shift }) {    // hotkeys (modifiers: shift, alt, ctrl, meta)
      return {
        increment: shift('+'),
        decrement: shift('-')
      }
    }
  })
</script>

<!-- Extension UI -->
<ToolbarItem position="left">
  <HorizontalButtonGroup>
    <ToolbarButton label="Decrement" icon="mdiMinus" on:click={extension.decrement} tooltip="Decrement (-)" />
    <ToolbarButton label="Increment" icon="mdiPlus" on:click={extension.increment} tooltip="Increment (+)" />
  </HorizontalButtonGroup>
</ToolbarItem>

<slot />
```

### Extension hook (optional) — public API

The only recommended way to interact with the extension from outside:

```ts title="useMyExtension.ts"
import { useStudio } from '@threlte/studio/extend'
import { extensionScope, type ExtensionState, type ExtensionActions } from './types'
// ... hook implementation for accessing extension state/actions
```

---

## Extensions API (hooks)

Imported from `'@threlte/studio/extensions'`.

### `useObjectSelection` — object selection

```ts
const selection = useObjectSelection()

selection.selectObjects([object])        // select object
selection.selectObjects([obj1, obj2])    // select multiple
selection.clearSelection()               // clear selection
selection.addToSelection(object)         // add to selection
selection.removeFromSelection(object)    // remove from selection
selection.toggleSelection([object])      // toggle (one or multiple)
console.log(selection.selectedObjects)   // [object1, object2] — current selection
```

### `useStudioObjectsRegistry` — studio objects registry

```ts
const registry = useStudioObjectsRegistry()

console.log(registry.objects)                    // all registered studio objects
registry.addObject(object)                       // add
registry.removeObject(object)                    // remove
console.log(registry.isOrIsChildOfStudioObject(object)) // true | false

// Creating studio object reference:
const studioObject = registry.studioObjectRef()
// then in markup: <T.Mesh bind:ref={studioObject.ref} />
```

### `useSpace` — workspace (local/world)

```ts
const space = useSpace()

space.toggleSpace()          // toggle
space.setSpace('local')      // local
space.setSpace('world')      // world
console.log(space.space)     // 'world'
```

### `useTransactions` — transactions (undo/redo, writing to code)

```ts
const transactions = useTransactions()

// Building a transaction:
const transaction = transactions.buildTransaction({
  object: mesh,
  propertyPath: 'material.color',
  value: 'red',
  createHistoryRecord: true,
  sync: true
})

// Committing a set of changes to the transaction queue:
transactions.commit([
  transaction,
  {
    object: mesh,
    write: (object, value) => { object.position.set(value[0], value[1], value[2]) },
    read(root) { return root.position.toArray() },
    value: [1, 2, 3],
    createHistoryRecord: true
  }
])

transactions.undo()   // undo last
transactions.redo()   // redo

// Event subscriptions (return unsubscribe function):
transactions.onTransaction(() => {}) // commit/undo/redo
transactions.onCommit(() => {})
transactions.onUndo(() => {})
transactions.onRedo(() => {})

transactions.openInEditor(mesh)          // open editor for object
transactions.openSelectedInEditor()      // for selected one
console.log(transactions.vitePluginEnabled) // whether Vite plugin is active (true)
```

### `useSnapping` — grid snapping

```ts
const snapping = useSnapping()

snapping.setEnabled(true)   // enable
snapping.toggleEnabled()    // toggle
snapping.setTranslate(10)   // translation snap step
snapping.setRotate(15)      // rotation snap step
snapping.setScale(0.1)      // scale snap step

console.log(snapping.enabled, snapping.translate, snapping.rotate, snapping.scale)
```

### `useTransformControls` — transform controls

```ts
const tc = useTransformControls()

tc.enable()            // enable
tc.disable()           // disable
tc.toggle()            // toggle
tc.setMode('translate') // 'translate' | 'rotate' | 'scale'
tc.translate()         // translation mode
tc.rotate()            // rotation mode
tc.scale()             // scale mode

console.log(tc.inUse)  // whether controls are in use
console.log(tc.mode)   // current mode
```

---

## Common Mistakes

1. **Vite plugin not first** — `threlteStudio()` must be placed **before** all other plugins in the `plugins` array.
2. **No `<slot />` in extension** — scene won't render; slot is required.
3. **Static State without `$state`** — properties must be reactive (`$state`), otherwise changes won't reflect in the scene.
4. **Studio in production** — use the extensions pattern to easily remove Studio from the production build.