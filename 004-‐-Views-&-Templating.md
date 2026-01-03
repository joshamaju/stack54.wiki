# Views

Views are Stack54’s replacement for traditional server-side templating engines like **pug, ejs, handlebars, or nunjucks**.

Instead of authoring templates as string-based HTML, views are written as **Svelte single-file components** and rendered on the server to static HTML and CSS.

They behave like classic templates:

* Rendered on the server
* Sent to the browser as HTML
* No automatic client-side hydration
* JavaScript is only shipped if you include it

The difference is that you get modern tooling, scoped styles, and automated asset processing without changing how you think about server-rendered pages.

---

## Mental model

If you’ve used pug, ejs, or handlebars, think of a view as:

* A server-rendered template
* With explicit data passed in
* Producing static HTML output

The key differences are:

* Templates are real components, not strings
* Inline styles are scoped and compiled
* Assets are processed, hashed, and cached
* Client-side behaviour is always opt-in

> Views are not automatically hydrated on the client.
> For client-side hydration, see [Islands](https://github.com/joshamaju/stack54/tree/main/integrations/island#readme) or Svelte’s [manual hydration APIs](https://svelte.dev/docs/client-side-component-api).

---

## What you get

As a result of this model:

* 🚀 Faster rendering from static HTML output
* 🔗 Optimised, hashed client assets
* 🏝 Scoped styles via Svelte
* 🎯 Full control over what JavaScript reaches the browser

---

## Setup

A view is a single Svelte component whose rendered output produces HTML and CSS.

To allow Stack54 to inject compiled scoped styles, you must include the `Head` component.

```svelte
<script>
  import { Head } from "stack54/components";
</script>

<html>
  <head>
    <Head />
  </head>
  <body>
    <!-- content -->
  </body>
</html>
```

---

## The `Head` component

It is responsible for:

* Injecting compiled scoped CSS
* Applying `svelte:head` declarations

If `Head` is not included, styles and head declarations will **not** be inserted.

You only need to include it once, typically in a root layout or document component.

```svelte
<!-- components/document.svelte -->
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

Usage:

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
  </svelte:fragment>

  <!-- body -->
</Document>
```

---

## Hot Reload (development)

To enable hot reload during development, include the `HotReload` component in your document head.

```svelte
<script>
  import { HotReload } from "stack54/components";
</script>

<html>
  <head>
    <HotReload />
  </head>
  <body>
    <!-- content -->
  </body>
</html>
```

This is only required in development.

---

## Build process

In traditional templating setups, you manually manage asset paths and cache busting.

Stack54 automates this by treating views as HTML documents and rewriting asset references during build.

### Step 1: Process views as HTML

Views are processed as HTML documents. Any referenced CSS or JavaScript files are compiled, minified, and hashed.

Input:

```svelte
<script>
  export let url;
</script>

<svelte:head>
  <link rel="stylesheet" href="./main.css" />
</svelte:head>

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <h1>Hello world from {url}</h1>
  </body>
</html>
```

Output:

```svelte
<script>
  export let url;
</script>

<svelte:head>
  <link rel="stylesheet" crossorigin href="/assets/main-eOhG7Zt3.css" />
</svelte:head>

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="stylesheet" crossorigin href="/assets/style-BDpUSt54.css" />
  </head>
  <body>
    <h1>Hello world from {url}</h1>
  </body>
</html>
```

### Step 2: Serve optimised assets

All assets are hashed, cached, and optimised for production.
Only the files you explicitly referenced are included in the output.

---

## Rendering

Rendering works the same way you would render a traditional template, except views are compiled components instead of string templates.

```ts
import { renderToString, renderToStream } from "stack54/render";
import Home from "./views/home.svelte";

renderToString(Home, props);
// or
renderToStream(Home, props);
```

---

## Utilities

### Locals

Locals allow you to pass shared server-side state into views, similar to locals in Express or template context in traditional engines.

```ts
app.use((req, res, next) => {
  res.locals.user = { name: "Joshua" };
  next();
});

app.get("/", (req, res) => {
  res.render("home", { url: req.url });
});
```

Access locals inside a view:

```svelte
<script>
  import { getLocals } from "stack54/locals";

  const locals = getLocals();

  export let url;
</script>

<h1>Username: {locals.user.name}</h1>
```

---

## Environment variables

### Private

Private environment variables are only available during server-side rendering, including inside views.

### Public

Public environment variables are available during SSR and in client-side scripts.
They must be prefixed with `PUBLIC_`.

See [Environment variables](./006-%E2%80%90-Environment-variables) for more.

---

# Templating

Stack54 replaces traditional server-side templating engines (pug, ejs, handlebars) with **Svelte**.

There is no custom syntax or DSL. Templates follow standard Svelte semantics and are rendered on the server.

For template syntax, directives, and component authoring, see the official Svelte documentation:
[https://svelte.dev/docs/basic-markup](https://svelte.dev/docs/basic-markup)