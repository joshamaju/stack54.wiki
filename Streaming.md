```svelte
<script>
  // views/home.svelte
  import Await from "stack54/components/Await";

  const wait = (ms, value) => {
    return new Promise((resolve) => {
      setTimeout(resolve, ms, value);
    });
  };
</script>

<Await let:value resolve="{wait(1000, 10)}">
    <p slot="error" let:error>{error}</p>
    <p slot="fallback">loading...</p>
    <p>{value}</p>
</Await>
```

```ts
import { renderToStream } from "stack54/render";
import Component from "./views/home.svelte";

renderToStream(Component, props);
```

> Requires node version with support for `ReadableStream`