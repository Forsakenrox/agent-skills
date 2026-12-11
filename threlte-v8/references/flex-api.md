# @threlte/flex

Yoga flexbox in 3D. Use an **OrthographicCamera** + `NoToneMapping` for pixel-accurate UI.

```svelte
<script lang="ts">
  import { Canvas, T } from '@threlte/core'
  import { Flex, Box } from '@threlte/flex'
  import { NoToneMapping } from 'three'
</script>

<Canvas toneMapping={NoToneMapping}>
  <T.OrthographicCamera makeDefault position={[0, 0, 1000]} near={44} far={4400}
    oncreate={(r) => r.lookAt(0, 0, 0)} />
  <Flex width={300} height={300} gap={20} padding={20} justifyContent="Center" alignItems="Stretch">
    <Box width={44} height={44}>
      <T.Mesh><T.PlaneGeometry args={[44, 44]} /><T.MeshBasicMaterial color="yellow" /></T.Mesh>
    </Box>
    <Box width="auto" height="auto" flex={1}>
      {#snippet children({ width, height })}
        <T.Mesh><T.PlaneGeometry args={[width, height]} /><T.MeshBasicMaterial color="blue" /></T.Mesh>
      {/snippet}
    </Box>
  </Flex>
</Canvas>
```

## Props (Flex and Box; Box is itself a flex container)

| Prop                       | Values                                                                                               |
| -------------------------- | ---------------------------------------------------------------------------------------------------- |
| `width` / `height`         | number \| `'auto'` \| `'100%'`                                                                       |
| `flex`                     | number (grow weight)                                                                                 |
| `flexDirection`            | `'Row'` (default) \| `'Column'`                                                                      |
| `justifyContent`           | `'FlexStart'` \| `'Center'` \| `'FlexEnd'` \| `'SpaceBetween'` \| `'SpaceAround'` \| `'SpaceEvenly'` |
| `alignItems` / `alignSelf` | `'FlexStart'` \| `'Center'` \| `'FlexEnd'` \| `'Stretch'`                                            |
| `gap`, `padding`           | number                                                                                               |
| `order`                    | number                                                                                               |
| `class`, `classParser`     | see below                                                                                            |

Children snippet receives computed `{ width, height }` → build geometry from them.
Layering trick: `position.z={depth * 20}` + `renderOrder={depth}`.

## Classes

```svelte
<script>import { tailwindParser } from '@threlte/flex'</script>
<Flex width={300} height={300} classParser={tailwindParser} class="gap-10 p-10 flex-col">
  <Box class="h-44 w-44">…</Box>
  <Box class="flex-1 w-auto h-full items-stretch justify-evenly">…</Box>
</Flex>
```
Utilities used in practice: `h-*`, `w-*` (`h-full`, `w-auto`), `flex-1`, `flex-col`, `gap-*`, `p-*`,
`pl-*`, `pr-*`, `items-*`, `justify-*`. Numbers are pixels.

```ts
import { createClassParser } from '@threlte/flex'
const classParser = createClassParser((string, props) => {
  for (const cls of string.split(' ')) {
    if (cls === 'container') { props.flexDirection = 'Row'; props.gap = 10; props.padding = 10 }
    if (cls === 'item') { props.width = 'auto'; props.height = 'auto'; props.flex = 1 }
  }
  return props
})
```

## useReflow

Text loads async → relayout on sync so boxes size correctly:
```svelte
<script>import { useReflow } from '@threlte/flex'</script>
const reflow = useReflow()
<Text font="/fonts/inter.ttf" {text} onsync={reflow} />
```

→ recipes **U6** (window chrome + paged grid), **U7** (custom parser).