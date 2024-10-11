Templates are svelte components, but you should think of them as plain HTML files with better DX, `island`s as an exception.

Template files are single file components, self contained static markup and scoped style. Hence, the rendered output produces static HTML and CSS. To enable inserting the compiled CSS we provide a `Head` component that takes care of that i.e

```svelte
<script>
  import { Head } from "stack54/components";
</script>

<html>
  <head>
    <Head />
  </head>
  <body></body>
</html>
```

The `Head` component also facilitates other stack54 features like islands, streaming and also calls to

```svelte
<svelte:head>
  <link rel="stylesheet" href="./path.css" />
</svelte:head>
```

Not including the `Head` component means that styles and calls to `svelte:head` are not inserted into your rendered template. You only need to include it once, which can be done in a root component that wraps the rest of your application. i.e

```svelte
components/document.svelte
<script>
  import { Head } from "stack54/components";
</script>

<html>
  <head>
    <slot name="head" />
    <Head />
  </head>
  <body>
    <slot />
  </body>
</html>
```

some where else

```svelte
<script>
  import Document from "../components/document.svelte";
</script>

<svelte:head>
  <link rel="stylesheet" href="./path.css" />
</svelte:head>

<Document>
  <svelte:fragment slot="head">
    <title>Application title</title>
  </svelte:head>

  <!-- body -->
</Document>
```

## Environment variables

### Private

Private environment variables are only available to code that runs in your server, which includes your templates, because they are rendered on the server.

### Public

Public environment variables are available both in server and client code, client code meaning `script` tags.