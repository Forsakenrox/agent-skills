---
name: threlte-v8
description: Work with the Threlte v8 framework (Svelte 5 + Three.js) — @threlte/core, @threlte/extras, @threlte/flex, @threlte/rapier, @threlte/theatre, @threlte/studio, @threlte/xr and CLI @threlte/gltf. Use when creating 3D scenes in Svelte, working with <Canvas>/<T> components, loading GLTF models, Rapier physics, Theatre.js animation, WebXR (VR/AR), flexbox layouts in 3D, model optimization, or copy-pasteable code recipes — interactivity, character animation, input maps and follow cameras, instancing and sprites, postprocessing and render targets, shaders/WebGPU, text/HTML/HUD/flex UI, audio.
---

# Threlte v8

Threlte v8 = **Svelte 5 (runes)** + **Three.js (r163+)**, declarative 3D.

**This skill contains everything in one place:**
- **API contract** — props, signatures, rules, pitfalls: [core-api.md](references/core-api.md), [extras-api.md](references/extras-api.md), [flex-api.md](references/flex-api.md), [rapier-api.md](references/rapier-api.md), [theatre-api.md](references/theatre-api.md), [studio-api.md](references/studio-api.md), [xr-api.md](references/xr-api.md), [gltf-tool.md](references/gltf-tool.md). Read it to write correct code.
- **Code recipes** — complete, copy-pasteable apps distilled from the official Threlte examples: [basics.md](references/basics.md), [models-animation.md](references/models-animation.md), [physics.md](references/physics.md), [instancing-effects.md](references/instancing-effects.md), [rendering.md](references/rendering.md), [ui-input-audio.md](references/ui-input-audio.md), [xr-theatre-studio.md](references/xr-theatre-studio.md). Start with recipe **B1** (app shell), then the recipe for your task.

## Install

```bash
npm install three @threlte/core @threlte/extras
npm install -D @types/three
# per feature:
npm install @threlte/rapier @dimforge/rapier3d-compat   # physics
npm install @threlte/flex                               # 3D flexbox layouts
npm install @threlte/theatre @theatre/core @theatre/studio
npm install @threlte/xr                                 # VR/AR
npm install @threlte/studio                             # visual editor
npm install postprocessing                              # bloom/outline
```
Third-party packages sometimes seen in Threlte demos (`svelte-tweakpane-ui`, `three.quarks`,
`threlte-uikit`, `@pmndrs/vanilla`, `@lumaai/luma-web`, `svelte-portal`) are **not** part of Threlte.
Never import them unless installed.

## Minimal app

```svelte
<!-- App.svelte -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import Scene from './Scene.svelte'
</script>

<div><Canvas><Scene /></Canvas></div>

<style>
  div { height: 100%; }  /* Canvas fills parent — parent MUST have height */
</style>
```

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
</script>

<T.PerspectiveCamera makeDefault position={[10, 10, 10]}
  oncreate={(ref) => ref.lookAt(0, 1, 0)} />
<T.DirectionalLight position={[0, 10, 10]} castShadow />

<T.Mesh position.y={1} castShadow>
  <T.BoxGeometry args={[1, 2, 1]} />
  <T.MeshStandardMaterial color="hotpink" />
</T.Mesh>

<T.Mesh rotation.x={-Math.PI / 2} receiveShadow>
  <T.CircleGeometry args={[4, 40]} />
  <T.MeshStandardMaterial color="white" />
