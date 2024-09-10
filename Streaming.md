## Streaming

```svelte
<script>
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

> Requires node version with support for `ReadableStream`