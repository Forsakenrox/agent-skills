# @threlte/flex — Flexbox Layouts in 3D

The `@threlte/flex` package uses the [Yoga](https://yogalayout.com/) engine (flexbox spec implementation) for creating layouts in 3D space. Especially useful in XR, where DOM is not available.

## Installation

```bash
npm install @threlte/flex
```

---

## `<Flex>` — root container

Creates the root Yoga node and context for all child `<Box>` elements. Analogous to `display: flex` in CSS. **Since there's no viewport to fill, the container size must be set explicitly** via props `width` and `height`.

```svelte
<script lang="ts">
  import { Flex } from '@threlte/flex'
</script>

<Flex width={100} height={100}>
  <!-- children -->
</Flex>
```

### `<Flex>` props (and `<Box>`)

| Prop                                                | Type                                                                                       | Description                                    |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------- |
| `width` / `height`                                  | `number \| 'auto' \| \`${number}%\``                                                       | Size (required for `<Flex>`)                   |
| `minWidth`/`maxWidth`/`minHeight`/`maxHeight`       | `number \| \`${number}%\``                                                                 | Constraints                                    |
| `flexDirection`                                     | `'Column' \| 'ColumnReverse' \| 'Row' \| 'RowReverse'`                                     | Direction                                      |
| `justifyContent`                                    | `'FlexStart' \| 'Center' \| 'FlexEnd' \| 'SpaceBetween' \| 'SpaceAround' \| 'SpaceEvenly'` | Main axis alignment                            |
| `alignItems` / `alignSelf` / `alignContent`         | `'Auto' \| 'FlexStart' \| 'Center' \| 'FlexEnd' \| 'Stretch' \| 'Baseline' \| ...`         | Cross axis alignment                           |
| `flexWrap`                                          | `'NoWrap' \| 'Wrap' \| 'WrapReverse'`                                                      | Wrapping                                       |
| `flex`, `flexGrow`, `flexShrink`, `flexBasis`       | `number` / `number \| 'auto' \| \`${number}%\``                                            | Element flexibility                            |
| `padding*`, `margin*`, `gap`, `gapColumn`, `gapRow` | `number \| \`${number}%\`` (margin also `'auto'`)                                          | Spacing and gaps                               |
| `top`, `right`, `bottom`, `left`                    | `number \| \`${number}%\``                                                                 | Positioning                                    |
| `aspectRatio`                                       | `number`                                                                                   | Aspect ratio                                   |
| `order`                                             | `number`                                                                                   | Flex element order (default — insertion order) |
| `class`                                             | `string`                                                                                   | Classes, resolved by `classParser` on `<Flex>` |

### Additional props only on `<Flex>`

| Prop          | Type                     | Description                                                                                                   |
| ------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `reflowStage` | `Stage`                  | Stage for layout reflow                                                                                       |
| `plane`       | `FlexPlane`              | Layout plane: `'xy'` (default), `'yz'`, `'xz'`                                                                |
| `direction`   | `keyof typeof Direction` | Layout direction (LTR/RTL)                                                                                    |
| `scaleFactor` | `number`                 | Yoga computation precision (integers × scaleFactor). Default 1000; increase to 10000/100000 for large layouts |
| `classParser` | `ClassParser`            | Class parser (e.g. `tailwindParser`)                                                                          |

### `reflow` event

```svelte
<Flex onreflow={({ width, height }) => console.log(width, height)}>
```

Fires after each reflow with the final width/height.

---

## `<Box>` — flex element

Flexbox item; can be a child of `<Flex>` or another `<Box>` (nested layouts). **Each `<Box>` is itself a flex container.**

```svelte
<Flex width={100} height={100}>
  <Box>
    <Plane width={20} height={20} />
  </Box>
</Flex>
```

### Content sizing (important!)

`<Box>` manages **positions**, but not content sizes — `@threlte/flex` doesn't know about the inner content's sizing mechanisms. If `<Box>` has no width/height set, bounding box is used; final dimensions may differ from specified ones. Get computed dimensions in three ways:

**1. Snippet props `width` / `height`:**

```svelte
<Box width="auto" height="auto" flex={1}>
  {#snippet children({ width, height })}
    <Plane {width} {height} />
  {/snippet}
</Box>
```

**2. Hook `useDimensions()` in a child component:**

```svelte
<script>
  import { useDimensions } from '@threlte/flex'
  const { width, height } = useDimensions() // CurrentWritable stores
</script>

<T.Mesh scale.x={$width} scale.y={$height}>
```

**3. `reflow` event:**

```svelte
<Box onreflow={({ width, height }) => console.log(width, height)} />
```

### Manual reflow

Reflow happens automatically when: `<Flex>`/`<Box>` props change, `<Box>` mount/unmount. For cases where content size changes later (e.g. model or text loaded), use snippet prop `reflow`:

```svelte
<Box>
  {#snippet children({ reflow })}
    <Text text="Hello World" onsync={reflow} />
  {/snippet}
</Box>
```

Or hook [`useReflow()`](#usereflow) in a deeply nested component.

### Container alignment — `<Align>` from extras

```svelte
<Align y={1}>
  {#snippet children({ align })}
    <Flex width={100} height={100} onreflow={align}>
      <!-- ... -->
    </Flex>
  {/snippet}
</Align>
```

---

## Hooks

### `useDimensions`

Returns computed width and height of `<Flex>` or `<Box>` as CurrentWritable stores. Use in a **direct child** of the corresponding component:

```svelte
<!-- Model.svelte — child of <Box> -->
<script>
  import { useDimensions } from '@threlte/flex'
  const { width, height } = useDimensions()
</script>

<T.Mesh scale.x={$width} scale.y={$height}>
  <T.BoxGeometry />
</T.Mesh>
```

### `useReflow`

Manual reflow request (e.g. when `<Text>` finished syncing or model loaded, and snippet prop is unavailable due to composition). Calls are limited to one frame — safe to call from multiple components:

```svelte
<script>
  import { Text } from '@threlte/extras'
  import { useReflow } from '@threlte/flex'

  let { text } = $props()
  const reflow = useReflow()
</script>

<Text {text} onsync={() => reflow()} />
```

---

## Class parsers — CSS-like syntax

### `tailwindParser` (ready-made)

```svelte
<script lang="ts">
  import { Flex, Box, tailwindParser } from '@threlte/flex'
</script>

<Flex
  width={300}
  height={300}
  classParser={tailwindParser}
  class="flex-col items-center justify-center gap-10 p-10"
>
  <Box class="h-full w-100 shrink-0">...</Box>
  <Box class="flex-1">...</Box>
</Flex>
```

**Differences from Tailwind:**
- Numbers are interpreted as Three.js units: `gap-10` → gap = 10 units.
- Any values without brackets: `gap-17.5`, `p-56%`.

Supported classes (excerpt): `flex-row|col|row-reverse|col-reverse`, `flex-wrap*`, `justify-start|end|center|between|around|evenly`, `items-*`, `content-*`, `gap-{v}`, `gap-x/y-{v}`, `grow-{v}`, `shrink-{v}`, `basis-{auto|full|%|number}`, as well as sizes/spacing (`w-`, `h-`, `p-`, `m-` etc.).

### `createClassParser` (custom)

```ts
import { createClassParser } from '@threlte/flex'

const classParser = createClassParser((string, props) => {
  const classNames = string.split(' ')
  for (const className of classNames) {
    switch (className) {
      case 'container':
        props.flexDirection = 'Row'
        props.justifyContent = 'Center'
        props.alignItems = 'Stretch'
        props.gap = 10
        props.padding = 10
        break
      case 'item':
        props.width = 'auto'
        props.height = 'auto'
        props.flex = 1
    }
  }
  return props
})
```

Then: `<Flex classParser={classParser}>` and `class="container"` on children.

---

## Nested layouts

Each `<Box>` is a flex container; nest for complex structures (padding, margin, gap at any level):

```svelte
<Flex width={100} height={100} flexDirection="Column" justifyContent="SpaceEvenly">
  <Box width="auto" height="auto" flex={1} padding={20} margin={20} gap={20}>
    {#snippet children({ width, height })}
      <Plane color="orange" {width} {height} depth={1} />
      <Box height="auto" flex={1}>
        {#snippet children({ width, height })}
          <Plane color="blue" {width} {height} depth={2} />
        {/snippet}
      </Box>
    {/snippet}
  </Box>
</Flex>
```

---

## Common Mistakes

1. **`width`/`height` not set on `<Flex>`** — no viewport, container must get explicit size.
2. **Expecting automatic content resize** — `<Box>` doesn't know inner content dimensions; use snippet props / `useDimensions` / `reflow`.
3. **No reflow after async loading** (model, text) — call `reflow()` from snippet prop or `useReflow` hook.
4. **Large layouts with inaccuracies** — increase `scaleFactor` (Yoga computes with integers).