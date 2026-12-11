# @threlte/gltf (CLI)

Optimizes a model **and** generates a typed Svelte component.

```bash
npx @threlte/gltf@latest model.glb --types --root /models/ --output src/lib/Model.svelte
```
Put the (transformed) model into `static/models/…` so it matches `--root`.

## Flags

| Flag                                | Meaning                                    |
| ----------------------------------- | ------------------------------------------ |
| `--types` (`-t`)                    | TS types for nodes/materials               |
| `--root /models/`                   | URL root the component loads from          |
| `--output <path>`                   | component path                             |
| `--printwidth 120`, `--precision 2` | generated-code formatting                  |
| `--draco true`                      | Draco compression (load with `useDraco()`) |
| `--transform`                       | meshopt transform (smaller file)           |
| `--resolution 1024`                 | max texture size                           |
| `--simplify`                        | simplify geometry                          |
| `--weld 0.001`                      | weld vertices before simplify              |
| `--ratio 0.0075`                    | simplify target ratio                      |
| `--error 1e-9`                      | simplify error tolerance                   |

Real-world invocations:
```bash
npx @threlte/gltf@3.0.5 public/models/RobotExpressive.glb --types --root /models/ --output src/Robot.svelte
npx @threlte/gltf@1.0.0-next.13 duck.glb --root /models/ --types --draco true --transform \
  --resolution 1024 --simplify --weld 0.001 --ratio 0.0075 --error 1e-9
```

## Generated component shape

```svelte
<Model position={[0,0,0]} scale={1} action="Walking" oncreate={(ref) => ref.lookAt(0,0,0)}>
  {#snippet fallback()}Loading…{/snippet}
  {#snippet error({ error })}{error.message}{/snippet}
</Model>
```
Internals: `useGltf<GLTFResult>(url, { dracoLoader })`, `<T.Mesh geometry={nodes.X.geometry}
material={materials.Y} />` tree, `useGltfAnimations` when clips exist, root `<T.Group dispose={false}>`,
`SkeletonUtils.clone` per instance for skinned meshes. → recipe **M5**.

## Choosing an approach

- Just display a model → `<GLTF url="…" />` (**M1**).
- Typed node/material access → `useGltf<GLTFResult>()` (**M2**).
- Many placements / shipping size → CLI with `--draco`/`--transform`/`--simplify`, then
  `<InstancedMeshes meshes={gltf.nodes}>` (**I2**).