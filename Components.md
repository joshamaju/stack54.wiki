stack54 ships with default components.

## Components

- Head
- HotReload
- ClientOnly
- Await

### Usage

```svelte
<script>
  import {Head} from "stack54/components";
</script>
```

> Await should be imported differently

```svelte
<script>
  import Await from "stack54/components/Await";
</script>
```
---

Use `Head` if you have component styles and `svelte:head` tags, so they get included in your document head
