- [x] 🚀 Significantly faster rendering
- [x] 🔗 Optimised client assets
- [x] 🏝 Scoped styles

Templates are svelte components, but you should think of them as plain HTML files which you can sprinkle client side Javascript for interactivity.

## Build

We perform a two step build for production. The first step treats your svelte templates as plain HTML files, processes your CSS and Javascript. So the following markup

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
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <h1>Hello world from {url}</h1>
  </body>
</html>
```

becomes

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
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link crossorigin rel="stylesheet" href="/assets/style-BDpUSt54.css" />
  </head>
  <body data-svelte-h="svelte-1wydf82">
    <h1>Hello world from {url}</h1>
  </body>
</html>
```

Your assets hashed and minified, optimised for production.

## Rendering

### Direct

```ts
import { renderToString, renderToStream } from "stack54/render";
import Home from "./views/home.svelte";

// ...

renderToString(Home, props);
// or streaming
renderToStream(Home, props);
```

### Dynamic

```ts
import { makeFactory, resolveComponent } from "stack54/render";

const components = import.meta.glob("./views/**/*.svelte");

const render = makeFactory((name) => {
  return resolveComponent(`./views/${name}.svelte`, components);
});

render("home");
```
---

## Utilities

The following utility functions work irrespective of your framework of choice

### Locals

```ts
app.use((req, res, next) => {
  res.locals.user = { name: "Joshua" };
});

app.get("/", (req, res) => {
  res.render("home", { url: req.url });
});
```

```ts
// home.svelte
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

Private environment variables are only available to code that runs during SSR, which includes your templates.

### Public

Public environment variables are available both during SSR and in client code (scripts).