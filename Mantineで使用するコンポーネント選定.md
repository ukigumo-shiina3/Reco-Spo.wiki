## コンテナ

### Container

- [Container | Mantine](https://mantine.dev/core/container/)  

```tsx
import { Container } from '@mantine/core';

function Demo() {
  return (
    <>
      <Container>
        Default container
      </Container>

      <Container size="xs" px="xs">
        xs container with xs horizontal padding
      </Container>

      <Container size={200} px={0}>
        200px container with 0px horizontal padding
      </Container>
    </>
  );
}
```


Name|Type|Description|
:-:|:-|:-|
|fluid|boolean|If fluid is set to true, size prop is ignored and Container always take 100% of width
size|number | "xs"  "sm" "md" "lg" "xl"|Predefined container max-width or number for max-width in px
sizes|Record<MantineSize, number>|Container sizes

```tsx
<Container
  className="your-class-name"
  style={{ marginTop: 10 }}
  sx={(theme) => ({
    backgroundColor: theme.colors.gray[0],
    '&:hover': {
      backgroundColor: theme.colors.gray[1],
    },
  })}
/>
```
