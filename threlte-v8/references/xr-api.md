# @threlte/xr

Scale: **1 unit = 1 meter**; eye height ≈ 1.6–1.8; content in front = negative `z`.

## Setup

```svelte
<!-- App.svelte -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { VRButton } from '@threlte/xr'   // or ARButton
  import Scene from './Scene.svelte'
</script>
<div><Canvas><Scene /></Canvas><VRButton /></div>
<style>div { height: 100%; }</style>
```
```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { XR, Controller, Hand } from '@threlte/xr'
</script>

<XR>
  <Controller left /><Controller right />
  <Hand left /><Hand right />
  {#snippet fallback()}
    <T.PerspectiveCamera makeDefault position={[0, 1.8, 1]}
      oncreate={(r) => r.lookAt(0, 1.8, 0)} />
  {/snippet}
</XR>
```

## Components

| Component               | Notes                                                                                                                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `XR`                    | session plumbing; `fallback` snippet; optional `handFactory`                                                                                                                                            |
| `Controller left/right` | snippets `targetRay`, `grip`; events `onconnected ondisconnected onselect onselectstart onselectend onsqueeze onsqueezestart onsqueezeend` (`XRControllerEvent`, `event.data.handedness`, `event.type`) |
| `Hand left/right`       | snippet `wrist`; events `onconnected ondisconnected onpinchstart onpinchend` (`XRHandEvent`, `event.target.joints['index-finger-tip']`)                                                                 |
| `Headset`               | children follow the headset (AudioListener, props)                                                                                                                                                      |
| `XROrigin`              | player rig root; may live inside a rotated/translated parent                                                                                                                                            |

## Hooks

```ts
const { isPresenting, isHandTracking } = useXR()               // stores
const controller = useController('left')                       // .current: { inputSource, targetRay, grip }
const hand = useHand('right')                                  // .current.hand.joints[...]
const joint = useHandJoint('left', 'index-finger-tip')          // store; .current.position/quaternion; $joint?.jointRadius
import { handJoints } from '@threlte/xr'                        // 25 joint names
const headset = useHeadset()                                   // headset.position …
const teleport = useTeleport()                                 // teleport([x, y, z])
useHitTest((hitMatrix, hit) => { … }, { source: 'leftInput' })   // AR
```
Haptics: `controller.current?.inputSource.gamepad?.hapticActuators[0]?.pulse(0.8, 80)`.

## Interaction plugins (call once inside Canvas)

```ts
pointerControls('left'); pointerControls('right')     // ray pointer events on meshes
teleportControls('left'); teleportControls('right')   // thumbstick teleport arc
touchControls('left'); touchControls('right')         // near-field poke from finger tip
```
Mark meshes: `teleportSurface` (valid target), `teleportBlocker` (blocks teleport).
With `pointerControls`, normal `onclick`/`onpointer*` work; `event.handedness` identifies the source —
track hover **per hand** (`{ left, right }`), a single shared flag gets clobbered.

Physics hands: kinematic collider per joint driven by `setNextKinematicTranslation` (**X4**).
AR placement: decompose `hitMatrix` into position/quaternion/scale (**X9**).

→ recipes **X1–X9**.