# @threlte/theatre

Workflow: **edit in Studio → export `state.json` → ship `<Theatre config={{ state }}>`.**

## Quick start

```svelte
<!-- App.svelte -->
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import { Theatre, Sequence } from '@threlte/theatre'
  import Scene from './Scene.svelte'
  import state from './state.json'
</script>

<div>
  <Canvas>
    <Theatre config={{ state }}>
      <Sequence autoplay iterationCount={Infinity}><Scene /></Sequence>
    </Theatre>
  </Canvas>
</div>
<style>div { height: 100%; }</style>
```

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
  import { SheetObject } from '@threlte/theatre'
</script>

<SheetObject key="Box">
  {#snippet children({ Transform, Sync, select, deselect })}
    <Transform>
      <T.Mesh castShadow onclick={select} onpointermissed={deselect}>
        <T.BoxGeometry />
        <T.MeshStandardMaterial color="#ff3e00"><Sync color /></T.MeshStandardMaterial>
      </T.Mesh>
    </Transform>
  {/snippet}
</SheetObject>
```
- `Transform` wraps the object you keyframe (position/rotation/scale).
- `<Sync color emissive intensity roughness metalness opacity side … />` marks animatable props.
  For a material ref: `{#snippet children({ ref })}<Sync type={ref} color … />{/snippet}`.
- `select` / `deselect` hook into the studio selection.

## Explicit structure

```svelte
<script>import { Project, Sheet, Sequence, Studio } from '@threlte/theatre'</script>
<Studio />                                <!-- theatre studio UI, dev only -->
<Project config={{ state }}>
  <Sheet>                                 <!-- id="…" for named sheets -->
    <Sequence bind:sequence bind:playing bind:position bind:play bind:pause
      autoplay iterationCount={3} direction="alternate" delay={1000} rate={1} />
    <Scene />
  </Sheet>
</Project>
```
`direction`: `'normal' | 'reverse' | 'alternate' | 'alternateReverse'`.

## useSequence

```ts
const { position, playing, length, play, pause, config } = useSequence()
config({ iterationCount: Infinity, rate: 0.3 })
$playing ? pause() : play()
$position = $position + delta * $length      // scrub
```

## Animating DOM

```ts
const sheetObjectAction = createSheetObjectAction()
```
```svelte
<button use:sheetObjectAction={{
  key: 'button',
  props: { x: 0, y: 0, bold: false },
  callback: (node, { x, y, bold }) => {
    node.style.transform = `translateX(${x}px) translateY(${y}px)`
    node.style.fontWeight = bold ? 'bold' : 'normal'
  }
}}>Click me</button>
```

→ recipes **X10** (quickstart + Sync + select), **X11** (playback UI + scrub), **X12** (DOM action).