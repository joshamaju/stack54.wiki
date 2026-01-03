```ts
// stack.config.js
import { defineConfig } from "stack54/config";

export default defineConfig({
  // ...
});
```

## Options

### staticDir

Type - `string`

Your static files that are not to be processed. default = static

### entry

Type - `string | string[] | Record<string, string>`

Your application entry point. default = src/entry.{js,ts,mjs,mts}

### views

Type - `Array<string>`

Your template files with client assets i.e js,css etc, supports glob pattern. default = src/views/\*\*\/\*.svelte

### build.minify

Type - `boolean`

Minify generated Javascript and HTML files

### build.outDir

Type - `string`

Final output directory. default = dist

```ts
export default defineConfig({
  build: {
    outDir: "./custom-output-directory"
  }
});
```

### build.assetPrefix

Prefix for generated client assets

```ts
export default defineConfig({
  build: {
    assetPrefix: "https://cdn.example.com"
  }
});
```

### build.assetsDir

Directory to output generated client assets

```ts
export default defineConfig({
  build: {
    assetsDir: "./output-directory"
  }
});
```

### env.dir

Type - `string`

Environment variables directory

```ts
export default defineConfig({
  env: {
    dir: "./your-env-directory"
  }
});
```

### env.publicPrefix

Prefix for environment variables that are allowed in client code. default = PUBLIC\_

```ts
export default defineConfig({
  env: {
    publicPrefix: "PUBLIC_"
  }
});
```

### integrations

Type - `Array<Integration>`

Custom or third party plugins [see](/integrations)

```ts
import express from "@stack54/express/plugin";
import { defineConfig } from "stack54/config";

export default defineConfig({
  integrations: [express()]
});
```

### svelte

Configure the [svelte preprocessor](https://github.com/sveltejs/vite-plugin-svelte/blob/main/docs/config.md). Only a subset of options are supported

- emitCss
- extensions
- preprocess
- compilerOptions

### vite

Type - `ViteUserConfig`

```ts
import { defineConfig } from "stack54/config";

export default defineConfig({
  vite: { plugins: [vitePlugin()] }
});
```

configure [vite](https://vitejs.dev/config/)

---

[Next - Integration](./Integrations)