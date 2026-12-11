# @threlte/extras

All from `@threlte/extras` (WebGPU: `@threlte/extras/webgpu`). Use inside `<Canvas>`.
Full code for everything here lives in the recipe files of this skill (recipe IDs below).

## Interactivity & cursor

```ts
interactivity()                                  // once inside Canvas
interactivity({ filter: (hits) => hits.slice(0, 1) })  // first hit only (perf)
const { pointer, raycaster } = interactivity()    // $pointer.x/.y; raycaster.firstHitOnly, .params.Points.threshold
const { hovering, onPointerEnter, onPointerLeave } = useCursor()  // $hovering; multiple instances OK
```
Events (lowercase): `onclick`, `onpointerdown/up`, `onpointerenter/leave`, `onpointerover/out`,
`onpointermove`, `onpointermissed`.
Event fields: `point` (Vector3 world hit), `intersections`, `face`, `index`, `handedness` (XR),
`stopPropagation()`.
Cheap raycast: `raycast={meshBounds}`; disable: `raycast={() => null}`. → **B2**, **X5**.

## Camera controls

| Component           | Key props / methods                                                                                                                                                                                                                                                                                                                                                          |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OrbitControls`     | `enableDamping`, `autoRotate`, `autoRotateSpeed`, `enableZoom/Pan/Rotate`, `zoomToCursor`, `zoomSpeed`, `rotateSpeed`, `min/maxPolarAngle`, `min/maxAzimuthAngle`, `min/maxDistance`, `target` (or `target.y`), `onchange`                                                                                                                                                   |
| `CameraControls`    | `smoothTime`, `distance`, `pointerLock`, `colliderMeshes`, `min/maxPolarAngle`, `min/maxAzimuthAngle`, `mouseButtons.wheel={CameraControlsRef.ACTION.NONE}`; ref methods `rotate/rotateTo/truck/dolly/dollyTo/zoom/moveTo/setPosition/setTarget/setLookAt/lerpLookAt/fitToBox/reset/saveState` (trailing `enableTransition`); `.enabled` **not reactive** → set in `$effect` |
| `TrackballControls` | `staticMoving`, `noRotate/noZoom/noPan`, `rotateSpeed`, `zoomSpeed`, `panSpeed`                                                                                                                                                                                                                                                                                              |
| `TransformControls` | wraps children or `object={ref}`; `mode="translate                                                                                                                                                                                                                                                                                                                           | rotate                                                                                 | scale"`, `translationSnap`, `showZ`, `autoPauseControls`, `onobjectChange`, `onchange` |
| `Gizmo`             | child of controls: `type="sphere                                                                                                                                                                                                                                                                                                                                             | cube"`, `placement="bottom-left"`, `size`, `speed`, `offset={{top,left,bottom,right}}` |
| `Bounds`            | `margin`, `animate`, `enabled` — fits camera to content; works with all three controls                                                                                                                                                                                                                                                                                       |

Placement: child of the `makeDefault` camera (recommended) or standalone.
`useViewport()` → store `{ width, height, distance }` in world units. → **U4**, **U11**.

### useFollow
```ts
const follow = useFollow(() => ({
  target: group,            // Object3D | undefined ⇒ pause
  controls,                 // CameraControls ref
  lookAtOffset: [0, 1, 0], deadZone: [0, 0], lookAhead: 0,
  followSmoothTime: 0.15,
  trackRotation: false, trackRotationSmoothTime: 0.25, trackRotationOffset: Math.PI
}))
follow.getInputDirection(x, y, outVec3)    // camera-relative
follow.getTargetDirection(x, y, outVec3)   // target-relative (tank controls)
useTask(move, { after: input.task, before: follow.task })
```
→ **M8**.

## Loading assets

| API                                        | Usage                                                                                               |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| `<GLTF>`                                   | `url`, `bind:gltf`, `bind:materials`, `oncreate(scene)`, plus any Object3D props                    |
| `useGltf<T>(url, { dracoLoader })`         | promise-store; `T = { nodes: {...}, materials: {...} }`                                             |
| `useDraco(path?)`                          | decoder loader for compressed models                                                                |
| `useGltfAnimations<Names>(() => gltf)`     | `{ actions, mixer }` stores; `$actions.walk?.play()`, `crossFadeTo`, `enabled`, `reset()`, `stop()` |
| `useTexture(url \| [urls], { transform })` | promise-store (array ⇒ array)                                                                       |
| `useProgress()`                            | `{ progress, finishedOnce }` stores                                                                 |
| `<Suspense final>`                         | `fallback` / `error({ errors })` snippets; `useSuspense()` → `suspend(promise)`                     |

```svelte
{#await gltf then { nodes, materials }}
  <T.Mesh geometry={nodes.Helmet.geometry} material={materials.Mat} />
{/await}
```
Reuse cached scene: `<T is={gltf.scene} dispose={false} />`; skinned clones via
`clone` from `three/examples/jsm/utils/SkeletonUtils.js`. → **M1–M6**.

## Environment & sky

| Component            | Props                                                                                                                                               |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Environment`        | `url` (hdr/exr/jpg) \| `texture`, `isBackground`, `ground={{height,radius}}`, `bind:skybox`, `scene`                                                |
| `CubeEnvironment`    | `urls={[px,nx,py,ny,pz,nz]}` \| `texture`, `isBackground`                                                                                           |
| `VirtualEnvironment` | `frames` (`0` = manual), `visible`; snippet `children({ update })`; children = emissive "lightformer" meshes                                        |
| `Sky`                | `elevation`, `azimuth`, `turbidity`, `rayleigh`, `mieCoefficient`, `mieDirectionalG`, `setEnvironment`; exposure via `renderer.toneMappingExposure` |

## Shadows

| Component        | Props / notes                                                       |
| ---------------- | ------------------------------------------------------------------- |
| `SoftShadows`    | `size`, `samples`, `focus` — global PCSS                            |
| `BakeShadows`    | freeze shadow maps (place inside `<Suspense final>` after content)  |
| `ContactShadows` | `frames`, `scale`, `blur`, `far`, `opacity` — no shadow maps needed |
| `ShadowAlpha`    | child of transparent mesh: `opacity` overrides shadow opacity       |
| `ShadowMaterial` | `color` — invisible plane showing only shadows                      |
| `CSM`            | `cascades`, `mode="practical                                        | uniform | logarithmic"`, `maxFar`, `lightMargin`, `fade`, `lightDirection`, `lightIntensity`, `shadowMapSize`, `shadowNormalBias`, `shadowRadius`, `shadowIntensity`, `shadowNear/Far`, `bind:csm`, `fallback` snippet |

Lights: `castShadow` + `shadow.mapSize`, `shadow.bias`, `shadow.camera.left/right/top/bottom/near/far`.

## Layout & object helpers

| Component          | Props                                                                                                                                                                                        |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Float`            | `floatIntensity`, `rotationIntensity` (number or `[x,y,z]`), `rotationSpeed`, `floatingRange=[min,max]`, `speed`, `seed`, `scale`; forwards pointer events                                   |
| `Billboard`        | `follow`                                                                                                                                                                                     |
| `Detailed`         | children with `distance` (LOD)                                                                                                                                                               |
| `Align`            | `x/y/z` (-1..1), `auto` (not reactive → `{#key}`), `precise`, `stage`, `onalign({boundingBox,center})`, snippet `children({ align })`                                                        |
| `Resize`           | `auto`, `stage` — normalize to unit size                                                                                                                                                     |
| `Grid`             | `cellSize/Color/Thickness`, `sectionSize/Color/Thickness`, `gridSize=[w,h]`, `plane="xz                                                                                                      | xy | zy"`, `infiniteGrid`, `followCamera`, `fadeDistance/Strength/Origin`, `backgroundColor/Opacity`, `type="grid | polar | lines | circular"`, `axis`, `maxRadius`, `cellDividers`, `sectionDividers`; accepts child geometry |
| `Edges`            | `thresholdAngle`, `color`, `scale`, `raycast={() => null}`                                                                                                                                   |
| `Outlines`         | `color`, `thickness`, `screenspace`                                                                                                                                                          |
| `Wireframe`        | `thickness`, `squeeze`, `squeezeMin/Max`, `dash`, `dashInvert`, `dashRepeats`, `dashLength`, `fill`, `fillOpacity`, `fillMix`, `stroke`, `strokeOpacity`, `colorBackfaces`, `backfaceStroke` |
| `Mask` / `useMask` | `<Mask id={1}>` + `{...useMask(1, inverse)}` on material; renderer needs `stencil: true`                                                                                                     |
| `Decal`            | child of target mesh: `position`, `rotation`, `scale`, `debug`, `depthTest`; material with `polygonOffset polygonOffsetFactor={-10}`                                                         |
| `Sparkles`         | `count`, `scale`, `size`, `speed`, `color`                                                                                                                                                   |
| `Stars`            | `count`, `radius`, `depth`, `factor`, `saturation`, `lightness`, `opacity`, `fade`, `rounded`, `speed`                                                                                       |
| `SVG`              | `src`, `scale`                                                                                                                                                                               |

→ **I8**, **I10**, **U11**, **U12**.

## Text

```svelte
<Text font="/fonts/inter.ttf" text="Hello" fontSize={0.5} color="white"
  anchorX="center" anchorY="middle" textAlign="center" maxWidth={10} lineHeight={1.2}
  outlineWidth={0.02} outlineColor="black" onsync={reflow} interactive ignorePointer />
```
Props: `letterSpacing`, `textIndent`, `whiteSpace`, `overflowWrap`, `direction`, `curveRadius`,
`fillOpacity`, `outline{Width,Color,Opacity,Blur,OffsetX,OffsetY}`, `stroke{Width,Color,Opacity}`.
`anchorX`: left/center/right/%; `anchorY`: top/top-baseline/middle/bottom-baseline/bottom/%.
`Text3DGeometry`: `font` (.blob typeface), `text`, `size`, `depth`, `curveSegments`, `smooth`,
`bevelEnabled/Size/Thickness/Segments/Offset`. → **U1–U2**.

## Instancing

```svelte
<InstancedMesh limit={2500} range={count} castShadow>
  <T.SphereGeometry /><T.MeshStandardMaterial />
  {#each items as item (item.id)}
    <Instance position={[item.x, item.y, item.z]} color={item.color} scale={item.s}
      onpointerenter={…} onpointerleave={…} />
  {/each}
</InstancedMesh>
```
- `InstancedMeshes meshes={gltf.nodes}` + snippet `children({ components })` → instance a whole GLTF.
- `InstancedSprite` + `buildSpritesheet`:
  ```ts
  const sheet = buildSpritesheet.fromAseprite('/sprites/player.json', '/sprites/player.png')
  const meta = [{ url: '/sprites/demon.png', type: 'rowColumn', width: 8, height: 4,
    animations: [{ name: 'fly', frameRange: [0, 5] }] }] as const satisfies SpritesheetMetadata
  const builder = buildSpritesheet.from<typeof meta>(meta)   // builder.useInstancedSprite = typed hook
  ```
  Props: `spritesheet`, `count`, `playmode="FORWARD|PAUSE"`, `fps`, `billboarding`, `castShadow`,
  `autoUpdate`, `randomPlaybackOffset`, `hueShift={{h,s,v}}`, `bind:ref`.
  Hook `useInstancedSprite()` → `{ updatePosition(i, [x,y,z], [w,h]?), count, sprite, animationMap }`;
  `sprite.animation.setAt(i, name)`, `sprite.flipX.setAt`, `sprite.offset.randomizeAll()`, `sprite.update()`.
  Static atlas: `playmode="PAUSE" autoUpdate={false}` + snippet `children({ Instance })` with
  `id`, `animationName` | `frameId`, `position`, `scale`.

→ **I1–I5**.

## Lines, points, special materials

| Export                                            | Key props                                                                                                                                                                                 |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MeshLineGeometry`                                | `points` (Vector3[]), `shape="none                                                                                                                                                        | taper"` |
| `MeshLineMaterial`                                | `width`, `color`, `opacity`, `transparent`, `depthTest`, `dashArray`, `dashRatio`, `dashOffset`, `attenuate`, `scaleDown`, `alphaMap`                                                     |
| `PointsMaterial`                                  | `size`, `vertexColors`, `toneMapped`, `transparent`, `opacity`                                                                                                                            |
| `AnimatedSpriteMaterial`                          | `textureUrl`, `totalFrames`, `fps`, `delay`; or `dataUrl` + `animation`; `autoplay`, `loop`, `is={new MeshStandardMaterial()}` to light it; `bind:this` → `.play()/.pause()`              |
| `FakeGlowMaterial`                                | `glowColor` (slightly larger shell mesh)                                                                                                                                                  |
| `MeshRefractionMaterial`                          | `envMap`, `ior`, `bounces`, `aberrationStrength`, `fresnel`, `color`                                                                                                                      |
| `MeshDiscardMaterial`                             | invisible, still casts shadows                                                                                                                                                            |
| `UvMaterial`                                      | UV debug                                                                                                                                                                                  |
| `ImageMaterial`                                   | `url`, `zoom`, `radius`, `colorProcessingTexture`, `brightness`, `contrast`, `hue`, `saturation`, `lightness`, `monochromeColor/Strength`, `negative`, `alphaThreshold`, `alphaSmoothing` |
| `Wobble`                                          | `speed`, `factor`, `frequency`, `noise`, `pulse`, `drift`, `bendiness`, `axis`, `anchor`, `forceDirection`, `time`                                                                        |
| `LinearGradientTexture` / `RadialGradientTexture` | `width`, `height`, `stops=[{offset,color}]`, `startX/Y`,`endX/Y` \| `innerRadius`,`outerRadius`('auto'), plus `center/offset/repeat/rotation/wrapS/wrapT`                                 |
| `RoundedBoxGeometry`                              | `args=[w,h,d]`, `radius`                                                                                                                                                                  |
| `BackdropGeometry`                                | `length`, `segments`                                                                                                                                                                      |

→ **I6–I10**, **I7**.

## DOM & viewports

| Component                       | Props / notes                                                                                                                                     |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `HTML`                          | `transform` (CSS3D) \| screen-space, `occlude="blending"`, `geometry`, `center`, `pointerEvents="none"`, `autoRender`, `scale`, position/rotation |
| `HUD`                           | separate overlay scene; give it its own `makeDefault` camera; place with `useViewport`                                                            |
| `View`                          | `dom={element}`, optional `scene` — render into DOM rects (scroll pages, minimaps)                                                                |
| `Portal id` / `PortalTarget id` | move children across the tree                                                                                                                     |
| `AsciiRenderer`                 | `fgColor`, `bgColor`, `characters`, `options`, `autoRender`; snippet `children({ asciiEffect })`                                                  |
| `PerfMonitor`                   | FPS/draw-call overlay                                                                                                                             |

→ **U3–U5**.

## Audio

```svelte
<T.PerspectiveCamera makeDefault …><AudioListener autoResume masterVolume={muted ? 0 : 1} /></T.PerspectiveCamera>
<Audio src="/audio/music.mp3" loop autoplay volume={0.6} playbackRate={1.2} />
<PositionalAudio src="/audio/a.mp3" autoplay loop bind:ref={audio} refDistance={15}
  directionalCone={{ coneInnerAngle: 90, coneOuterAngle: 220, coneOuterGain: 0.3 }} />
```
`useAudioListener()` → `{ context }`; analyser: `audio.getOutput().connect(analyser)`.
Browsers need a gesture: `await context.resume()` on first click. → **U10**, **P7**.

## Input hooks

```ts
const keyboard = useKeyboard(() => ({ capture: true }))
keyboard.key('w')            // { pressed, justPressed, justReleased }
keyboard.on('keydown', (e) => { if (e.key.startsWith('Arrow')) e.preventDefault() })

const gamepad = useGamepad()
gamepad.button('clusterBottom')  // pressed/touched/value/justPressed/justReleased
gamepad.stick('leftStick')       // { x, y }
const { connected } = gamepad    // store; also gamepad.task
```
Button names: `clusterBottom/Right/Left/Top`, `leftBumper/rightBumper`, `leftTrigger/rightTrigger`,
`select/start/center`, `leftStickButton/rightStickButton`, `directionalTop/Bottom/Left/Right`.

```ts
const input = useInputMap(({ key, gamepadButton, gamepadAxis }) => ({
  left:   [key('a'), key('ArrowLeft'),  gamepadButton('directionalLeft'),  gamepadAxis('leftStick','x',-1)],
  right:  [key('d'), key('ArrowRight'), gamepadButton('directionalRight'), gamepadAxis('leftStick','x', 1)],
  sprint: [key('Shift'), gamepadButton('leftBumper')]
}), { keyboard, gamepad })

input.action('sprint').pressed
input.axis('left', 'right')                                  // -1..1 analog
input.vector('left', 'right', 'forward', 'back')             // Vector2
input.activeDevice.current                                   // 'keyboard' | 'gamepad'
useTask(update, { after: input.task })                       // REQUIRED ordering
```
→ **M7**, **U8–U9**.

## Render targets

```ts
const target = useFBO({ size: { width: 1024, height: 1024 }, samples: 8, minFilter: NearestFilter })
const reactive = useFBO(() => ({ size: { width: $size.width * 0.5, height: $size.height * 0.5 } }))
useTask(() => {
  const last = renderer.getRenderTarget()
  renderer.setRenderTarget(target); renderer.render(scene, otherCamera)
  renderer.setRenderTarget(last)
})
// target.texture as map / envMap / alphaMap
```
`CubeCamera` props: `resolution`, `near`, `far`, `frames`, `background`; snippet
`children({ renderTarget })` → `envMap={renderTarget.texture}`. → **R1–R2**.

## Transitions

```ts
transitions()   // once inside Canvas
const fade = createTransition((ref, { direction }) => {
  if (!isInstanceOf(ref, 'Material')) return
  ref.transparent = true
  return { duration: 1500, delay: 0, easing: cubicInOut, tick: (t) => { ref.opacity = t } }
})
```
```svelte
<T.Mesh transition={grow()}><T.MeshStandardMaterial transition={fade()} /><ShadowAlpha /></T.Mesh>
<T.Group in={global(grow)} out={global(grow)}>…</T.Group>
```
→ **I11**.

## Misc hooks

- `useTrailTexture(() => ({ size, radius, maxAge, intensity, interpolate, smoothing, minForce, ease }))`
  → `{ texture, onPointerMove, setTrail(x, y) }`. → **R11**.
- `bvh(() => options)` + `interactivity()` — accelerated raycast; `raycaster.firstHitOnly = true`;
  per-mesh opt-out `bvh={{ enabled: false }}`; options: `strategy` (`BVHSplitStrategy.SAH|CENTER|AVERAGE`),
  `maxDepth`, `maxLeafTris`, `setBoundingBox`, `indirect`, `verbose`.
- `meshBounds` — bounding-sphere raycast.