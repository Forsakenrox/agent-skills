# @threlte/xr — WebXR (VR/AR)

The `@threlte/xr` package provides tools and abstractions for creating VR and AR experiences on WebXR.

## Installation

```bash
npm install @threlte/xr
```

---

## Quick Start: Setup

Session launch button + controllers inside the XR manager prepare the scene for WebXR rendering and interaction:

```svelte title="App.svelte"
<script>
  import { Canvas } from '@threlte/core'
  import { VRButton } from '@threlte/xr'
  import Scene from './scene.svelte'
</script>

<Canvas>
  <Scene />
</Canvas>
<VRButton />
```

```svelte title="scene.svelte"
<script>
  import { XR, Controller, Hand } from '@threlte/xr'
</script>

<XR />
<Controller left />
<Controller right />
<Hand left />
<Hand right />
```

If objects (hands, controllers etc.) should be added to `THREE.Scene` **only when the XR session starts** — make them children of `<XR>`:

```svelte
<XR>
  <Controller left />
  <Controller right />
  <Hand left />
  <Hand right />
</XR>
```

### HTML in XR

HTML cannot be rendered inside the XR environment (WebXR API limitation). Alternative for UI — the [threlte-uikit](https://github.com/michealparks/threlte-uikit) package.

---

## `<XR>` — preparing scene for XR session

Prepares the scene and provides context for the [`useXR`](#usxr) hook. **Children of `<XR>` are not mounted until the user enters an immersive session** — convenient for controllers, hands or entire scenes.

### Props

| Prop                  | Type                         | Default         | Description                                                                                                                                                 |
| --------------------- | ---------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `foveation`           | `number`                     | `1`             | Foveated rendering: 0 — full resolution, 1 — maximum foveation (edges at low resolution)                                                                    |
| `frameRate`           | `number`                     | —               | Target FPS for XRSystem (recommended 72–120). Lower — more CPU headroom at the cost of responsiveness; if unreachable — reprojection (effective FPS halved) |
| `handFactory`         | `XRHandModelFactory`         | —               | Custom hand model factory                                                                                                                                   |
| `controllerFactory`   | `XRControllerModelFactory`   | —               | Custom controller model factory                                                                                                                             |
| `referenceSpace`      | `string`                     | `'local-floor'` | WebXR reference space type                                                                                                                                  |
| `enterGrantedSession` | `boolean \| XRSessionMode[]` | `true`          | Auto-enter session granted by OS without explicit request (e.g. putting on headset). `false` — disable; array of modes — restrict                           |
| `offerSession`        | `boolean \| XRSessionMode`   | `true`          | Offer session via `navigator.xr.offerSession` (browser UI, e.g. visionOS). `true` — offers AR if supported, otherwise VR                                    |

### Events

`sessionstart`, `sessionend`, `visibilitychange`, `inputsourceschange`, `frameratechange` — all with payload `THREE.Event & { target: XRSession }`.

> ⚠️ `<XR>` sets `renderMode="always"` on `<Canvas>` when entering an XR session (on-demand/manual are incompatible) and restores the original value after exiting.

### Fallback snippet

XR sessions are requested actively; before entry you can show content via snippet `fallback`:

```svelte
<Scene />

<XR>
  <Controller left />
  <Controller right />

  {#snippet fallback()}
    <T.PerspectiveCamera makeDefault position.z={5}>
      <OrbitControls />
    </T.PerspectiveCamera>
  {/snippet}
</XR>
```

---

## Session buttons

### `<VRButton>` / `<ARButton>`

HTML button for initializing a VR/AR session; displays browser support information. Events: `click` (`{ state: 'unsupported' | 'insecure' | 'blocked' | 'supported', nativeEvent }`), `error` (Error on session enter/exit).

### `<XRButton>` — universal button

Props: `mode` (**required**: `'inline' | 'immersive-vr' | 'immersive-ar'`), `sessionInit` (`XRSessionInit`), `force` (`'enter' | 'exit'` — only enter/exit; default toggle). Same events as VRButton/ARButton. Aliases `ARButton`/`VRButton` provide sensible session defaults.

---

## `<Controller>` — controllers

Represents `THREE.XRTargetRaySpace`, `THREE.XRGripSpace` and a controller model for the specified hand:

```svelte
<Controller left />
<Controller right />
```

By default loads the controller model matching the physical device.

> ⚠️ Default models are taken from the [webxr input profiles repo](https://github.com/immersive-web/webxr-input-profiles). For offline applications download models beforehand or provide your own `XRControllerModelFactory` via prop `controllerFactory` on `<XR>`.

### Events

`connected`, `disconnected`, `select`, `selectstart`, `selectend`, `squeeze`, `squeezestart`, `squeezeend` — payload `XRControllerEvent<...>`.

### Snippets

- **children** — replaces the default controller model:

```svelte
<Controller left>
  <T.Mesh>
    <T.IcosahedronGeometry args={[0.2]} />
    <T.MeshStandardMaterial color="turquoise" />
  </T.Mesh>
</Controller>
```

- **grip** — content in grip space; **targetRay** — in target ray space:

```svelte
<Controller left>
  {#snippet grip()}<!-- model in grip space -->{/snippet}
  {#snippet targetRay()}<!-- model in target ray space -->{/snippet}
</Controller>
```

---

## `<Hand>` — hand tracking

Instantiates [XRHand](https://developer.mozilla.org/en-US/docs/Web/API/XRHand) for devices with hand tracking:

```svelte
<Hand left />
<Hand right />
```

By default loads a hand model (same warnings about offline and custom `XRHandModelFactory` via `<XR>`). Events: `connected`, `disconnected`, `pinchstart`, `pinchend`.

Snippets: children — replaces the default model; `wrist` — content in wrist space.

Reactive tracking of hand input availability: `const { isHandTracking } = useXR()`. Positions of any joints are read in real time (see [`useHandJoint`](#usehandjoint)).

---

## `<Headset>` — headset binding

Allows attaching objects to the user's headset pose:

```svelte
<script>
  import { Headset } from '@threlte/xr'
  import { AudioListener } from '@threlte/extras'
</script>

<Headset>
  <AudioListener />
</Headset>
```

Like a Portal — can be placed anywhere in the application. Outside an immersive session synchronizes position and rotation with the current camera. For simple pose reading — hook [`useHeadset`](#useheadset).

---

## `<XROrigin>` — user origin

Represents the position of the XR user's **feet** in the scene. The XR camera is parented to origin; nested `<Controller>`/`<Hand>` attach here instead of scene root. Origin transform (position, rotation, scale) transforms the user — teleportation, dolly rigs, resizing the user.

> ⚠️ Only one `<XROrigin>` per `<XR>` tree; multiple — throw. Without `<XROrigin>` controllers/hands attach to scene root.

```svelte
<XR>
  <XROrigin position={[0, 0, 5]} rotation.y={Math.PI}>
    <Controller left />
    <Controller right />
    <Hand left />
    <Hand right />
  </XROrigin>
</XR>
```

### Dolly rig

`<XROrigin>` contains a regular `THREE.Group` — can be placed inside a transformed parent; moving the parent moves the user:

```svelte
<T.Group bind:ref={dolly}>
  <XROrigin>
    <Controller left />
    <Controller right />
  </XROrigin>
</T.Group>
```

### Resizing

Scaling origin scales the user relative to the scene: `<XROrigin scale={miniature ? 0.1 : 1}>`.

### Interaction with `useTeleport`

Inside `<XROrigin>` — [`useTeleport`](#useteleport) translates the origin group directly (user's feet land at target position, room-scale offset preserved). Without origin the underlying `XRReferenceSpace` is mutated. Access to state: hook [`useXROrigin`](#usexrorigin).

---

## Controls plugins

### `pointerControls` — pointer events in XR

Adds DOM-like pointer events into an immersive session: pointing hand/controller at a mesh triggers events. Works for all meshes **inside the calling component and its children**:

```svelte
<script>
  import { pointerControls } from '@threlte/xr'
  pointerControls('left')
  pointerControls('right') // for both hands — two calls
</script>

<T.Mesh onclick={() => console.log('clicked')}>
  <T.BoxGeometry />
  <T.MeshStandardMaterial color="red" />
</T.Mesh>
```

Enabling/disabling at runtime: `const { enabled } = pointerControls('left', { enabled: false }); enabled.set(true)`.

**Events:** `click` (primary action — trigger/pinch), `pointerdown`/`pointerup` (start/end of primary action), `pointerover`/`pointerout` (ray on object or its child; **bubble**), `pointerenter`/`pointerleave` (crossing boundaries; **do not bubble**), `pointermove`.

Each hand/controller generates events **independently** — with two hands on one object there will be two `pointerenter` (`event.handedness === 'left' | 'right'`). For "any hand hovering" aggregate per-hand state:

```svelte
<script>
  const hovering = $state({ left: false, right: false })
  const isHovered = $derived(hovering.left || hovering.right)
</script>

<T.Mesh
  onpointerenter={(e) => (hovering[e.handedness] = true)}
  onpointerleave={(e) => (hovering[e.handedness] = false)}
/>
```

**Custom ray and cursor** — snippets `pointerRay` / `pointerCursor` on `<Controller>`/`<Hand>`.

**Composition:** with `teleportControls` — pointerControls takes priority when hovering a mesh with events, teleportControls — otherwise (can be on one hand). With `interactivity` (extras) — events inside and outside immersive session; in XR: pointers/cursors are `THREE.Vector3` (not Vector2), no `camera` property, `nativeEvent` is `XRControllerEvent`/`XRHandEvent`.

### `teleportControls` — teleportation

Teleportation like in native XR experiences: **pushing stick forward** creates a visible ray to the target; releasing — teleports to end of ray. Mesh navigation registered via prop `teleportSurface`:

```svelte
<script>
  import { teleportControls } from '@threlte/xr'
  teleportControls('left') // or 'right'; for both — two calls
</script>

<T.Mesh teleportSurface>
  <T.CylinderGeometry args={[20, 0.01]} />
  <T.MeshStandardMaterial />
</T.Mesh>
```

`teleportBlocker` — mesh blocks teleportation through itself (walls, doors):

```svelte
<T.Mesh teleportBlocker>
  <T.BoxGeometry args={[0.8, 2, 0.1]} />
  <T.MeshStandardMaterial />
</T.Mesh>
```

Runtime toggle: `const { enabled } = teleportControls('left', { enabled: false })`. Composition with `pointerControls` — see above.

### `touchControls` — proximity-based "poke to press"

Pointer events based on hand joint proximity (by default index finger tip) — when joint enters object's bounding volume, hover events fire; closer than down-radius threshold — pointerdown/pointerup. **Works only with `<Hand>`.**

```svelte
<script>
  import { touchControls } from '@threlte/xr'
  touchControls('left')
  touchControls('right')
</script>
```

#### Options

| Option        | Default              | Description                                                          |
| ------------- | -------------------- | -------------------------------------------------------------------- |
| `enabled`     | `true`               | Whether plugin is active for this hand                               |
| `joint`       | `'index-finger-tip'` | Which joint to track (any HandJoints name)                           |
| `hoverRadius` | `0.03` (3 cm)        | Distance where hover events start                                    |
| `downRadius`  | `0.01` (1 cm)        | Distance for hover → pointerdown transition                          |
| `fixedStep`   | `1/40`               | Interval for polling joint positions and recalculating intersections |

#### Events and intersection model

`pointerenter`/`pointerleave` — crossing hoverRadius threshold; `pointerdown`/`pointerup` — downRadius threshold; `click` — immediately after each pointerup (no additional thresholds); `pointermove` — every tick while hovering; `pointermissed` — on click of an interactive object not hit at the moment of down.

Within each tick for each interactive mesh: **broad phase** — culling if joint is farther than `hoverRadius + boundingSphere.radius` from bounding sphere center; **narrow phase** — transforming joint into mesh local space, clamping to local AABB (`boundingBox.clampPoint`), projecting back to world. `event.point` — closest point of oriented bounding box. For highly concave meshes wrap interactive children in simple colliders.

**Pointer capture:** pointerdown "captures" the object; pointerup and click always fire on the captured target, even if finger moved off the object.

Composition with `pointerControls`/`teleportControls` — all active plugins work independently. Returns `{ enabled, hovered }`.

---

## Hooks

### `useXR`

Context of the current WebXR session:

```ts
const {
  isPresenting,   // Readable<boolean> — whether XR session is running
  isHandTracking, // Readable<boolean> — whether hand tracking is active
  session         // Readable<XRSession | undefined> — active session
} = useXR()
```

### `useController`

Reference to current XRController by handedness:

```ts
const leftController = useController('left')   // CurrentReadable<XRController | undefined>
const rightController = useController('right')
const gazeController = useController('none')
```

### `useHand`

Reference to current XRHand by handedness:

```ts
const leftHand = useHand('left')  // CurrentReadable<XRHand | undefined>
```

### `useHeadset`

Reference to headset pose (`THREE.Group`):

```ts
const headset = useHeadset()

useTask(() => {
  console.log(headset.position, headset.quaternion)
})
```

For attaching objects — [`<Headset>`](#headset--headset-binding) component.

### `useHandJoint`

Reference to a requested hand joint (when available):

```ts
const wristJoint = useHandJoint('left', 'wrist')
```

Reading joint positions in real time is useful, e.g. for rigid bodies of hands.

### `useHitTest` — AR hit testing

Result of [hit test](https://developer.mozilla.org/en-US/docs/Web/API/XRHitTestResult) every frame during an `immersive-ar` session — positioning virtual objects in the real world:

```svelte
<script>
  import { useHitTest } from '@threlte/xr'

  let ref

  useHitTest((hitMatrix, hit) => {
    if (!ref) return
    if (hit) {
      ref.visible = true
      ref.matrix.copy(hitMatrix)
    } else {
      ref.visible = false
    }
  })
</script>

<T.Mesh bind:ref>
  <T.SphereGeometry args={[0.1]} />
  <T.MeshBasicMaterial />
</T.Mesh>
```

Option `source`: `'viewer'` (default) | `'leftInput'` | `'rightInput'` — where to cast the ray from:

```ts
useHitTest((hitMatrix, hit) => { /* ... */ }, { source: 'leftInput' })
```

### `useTeleport` — player teleportation

Function for teleporting to a reference frame:

```svelte
<script>
  import { useTeleport } from '@threlte/xr'
  const teleport = useTeleport()
  const vec3 = new THREE.Vector3(5, 0, 5)
  teleport(vec3)
</script>
```

For smooth movement — inside `useTask`:

```ts
useTask((delta) => {
  vec3.z += delta
  teleport(vec3)
})
```

Interaction with `<XROrigin>`: inside origin — translates origin group (feet at target position, room-scale offset preserved); without origin — mutates `XRReferenceSpace` to compensate current user position.

### `useXROrigin`

State of the origin in the current `<XR>` tree. Call **inside a descendant of `<XR>`**:

```ts
// { current: THREE.Group | undefined }
const origin = useXROrigin()

if (origin.current !== undefined) {
  origin.current.position.set(0, 0, 5)
}
```

`origin.current` — mounted `<XROrigin>` group or `undefined`. Useful for libraries/custom hooks that need to know whether there's an active origin (move origin vs mutate XR reference space).

---

## Common Mistakes

1. **Controllers/hands outside `<XR>`** — mount immediately, not on session entry; wrap in `<XR>`.
2. **Multiple `<XROrigin>` in one `<XR>` tree** — throw.
3. **`renderMode` on `<Canvas>`** — `<XR>` switches to `'always'` itself on entry and restores after; don't conflict with this manually.
4. **HTML inside XR** — impossible (WebXR API limitation); use threlte-uikit or 3D solutions.
5. **Default controller/hand models offline** — download from webxr-input-profiles repo or provide your own factories via `controllerFactory`/`handFactory`.
6. **Expecting pointerenter/leave bubbling in XR** — enter/leave don't bubble (unlike over/out).