---
name: threlte-v8
description: Work with the Threlte v8 framework (Svelte + Three.js) — @threlte/core, @threlte/extras, @threlte/flex, @threlte/rapier, @threlte/theatre, @threlte/studio, @threlte/xr and CLI @threlte/gltf. Use when creating 3D scenes in Svelte, working with <Canvas>/<T> components, loading GLTF models, Rapier physics, Theatre.js animation, Threlte Studio, WebXR (VR/AR), flexbox-layouts in 3D, and model optimization.
---

# Threlte v8 Skill

Comprehensive skill for working with the Threlte v8 framework — a declarative Svelte framework for 3D graphics built on Three.js.

## Package Overview

Threlte v8 consists of several packages, each responsible for its own domain:

### 🎯 @threlte/core
**The core framework package.** Provides base functionality:
- [`<Canvas>`](references/core-api.md#canvas) - root component for creating a 3D scene
- [`<T>`](references/core-api.md#t-component) - universal component for any Three.js objects
- Hooks for state and lifecycle management
- Plugin system for extending functionality

### 🎨 @threlte/extras
**Additional components and utilities:**
- [`<GLTF>`](references/extras-api.md#gltf) - loading 3D models with compression support
- [`<OrbitControls>`](references/extras-api.md#orbitcontrols) - mouse camera controls
- [`<InstancedMesh>`](references/extras-api.md#instancedmesh) - performance optimization
- [`interactivity`](references/extras-api.md#interactivity-plugin) - mouse and touch events
- Audio components, environment, visual effects

### 📐 @threlte/flex
**Flexbox layout in 3D space:**
- [`<Flex>`](references/flex-api.md#flex) and [`<Box>`](references/flex-api.md#box) - creating layouts
- Tailwind CSS class support
- Hooks for measuring dimensions and reflow

### ⚛️ @threlte/rapier
**Physics powered by Rapier:**
- [`<World>`](references/rapier-api.md#world) - physics world
- [`<RigidBody>`](references/rapier-api.md#rigidbody) and [`<Collider>`](references/rapier-api.md#collider) - physical bodies
- Joint system for connecting objects
- Collision groups for managing interactions

### 🎬 @threlte/theatre
**Theatre.js integration for animation:**
- [`<Theatre>`](references/theatre-api.md#theatre) - wrapper for quick start
- [`<Project>`](references/theatre-api.md#project), [`<Sheet>`](references/theatre-api.md#sheet) - organizing animations
- [`<Sequence>`](references/theatre-api.md#sequence) - playback control
- [`<SheetObject>`](references/theatre-api.md#sheetobject) - editing objects in studio

### 🛠️ @threlte/studio
**Visual scene editor:**
- [`<Studio>`](references/studio-api.md#studio) - GUI for inspection and editing
- Extension system for custom tools
- Change synchronization with code via Vite plugin

### 🥽 @threlte/xr
**WebXR support (VR/AR):**
- [`<XR>`](references/xr-api.md#xr) - preparing the scene for XR session
- [`<Controller>`](references/xr-api.md#controller) and [`<Hand>`](references/xr-api.md#hand) - controllers and hands
- Plugins for teleport, pointer and touch controls
- Hooks for working with XR state

### 🔧 @threlte/gltf (CLI tool)
**GLTF model optimization:**
- Converting models into declarative Svelte components
- Compression up to 70-90% size reduction
- Automatic texture and geometry optimization

## Quick Start

### Installing the base package

```bash
npm install @threlte/core three @types/three
```

### Minimal example

```svelte
<script lang="ts">
  import { Canvas } from '@threlte/core'
  import Scene from './Scene.svelte'
</script>

<Canvas>
  <Scene />
</Canvas>
```

```svelte
<!-- Scene.svelte -->
<script lang="ts">
  import { T } from '@threlte/core'
</script>

<T.PerspectiveCamera
  position={[10, 10, 10]}
  oncreate={(ref) => ref.lookAt(0, 0, 0)}
/>

<T.Mesh>
  <T.BoxGeometry args={[1, 1, 1]} />
  <T.MeshBasicMaterial color="red" />
</T.Mesh>
```

## Core Concepts

### 1. The `<T>` component — universal tool

The [`<T>`](references/core-api.md#t-component) component allows using **any Three.js object** as a Svelte component:

```svelte
<!-- Two equivalent approaches -->
<T.Mesh>
  <T.BoxGeometry />
  <T.MeshBasicMaterial color="red" />
</T.Mesh>

<!-- Or via the 'is' prop -->
<script>
  import { Mesh, BoxGeometry, MeshBasicMaterial } from 'three'
</script>

<T is={Mesh}>
  <T is={BoxGeometry} />
  <T is={MeshBasicMaterial} color="red" />
</T>
```

### 2. Automatic attachment (attach)

Geometries and materials are automatically attached to the parent object:

```svelte
<T.Mesh>
  <!-- Automatically attach="geometry" -->
  <T.BoxGeometry />
  
  <!-- Automatically attach="material" -->
  <T.MeshBasicMaterial color="red" />
</T.Mesh>
```

### 3. Reactive props

Any property of a Three.js object can be used as a reactive prop:

```svelte
<script>
  let position = $state([0, 1, 0])
  let rotation = $state(0)
</script>

<T.Mesh {position} rotation.y={rotation}>
  <T.BoxGeometry />
  <T.MeshBasicMaterial color="red" />
</T.Mesh>
```

### 4. Hooks for render loop management

Use [`useTask`](references/core-api.md#usetask) to execute code every frame:

```svelte
<script>
  import { useTask } from '@threlte/core'
  
  let mesh = $state.raw()
  
  useTask((delta) => {
    if (!mesh) return
    mesh.rotation.y += delta * 0.5
  })
</script>

<T.Mesh bind:ref={mesh}>
  <T.BoxGeometry />
  <T.MeshStandardMaterial />
</T.Mesh>
```

### 5. Loading assets

Use [`useLoader`](references/core-api.md#useloader) to load any Three.js resources:

```svelte
<script>
  import { useLoader } from '@threlte/core'
  import { TextureLoader } from 'three'
  
  const texture = useLoader(TextureLoader).load('path/to/texture.png')
</script>

<T.Mesh>
  <T.BoxGeometry />
  <T.MeshStandardMaterial map={$texture} />
</T.Mesh>
```

## Skill Documentation Structure

All API details are available in the reference materials:

- **[core-api.md](references/core-api.md)** - Framework core (Canvas, T, hooks, utilities)
- **[extras-api.md](references/extras-api.md)** - Additional components and plugins
- **[flex-api.md](references/flex-api.md)** - Flexbox layouts in 3D
- **[rapier-api.md](references/rapier-api.md)** - Rapier physics
- **[theatre-api.md](references/theatre-api.md)** - Animation with Theatre.js
- **[studio-api.md](references/studio-api.md)** - Visual Studio editor
- **[xr-api.md](references/xr-api.md)** - WebXR (VR/AR) support
- **[gltf-tool.md](references/gltf-tool.md)** - CLI tool for model optimization

## Usage Recommendations

### When to use each package:

1. **Start with `@threlte/core`** — base functionality for any 3D scene
2. **Add `@threlte/extras`** — when you need ready-made solutions (model loading, camera controls)
3. **Use `@threlte/flex`** — for creating adaptive layouts in 3D space
4. **Connect `@threlte/rapier`** — when physics and collisions are needed
5. **Integrate `@threlte/theatre`** — for complex animation with visual editing
6. **Add `@threlte/studio`** — for creating visual programming tools
7. **Use `@threlte/xr`** — for VR/AR applications

### Best Practices:

✅ **Always wrap the scene in `<Canvas>`** — it is the root component  
✅ **Use `makeDefault` for cameras** — otherwise the scene won't render through your camera  
✅ **Apply the `interactivity` plugin** — for mouse/touch events on objects  
✅ **Cache loaded assets** — use `useLoader` instead of creating loaders directly  
✅ **Optimize with `<InstancedMesh>`** — when rendering many identical objects
✅ **Use TypeScript** — Threlte is fully typed
⚠️ **All Three.js objects must go through `<T.X>`** — lowercase tags (`<mesh>`, `<ambientLight>`) become native HTML elements in Svelte, not Three.js instances. This silently breaks `attach` and pierced props at runtime (e.g., `"Cannot resolve property path 'shadow.camera': 'shadow' is undefined"`). Use `<T.Mesh>`, `<T.DirectionalLight>` etc., or register custom classes via `extend()`.

## Common Tasks

### Creating a basic scene
→ [core-api.md](references/core-api.md#canvas) + [core-api.md](references/core-api.md#t-component)

### Loading a 3D model
→ [extras-api.md](references/extras-api.md#gltf) or [gltf-tool.md](references/gltf-tool.md)

### Adding physics
→ [rapier-api.md](references/rapier-api.md#world)

### Collectible items / pickup on touch (coins, gems)
→ [rapier-api.md](references/rapier-api.md#pickup-pattern-collect-items-on-touch) — sensor colliders fire against ALL overlapping bodies; filter by `event.targetRigidBody.userData` or use `<CollisionGroups>`

### Camera controls
→ [extras-api.md](references/extras-api.md#orbitcontrols) or [extras-api.md](references/extras-api.md#cameracontrols)

### Object animation
→ [core-api.md](references/core-api.md#usetask) for simple animation  
→ [theatre-api.md](references/theatre-api.md#getting-started) for complex animation

### VR/AR application
→ [xr-api.md](references/xr-api.md#getting-started)

### Performance optimization
→ [extras-api.md](references/extras-api.md#instancedmesh) for instancing  
→ [gltf-tool.md](references/gltf-tool.md) for model optimization

## Resources

- **Official documentation**: https://threlte.xyz/docs
- **GitHub**: https://github.com/threlte/threlte
- **Discord**: Threlte Community
- **Three.js documentation**: https://threejs.org/docs/

---

**Skill version**: 1.0  
**Compatibility**: Threlte v8, Svelte 5, Three.js r163+  
**Last updated**: 2026-12-09