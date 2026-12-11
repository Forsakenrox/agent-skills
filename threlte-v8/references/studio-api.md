# @threlte/studio

Dev-time inspector/editor inside the running app.

```svelte
<script>
  import { Canvas } from '@threlte/core'
  import { Studio } from '@threlte/studio'
  import Scene from './Scene.svelte'
</script>

<Canvas>
  <Studio transient>   <!-- transient: edits NOT written back to code -->
    <Scene />
  </Studio>
</Canvas>
```
Name objects (`<T.Mesh name="Box">`) so the hierarchy is readable.
Persisting edits back to source requires the Studio Vite plugin — see
https://threlte.xyz/docs (Studio section) for the current setup.

## StaticState — editable app config

```svelte
<script lang="ts">
  import { StaticState } from '@threlte/studio'
  import { useStaticState } from '@threlte/studio/extensions'

  const ext = useStaticState()
  ext.enableEditor()

  class SceneConfig extends StaticState {
    /**
     * @min 1.5
     * @max 5
     */
    gap = $state(2)
    color = $state('#fe3d00')
    opacity = $state(1)
    showBox = $state(true)
    directionalLightIntensity = $state(2.7)
  }
  const config = new SceneConfig()
</script>

<T.DirectionalLight position={[3, 10, 7]} intensity={config.directionalLightIntensity} />
{#if config.showBox}<Box />{/if}
<Sphere position={[config.gap, 0, 0]} />
```
- JSDoc `@min` / `@max` on `$state` fields ⇒ sliders.
- Share config by exporting the class from `config.svelte.ts` and `new SceneConfig()` in each
  component (state is shared static state).

→ recipe **X13**.