# @threlte/theatre — Animation with Theatre.js

[Theatre.js](https://www.theatrejs.com/) integration — an animation library with professional motion-design tooling. Allows creating animations from cinematic 3D scenes to UI interactions, editing them in a browser-based GUI (Studio).

## Installation

```bash
npm install @threlte/theatre @theatre/core @theatre/studio
```

---

## Workflow

1. **Create** — create the scene as usual: `<Project>` and one or more `<Sheet>` inside `<Canvas>`.
2. **Identify** — mark elements and props for editing in Studio: wrap them in `<SheetObject>` and use slot components `<Sync>`, `<Declare>` or `<Transform>` for added editable props.
3. **Edit** — edit props and animations in `<Studio>` (browser); config state auto-saves to local storage.
4. **Export** — export the updated state as a JSON file (select project in studio → export, top right corner).
5. **Import** — connect `state.json` via the `config` prop of your `<Project>`.

---

## Quick Start: `<Theatre>`

Shortcut wrapper: provides default `<Project>` and `<Sheet>` and enables `<Studio>`. Disable studio: `<Theatre studio={false} />`.

```svelte
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { Theatre } from '@threlte/theatre'
  import Scene from './Scene.svelte'
</script>

<Canvas>
  <Theatre>
    <Scene />
  </Theatre>
</Canvas>
```

Props: `studio` (`{ enabled?: boolean, hide?: boolean }`, default `{}`), `config` (`IProjectConfig`).

### Example with `<SheetObject>` and `<Transform>`

```svelte
<script lang="ts">
  import { Canvas, T } from '@threlte/core'
  import { SheetObject, Theatre } from '@threlte/theatre'
</script>

<Canvas>
  <Theatre>
    <SheetObject key="Camera">
      {#snippet children({ Transform })}
        <Transform>
          <T.PerspectiveCamera makeDefault position={[5, 10, 3]} />
        </Transform>
      {/snippet}
    </SheetObject>

    <SheetObject key="Cube">
      {#snippet children({ Transform })}
        <Transform>
          <T.Mesh position.y={0.5}>
            <T.BoxGeometry />
            <T.MeshBasicMaterial color="hotpink" />
          </T.Mesh>
        </Transform>
      {/snippet}
    </SheetObject>

    <T.GridHelper />
  </Theatre>
</Canvas>
```

💡 `<Transform>` — shortcut: adds `position`, `scale`, `rotation` immediately and mounts convenient `<TransformControls>` when selecting the corresponding Sheet Object in studio.

---

## `<Project>`

Organizes Theatre.js work: projects group animation `<Sheet>`s. Usually one project is enough for the entire application (though multiple are possible). Provides injection of config state exported from Studio via prop `config`.

Props: `name` (`string`, default `'default'`), `config` (`IProjectConfig`). Bindings: `project` (`IProject`), `isReady` (`boolean`).

```svelte
<Project name="Project A">
  <Sheet name="Sheet A">
    <SheetObject key="ObjectA" />
  </Sheet>
</Project>
```

### Loading saved state

Project state edited in Studio is saved to browser local storage and exported as JSON:

```svelte
<script>
  import { Project, Sheet, SheetObject } from '@threlte/theatre'
  import state from './state.json'
</script>

<Project config={{ state }} name="Project A">
  <Sheet name="Sheet A" autoplay>
    <SheetObject key="ObjectA" />
  </Sheet>
</Project>
```

---

## `<Sheet>`

Contains one or more Theatre.js objects and optionally `<Sequence>` for animation control. Animated objects are configured in Studio.

Props: `name` (`string`, default `'default'`), `instance` (`string | undefined`). Bindings: `project` (`IProject`), `sheet` (`ISheet`).

If a sheet with that name already exists — the existing one will be used, not a new one created:

```svelte
<Project>
  <Sheet name="Sheet A"><SheetObject key="ObjectA" /></Sheet>
  <Sheet name="Sheet B"><SheetObject key="ObjectB" /></Sheet>
  <!-- WON'T create new — will reference "Sheet A" -->
  <Sheet name="Sheet A"><SheetObject key="ObjectC" /></Sheet>
</Project>
```

---

## `<Sequence>` — animation timeline

Core of the Theatre.js animation system: represents a timeline and playback control API. Placed inside `<Sheet>`. **One sequence per sheet** (support for multiple is expected in future versions).

### Props

| Prop             | Type                                                                   | Default       | Description                               |
| ---------------- | ---------------------------------------------------------------------- | ------------- | ----------------------------------------- |
| `rate`           | `number`                                                               | `1`           | Playback speed                            |
| `range`          | `[number, number] \| undefined`                                        | `[0, length]` | Which animation fragment to play          |
| `iterationCount` | `number`                                                               | `1`           | How many times to play (Infinity — loop)  |
| `direction`      | `'normal' \| 'reverse' \| 'alternate' \| 'alternateReverse'`           | `'normal'`    | Playback direction                        |
| `autoplay`       | `boolean`                                                              | `false`       | Auto-start on mount (Threlte)             |
| `delay`          | `number`                                                               | `0`           | Delay before auto-start, ms (Threlte)     |
| `autoreset`      | `'always' \| 'onMount' \| 'onDestroy' \| undefined`                    | `undefined`   | Reset playhead on mount/unmount (Threlte) |
| `autopause`      | `boolean`                                                              | `false`       | Pause on unmount (Threlte)                |
| `audio`          | `{ source: AudioBuffer; audioContext: AudioContext; destinationNode }` | `{}`          | Sync audio track with sequence            |

Bindings: `position`, `play(opts?)`, `pause()`, `sequence` (`ISequence`), `sheet` (`ISheet`).

### Lifecycle

Threlte provides lifecycle props (`autoplay`, `autoreset`, `autopause`) to link playback with the Svelte component lifecycle. Internal Theatre.js sheets are **persistent** even when `<Sheet>` unmounts — therefore sequence is not reset automatically, and `autoreset` option must be set explicitly.

### Snippet prop

```svelte
<Sheet>
  <Sequence>
    {#snippet children({ play })}
      <SheetObject key="Cube">
        {#snippet children({ Transform })}
          <Transform>
            <T.Mesh onclick={play}>
              <T.BoxGeometry />
              <T.MeshStandardMaterial />
            </T.Mesh>
          </Transform>
        {/snippet}
      </SheetObject>
    {/snippet}
  </Sequence>
</Sheet>
```

---

## `<Studio>` (theatre)

Enables the Theatre.js studio interface in the browser. **Intended for development** — `@theatre/studio` is not optimized for production and should not end up in the production bundle:

```svelte
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { Studio } from '@threlte/theatre'
  import Scene from './Scene.svelte'
  import { dev } from '$app/environment' // SvelteKit
</script>

<Studio enabled={dev} />

<Canvas>
  <Scene />
</Canvas>
```

Props: `enabled` (`boolean`, default `true`). Export state: select project in outline panel (top left) → export in details panel (top right). State auto-saves to local storage.

---

## `<SheetObject>` — editable object

Allows "pooling" properties of a **logical entity** (from a single material to an entire scene) and making them editable/animatable in Studio. Great choice for reusable Threlte components that need studio editing.

Props: `key` (`string`, **required**), `props` (manual declaration — `UnknownShorthandCompoundProps`), `detach` (`boolean`, default `false`).

### Auto Props

- [`<Sync>`](#sync) — automatically detects and syncs parent component props.
- [`<Transform>`](#transform) — creates position/rotation/scale props and adds transform controls.

### Manual Props

Full control via declaration: prop `props` on `<SheetObject>` or slot component [`<Declare>`](#declare):

```svelte
<SheetObject props={{ x: 0 }}>
  {#snippet children({ values })}
    <T.Mesh position.x={values.x} />
  {/snippet}
</SheetObject>
```

### Selection

Slot-prop API for managing selection in studio: declare `select` / `deselect` methods and a `selected` variable, use them on the desired mesh.

---

## `<Sync>` — automatic props

Used from `<SheetObject>` slot prop. Automatically picks up parent properties (Three.js object):

```svelte
<SheetObject>
  {#snippet children({ Sync })}
    <T.MeshBasicMaterial>
      <Sync color roughness rotation />
    </T.MeshBasicMaterial>
  {/snippet}
</SheetObject>
```

**Special properties:** `rotation` and other `THREE.Euler` are automatically converted from radians to degrees; `color` (`THREE.Color`) gets a color picker in studio.

### Labeled prop — renaming in studio

```svelte
<Sync color="tone" /> <!-- property color will be named "tone" -->
```

### Pierced prop — only part of a property

```svelte
<!-- edit only the x coordinate of position -->
<Sync position.x />
```

### Transformers

`<Sync>` uses transformers for better editing UX. Custom transformer:

```ts
import { createTransformer } from '@threlte/theatre'
import { types } from '@theatre/core'

const intensity = createTransformer({
  transform(value) {
    return types.number(value, { range: [0, 10] }) // UI: slider 0–10
  },
  apply(target, path, value) {
    target[path] = value
  }
})
```

Or directly in markup:

```svelte
<Sync
  intensity={{
    transformer: {
      transform(value) { return types.number(value, { range: [0, 2] }) },
      apply(target, path, value) { target[path] = value }
    }
  }}
/>
```

---

## `<Transform>` — transformation props

From `<SheetObject>` slot prop. Adds transform properties of the object to the sheet object. Props: `label`, `key`, `mode` (`'translate' | 'rotate' | 'scale'`, default `'translate'`), `space` (`'world' | 'local'`, default `'world'`), `translationSnap`, `rotationSnap`, `scaleSnap`.

```svelte
<SheetObject>
  {#snippet children({ Transform, Sync })}
    <Transform>
      <T.Mesh />
    </Transform>
  {/snippet}
</SheetObject>
```

---

## `<Declare>` — manual declaration near usage

From `<SheetObject>` slot prop:

```svelte
<SheetObject>
  {#snippet children({ Declare })}
    <Declare props={{ transparent: false }}>
      {#snippet children({ values })}
        <T.MeshBasicMaterial transparent={values.transparent} />
      {/snippet}
    </Declare>
  {/snippet}
</SheetObject>
```

Can forward declaration API to child components via slot prop.

---

## Hooks

### `useSequence`

Access to sequence playback controls via store API. Use inside `<Sheet>` or `<Sequence>` context:

```svelte
<script lang="ts">
  import { useSequence } from '@threlte/theatre'
  const { position, playing, length, play, pause, config } = useSequence()
</script>
```

| store      | type                              | description                     |
| ---------- | --------------------------------- | ------------------------------- |
| `length`   | `number`                          | Sequence length (set in studio) |
| `position` | `Writable<number>`                | Playhead position               |
| `playing`  | `Writable<boolean>`               | State (playing/paused)          |
| `play`     | `(opts?) => Promise<boolean>`     | Start playback                  |
| `pause`    | `() => void`                      | Pause                           |
| `config`   | `(opts: SequenceOptions) => void` | Update sequence options         |

### `useStudio`

Access to the Theatre.js studio object. **Not a context hook** — can be used anywhere in the application (unlike most Threlte hooks):

```svelte
<script lang="ts">
  import { useStudio } from '@threlte/theatre'
  const studio = useStudio()
</script>
```

---

## Common Mistakes

1. **`@theatre/studio` in production bundle** — enable `<Studio enabled={dev} />` only in dev; for production use exported `state.json` via `config`.
2. **Sequence not resetting on unmount** — sheets are persistent; use `autoreset` on `<Sequence>`.
3. **More than one sequence per sheet** — currently unsupported; one sequence per sheet.
4. **Editable props not visible in studio** — make sure the element is wrapped in `<SheetObject>` and uses `<Sync>`/`<Transform>`/`<Declare>`.