</T.Mesh>
```
Global CSS: `html, body { height: 100%; margin: 0; }`.

## Golden rules

1. **Everything Three.js goes through `<T.X>` or `<T is={...}>`.** Lowercase tags (`<mesh>`) become
   HTML elements in Svelte and silently break `attach` / pierced props.
2. **`<Canvas>` is the root**; all Threlte components/hooks live inside it
   (exceptions: `VRButton`, `ARButton`, Theatre `Studio`).
3. **Camera needs `makeDefault`.**
4. **`interactivity()` once inside Canvas** before `onclick` / `onpointer*` work on objects.
5. **Constructor args go in `args={[...]}`**; changing `args` recreates the object.
   To rebuild a subtree: `{#key counter}`.
6. **Any property is a reactive prop**, incl. nested paths: `position.y`, `shadow.camera.left`,
   `uniforms.uTime.value`. Scalar shorthand: `position={5}`, `shadow.mapSize={1024}`.
7. **Animate with `useTask((delta) => …)` + `$state`**, never `setInterval`.
8. **Smooth values with `Spring`/`Tween` from `svelte/motion`** (`.set()`, `.target`, `.current`,
   `Spring.of(() => expr)`).
9. **Assets are promise-stores**: `useGltf`, `useTexture`, `useLoader().load()` →
   `{#await p then v}` **or** `$p`. Cached automatically.
10. **Geometry/material auto-attach** to parent mesh; other objects become children.
    Manual: `attach="map"`, `attach="background"`, `attach={object3D}`, `attach={false}`.
11. **`dispose={false}`** on `<T>` wrapping shared/cached assets (GLTF scenes, splats).
12. **Standard/Physical materials need light** (lights or `<Environment>`); `MeshBasicMaterial` doesn't.
13. **`$state.raw` for Three.js objects / rigid bodies**; `$state` for numbers, tuples, arrays.
14. **Physics needs `<World>`**; a mesh alone never collides.

## Packages → reference

| Package | Purpose | Reference |
|---|---|---|
| `@threlte/core` | Canvas, T, useTask, useThrelte, stages, loaders, plugins | [core-api.md](references/core-api.md) |
| `@threlte/extras` | GLTF, controls, interactivity, instancing, text, HTML, env, audio, input, effects | [extras-api.md](references/extras-api.md) |
| `@threlte/flex` | Flex/Box layout in 3D, Tailwind classes | [flex-api.md](references/flex-api.md) |
| `@threlte/rapier` | World, RigidBody, Collider, joints, sensors | [rapier-api.md](references/rapier-api.md) |
| `@threlte/theatre` | Theatre.js keyframes + studio | [theatre-api.md](references/theatre-api.md) |
| `@threlte/studio` | Visual editor, StaticState config | [studio-api.md](references/studio-api.md) |
| `@threlte/xr` | XR, controllers, hands, teleport/pointer/touch | [xr-api.md](references/xr-api.md) |
| `@threlte/gltf` (CLI) | Optimize GLTF → Svelte component | [gltf-tool.md](references/gltf-tool.md) |
| WebGPU | `@threlte/core/webgpu`, `@threlte/extras/webgpu`, TSL | [core-api.md §WebGPU](references/core-api.md#webgpu) |

## Task → where to go

| I want to… | API | Recipe |
|---|---|---|
| Start any app | core-api | **B1** |
| Hover / click objects | extras-api §interactivity | **B2** |
| Animate per frame / tween | core-api §useTask | **B3** |
| Load a GLTF model | extras-api §loading | **M1–M2** |
| Character idle/walk/run | extras-api §useGltfAnimations | **M4** |
| WASD + gamepad movement | extras-api §input | **M7** |
| Third-person camera | extras-api §useFollow | **M8** |
| Physics playground | rapier-api | **P1** |
| Collect coins on touch | rapier-api §pickup | **P3** |
| Joints / chains / motors | rapier-api §joints | **P4** |
| Thousands of objects | extras-api §instancing | **I1–I5** |
| Text / 3D text | extras-api §text | **U1–U2** |
| HTML in scene / HUD / views | extras-api §dom | **U3–U5** |
| 3D UI panels (flex) | flex-api | **U6–U7** |
| Env lighting / sky / shadows | extras-api §environment | **M1**, **I9** |
| Bloom / outline | core-api §render-modes | **R3–R4** |
| Render-to-texture | extras-api §useFBO | **R1** |
| Custom shaders / WebGPU | core-api §WebGPU | **R7–R8** |
| Audio + analyser | extras-api §audio | **U10** |
| Keyframe cutscenes | theatre-api | **X10–X12** |
| VR / AR | xr-api | **X1–X9** |

Recipe IDs map to the recipe files indexed under [Code recipes](#code-recipes) below.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Nothing renders | Canvas parent has no height; camera missing `makeDefault` |
| Mesh is black | Standard/Physical material without light → add lights or `<Environment>` |
| `Cannot resolve property path 'shadow.camera': 'shadow' is undefined` | lowercase tag used → `<T.DirectionalLight>` |
| Pointer events never fire | `interactivity()` not called; object has no geometry; DOM overlay covers canvas |
| Controls dead | `<OrbitControls>` must be child of default camera (or placed after one exists) |
| Prop change doesn't move object | value not reactive → `$state` + reassign, or mutate `bind:ref` inside `useTask` |
| Bodies fall through floor | floor needs `<RigidBody type="fixed">` + `<Collider>`/`<AutoColliders>`, all inside `<World>` |
| Sensor fires for everything | filter `event.targetRigidBody` (reference / `userData` / registry) or `<CollisionGroups>` |
| Model vanishes after `{#if}` toggle | cached GLTF got disposed → `dispose={false}` |
| Reset button doesn't reset | wrap subtree in `{#key counter}` |
| WASM error (rapier) | provide `<World>{#snippet fallback()}…{/snippet}</World>` |
| Renders every frame while idle | a `useTask` auto-invalidates → `{ autoInvalidate: false }` for passive tasks |
| Two cameras/scenes conflict | second camera needs `manual`; render yourself with `autoRender.set(false)` |

## Svelte 5 cheatsheet

```ts
let n = $state(0); let mesh = $state.raw<Mesh>()
let d = $derived(n * 2); let list = $derived.by(() => { … return [] })
$effect(() => { /* deps auto-tracked */ return () => {/* cleanup */} })
let { a = 1, b = $bindable() }: Props = $props()
```
```svelte
{#snippet children({ width, height })}…{/snippet}   {@render children?.({ width, height })}
{#key version}<Scene />{/key}
{#await promise then value}…{:catch e}…{/await}
```
`import { Spring, Tween, prefersReducedMotion } from 'svelte/motion'` ·
`import { SvelteSet, SvelteMap } from 'svelte/reactivity'` ·
`import { untrack } from 'svelte'` · `import { fromStore } from 'svelte/store'`

## Code recipes

The API references above are the contract; this section is **only code**: complete, self-contained
recipes distilled from the official Threlte examples. No external example folder is required.

### How to use

1. Open the file for your task (index below), find the recipe ID, copy it.
2. Every scene recipe assumes the **B1** app shell (`App.svelte` + global height CSS).
3. Recipes are TypeScript (`lang="ts"`), Svelte 5 runes.
4. Replace asset URLs with your own files in `static/`, or use the public URLs below.
5. If something doesn't behave as expected → §Troubleshooting above.

### Recipe index

#### [basics.md](references/basics.md)
| ID | Recipe |
|---|---|
| B1 | App shell + first scene (camera, light, shadows) |
| B2 | Hover/click interactivity with Spring + useCursor |
| B3 | Per-frame animation, Tween, reduced motion |
| B4 | On-demand rendering + render-activity monitor |
| B5 | `extend()` custom geometry class |
| B6 | `injectPlugin` — custom `lookAt` prop |
| B7 | Reusable wrapper component (`Props<T>`, snippet ref) |
| B8 | `{#key}` reset + timed spawn/despawn with `SvelteSet` |

#### [models-animation.md](references/models-animation.md)
| ID | Recipe |
|---|---|
| M1 | GLTF + environment + orbit controls |
| M2 | `useGltf` typed nodes + texture attach + visibility toggles |
| M3 | `useGltfAnimations` play/stop/reset UI |
| M4 | Character idle/walk/run crossfade |
| M5 | Skinned mesh clones (many animated robots) |
| M6 | Suspense + useSuspense + loading progress overlay |
| M7 | Character controller: WASD/arrows/gamepad + smooth facing |
| M8 | Third-person follow camera (`useFollow` + CameraControls) |

#### [physics.md](references/physics.md)
| ID | Recipe |
|---|---|
| P1 | Physics playground + reset (World, RigidBody, AutoColliders) |
| P2 | Collider kinds: standalone / attached / sensor + kinematic mover |
| P3 | Coin pickup + global game state module |
| P4 | All joints: fixed, revolute, prismatic motor, spherical chain, rope |
| P5 | CollisionGroups matrix + attractors |
| P6 | Heightfield terrain from noise |
| P7 | Impact sounds + kill-floor respawn |
| P8 | Arcade game state machine + level blocks |
| P9 | Spawn queue + handle registry (many balls, sensors that filter) |

#### [instancing-effects.md](references/instancing-effects.md)
| ID | Recipe |
|---|---|
| I1 | 2500 instances with per-instance hover |
| I2 | Instance a whole GLTF (`InstancedMeshes`) |
| I3 | Animated sprite crowd (Aseprite) |
| I4 | Static sprite atlas (trees) |
| I5 | Typed spritesheet hook + flyers |
| I6 | `AnimatedSpriteMaterial` (fire, grass, player) |
| I7 | MeshLine cursor trails |
| I8 | Edges / Outlines / Wireframe |
| I9 | Glow, refraction, discard, contact shadows |
| I10 | Gradient textures + Wobble |
| I11 | 3D enter/exit transitions |
| I12 | Random / Poisson placement of instanced scenery |

#### [rendering.md](references/rendering.md)
| ID | Recipe |
|---|---|
| R1 | Render-to-texture screen (useFBO) |
| R2 | CubeCamera live reflections |
| R3 | Bloom postprocessing (`postprocessing`) |
| R4 | Outline selection postprocessing |
| R5 | Full-screen custom shader pass |
| R6 | three-addons bloom + PMREM environment |
| R7 | Interactive ShaderMaterial (click pulse on terrain) |
| R8 | WebGPU + TSL slice material |
| R9 | CSS2DRenderer labels |
| R10 | Two scenes, scissor split |
| R11 | Trail texture: displacement & reveal |

#### [ui-input-audio.md](references/ui-input-audio.md)
| ID | Recipe |
|---|---|
| U1 | Text (SDF) with anchors and outline |
| U2 | Text3DGeometry + Align |
| U3 | HTML button in 3D + occluded iframe |
| U4 | HUD overlay selector |
| U5 | View: scroll page + minimap |
| U6 | Flex 3D window (tailwindParser + useReflow) |
| U7 | Custom flex class parser |
| U8 | Keyboard visualizer |
| U9 | Gamepad visualizer |
| U10 | Positional audio + analyser-driven visuals |
| U11 | Align + Resize stage orchestration |
| U12 | Stencil Mask |

#### [xr-theatre-studio.md](references/xr-theatre-studio.md)
| ID | Recipe |
|---|---|
| X1 | VR/AR entry + desktop fallback |
| X2 | Controller events, ray label, haptics |
| X3 | Hand pinch → spawn objects |
| X4 | Hand joints as physics colliders |
| X5 | pointerControls with per-hand hover |
| X6 | touchControls poke buttons |
| X7 | Teleport surfaces & blockers |
| X8 | XROrigin + useTeleport + useHeadset |
| X9 | AR hit-test placement |
| X10 | Theatre quickstart + Sync + select |
| X11 | Sequence playback UI + useSequence scrub |
| X12 | Theatre action on DOM element |
| X13 | Studio StaticState config editor |

### Public assets you can use immediately

```
https://threejs.org/examples/models/gltf/Xbot.glb                        (idle/walk/run clips)
https://threejs.org/examples/models/gltf/LittlestTokyo.glb               (Draco, clip 'Take 001')
https://threejs.org/examples/models/gltf/RobotExpressive/RobotExpressive.glb
https://threejs.org/examples/models/gltf/DamagedHelmet/glTF/DamagedHelmet.gltf
https://threejs.org/examples/textures/equirectangular/royal_esplanade_1k.hdr
https://threejs.org/examples/textures/waternormals.jpg
```
Fonts for `<Text>`: any `.ttf` in `static/fonts/`. `Text3DGeometry` needs a typeface `.blob`/json.
Sprite recipes need your own PNG (+ Aseprite JSON) — metadata format is shown inline.

### Rules that make these recipes work

- `<Canvas>` parent needs height (**B1**).
- Camera: `makeDefault`. Secondary/FBO cameras: `manual`.
- `interactivity()` once per interactive context (main scene, HUD, each View).
- Physics: everything inside `<World>`; cuboid args are half-extents.
- `useTask` ordering: input → movement → follow → physics → render.
- Shared GLTF scenes: `dispose={false}`.
- Big objects: `$state.raw`.

Docs: https://threlte.xyz/docs · https://github.com/threlte/threlte · https://threejs.org/docs
Skill v3.0 · Threlte v8 · Svelte 5 · Three.js r163+