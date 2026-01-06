# Environment variables

Stack54 exposes environment variables to your server code using `import.meta.env`.

Code that runs on the **server** can access both private and public environment variables.

Code that runs in the **browser** can only access environment variables explicitly marked as public using the `PUBLIC_` prefix (or a custom prefix defined via `env.publicPrefix`).

---

## Public vs private

### Public

* Prefixed with `PUBLIC_`
* Available during server-side rendering
* Available in client-side scripts

```env
PUBLIC_GOOGLE_MAPS_API_KEY=your_api_key
```

### Private

* No prefix
* Available only during server-side rendering
* Never available to client-side scripts

```env
DB_PASSWORD=foo_bar
```

---

## Client-side usage

Client-side code can only access public environment variables.

```html
<script type="module">
  console.log(import.meta.env.PUBLIC_GOOGLE_MAPS_API_KEY);
</script>
```

Attempting to access private variables in client code will fail.

---

## Server-side usage

Server code can access both public and private environment variables.

```ts
console.log(import.meta.env.DB_PASSWORD);
console.log(import.meta.env.PUBLIC_GOOGLE_MAPS_API_KEY);
```

---

## In views

Views run during server-side rendering and therefore have access to **both** private and public environment variables.

This makes it possible to accidentally expose private values if you render them into the HTML output.

> **Be careful**
> Any environment variable referenced in a view can end up in the rendered HTML.

### Example

```svelte
<script lang="ts">
  import Document from "./components/document.svelte";

  const privateEnv = import.meta.env.DB_PASSWORD;
  const publicEnv = import.meta.env.PUBLIC_GOOGLE_MAPS_API_KEY;
</script>

<Document>
  <main>
    <!-- ❌ This exposes a private environment variable -->
    <p>{privateEnv}</p>

    <!-- ✅ This is safe -->
    <p>{publicEnv}</p>

    <script type="module">
      console.log(import.meta.env.PUBLIC_GOOGLE_MAPS_API_KEY);
    </script>
  </main>
</Document>
```

### Rule of thumb

* Use private environment variables **only in server code**
* Treat views like dumb templates
* Only expose values you are comfortable shipping to the browser

---

## Custom public prefix

You can configure a custom prefix for public environment variables:

```ts
export default defineConfig({
  env: {
    publicPrefix: "PUBLIC_"
  }
});
```

---

## Further reading

Stack54’s environment variable behaviour follows Vite semantics.

See the official Vite documentation for more details:
[https://vite.dev/guide/env-and-mode](https://vite.dev/guide/env-and-mode)
