We use [svelte](https://svelte.dev/docs/svelte-components) as our view engine. This makes it easy to build user interfaces as components instead of partials and layouts of traditional templating languages.

The advantage this has over the traditional approach is that your templates are compiled at build time instead of runtime, which means you don't have to think about template caching to avoid compiling templates for every request. Your templates are compiled to plain strings which is very fast to render.

### Workflow

We perform a two step build in production (`stack54 build`). The first process treats your svelte templates as plain HTML files, processes your css and Javascript. So the following markup

```svelte
<script>
  export let request_url;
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
    <h1>Hello world from {request_url}</h1>
  </body>
</html>
```

becomes

```svelte
<script>
  export let request_url;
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
    <h1>Hello world from {request_url}</h1>
  </body>
</html>
```

Your assets hashed and minified, optimised for production.

## Utilities

The following utility functions work irrespective of your framework of choice

### Rendering

#### Manual

```ts
import { renderToString, renderToStream } from "stack54/render";
import Component from "./views/home.svelte";

// ...

renderToString(Component, props);

// or for streaming when using `Await`

renderToStream(Component, props);
```

#### Dynamic

```ts
import { makeFactory, resolveComponent } from "stack54/render";

const components = import.meta.glob("./views/**/*.svelte");

const render = makeFactory((name) => {
  return resolveComponent(`./views/${name}.svelte`, components);
});

render("home");
```

### Locals

Utility for working with locals passed from your render function i.e express

```ts
// home.svelte
<script>
  import { getLocals } from "stack54/locals";
  const locals = getLocals();
</script>

<h1>Username: {locals.user.name}</h1>
```

## With Express

```bash
npm i @stack54/express
```

```ts
import express from "express";
import { register } from "@stack54/express/render";
import { render } from "./utils/view";

const app = express();

// setup view engine render function
register(app, render);

app.get("/", (req, res) => {
  return res.render("home", { request_url: req.url });
});
```