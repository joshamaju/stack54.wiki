# Configuration

Stack54 is configured using a `stack.config.js` file at the root of your project.

This file controls how views are discovered, how assets are built, and how Stack54 integrates with your server and tooling.

```ts
// stack.config.js
import { defineConfig } from "stack54/config";

export default defineConfig({
  // options
});
```

---

## Options

### `staticDir`

**Type:** `string`

**Default:** `static`

Directory containing static files that should be served as-is and **not** processed by Stack54.

Use this for files like:

* images
* fonts
* robots.txt
* favicon.ico

These files are copied directly to the output directory.

```ts
export default defineConfig({
  staticDir: "public"
});
```

---

### `entry`

**Type:** `string | string[] | Record<string, string>`

**Default:** `src/entry.{js,ts,mjs,mts}`

The application entry point used to generate the server bundle.

This is typically the file that sets up your server integration and rendering logic.

```ts
export default defineConfig({
  entry: "src/main.ts"
});
```

---

### `views`

**Type:** `Array<string>`

**Default:** `src/views/**/*.svelte`

Glob patterns pointing to view templates that may include client assets (CSS or JS).

Stack54 scans these files to discover and process referenced assets during build.

```ts
export default defineConfig({
  views: ["src/pages/**/*.svelte"]
});
```

---

## Build options

### `build.minify`

**Type:** `boolean`

Minifies generated HTML and JavaScript output for production.

```ts
export default defineConfig({
  build: {
    minify: true
  }
});
```

---

### `build.outDir`

**Type:** `string`

**Default:** `dist`

Final output directory for the production build.

```ts
export default defineConfig({
  build: {
    outDir: "./custom-output-directory"
  }
});
```

---

### `build.assetPrefix`

**Type:** `string`

Prefix applied to generated client asset URLs.
Useful when serving assets from a CDN.

```ts
export default defineConfig({
  build: {
    assetPrefix: "https://cdn.example.com"
  }
});
```

---

### `build.assetsDir`

**Type:** `string`

**Default:** `client`

Directory where generated client assets are written.

```ts
export default defineConfig({
  build: {
    assetsDir: "output-directory"
  }
});
```

---

## Environment variables

### `env.dir`

**Type:** `string`

Directory where environment variable files are loaded from.

```ts
export default defineConfig({
  env: {
    dir: "./env"
  }
});
```

---

### `env.publicPrefix`

**Type:** `string`

**Default:** `PUBLIC_`

Prefix for environment variables that are allowed in client-side code.

Variables without this prefix are only available during server-side rendering.

```ts
export default defineConfig({
  env: {
    publicPrefix: "PUBLIC_"
  }
});
```

---

## [Integrations](https://chatgpt.com/integrations)

### `integrations`

**Type:** `Array<Integration>`

Register first-party or third-party integrations.

Integrations allow you to plug into Stack54 lifecycle.

```ts
import express from "@stack54/express/plugin";
import { defineConfig } from "stack54/config";

export default defineConfig({
  integrations: [express()]
});
```

See the [Integrations](/integrations) documentation for more.

---

## Svelte

### `svelte`

Configure the Svelte preprocessor used when compiling views.

Only a subset of options are supported:

* `emitCss`
* `extensions`
* `preprocess`
* `compilerOptions`

These options map directly to the Svelte compiler configuration.

---

## Vite

### `vite`

**Type:** `ViteUserConfig`

Pass custom configuration to the underlying Vite build.

```ts
export default defineConfig({
  vite: {
    plugins: [vitePlugin()]
  }
});
```

See the official Vite configuration reference for supported options:
[https://vitejs.dev/config/](https://vitejs.dev/config/)