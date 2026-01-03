# Setup

## New to Stack54?

Use the Stack54 CLI to scaffold a new project in seconds. It sets up the recommended structure and defaults so you can jump straight into development.

See: Bootstrapping a project with the CLI

## Development

During development, you can either run stack54 through the Vite dev server (recommended) or run your server directly and rebuild views manually.

---

### Use Vite dev server (recommended)

Hook your custom server (Express, Hono, etc.) into the Vite dev server.

This provides:

* Fast startup times
* No compilation on initial startup
* On-demand compilation when requests come in
* Native HMR for templates and assets

Install the dev server integration for your chosen server.
Currently available integrations:

* [Express](https://github.com/joshamaju/stack54/tree/main/integrations/express)
* [Hono](https://github.com/joshamaju/stack54/tree/main/integrations/hono)

#### Example

```bash
npm install @stack54/express -D
```

```js
// stack.config.js
import { defineConfig } from "stack54/config";
import express from "@stack54/express/plugin";

export default defineConfig({
  integrations: [express()],
});
```

```bash
npm run dev
```

---

### Static asset separation (Vite dev server)

When using the Vite dev server, **static asset serving should be handled separately** from the server you connect to Vite.

* The server connected to Vite is used for **view rendering**
* Your production server is responsible for **serving static files and built assets**

#### Server connected to Vite (development)

```js
// entry.ts
import express from "express";
import { engine, View } from "@stack54/express/view";
import { resolver } from "./utils/view";

const app = express();

app.engine("svelte", engine);
app.set("view engine", "svelte");
app.set("views", View({ resolve: resolver }));

app.get("/", (_req, res) => {
  res.render("welcome", {});
});

export default app;
```

This server focuses only on rendering views and handling requests.
It does **not** serve static assets.

---

#### Production server

```ts
// bin/server.js
import express, { static as static_ } from "express";
import router from "../build/server/entry.js";

const app = express();

// Serve generated build output
const serveBuildAssets = static_("./build", {
  immutable: true,
  maxAge: "1y",
});

app.use(serveBuildAssets);

// Serve public assets
app.use(static_("public", { maxAge: "1h" }));

// Application routes
app.use(router);

const port = process.env.PORT || 3000;
app.listen(port);
```

See the [examples](https://github.com/joshamaju/stack54/tree/main/examples) folder for complete setups.

---

### Standalone

In standalone mode, you run your server directly and rebuild views separately.

This approach gives you full control over the development workflow and is useful if:

* You are not using a supported dev server integration
* You want explicit control over rebuild behavior

Install a file watcher:

```bash
npm install nodemon -D
```

Configure scripts to:

* Run your server
* Rebuild views when templates or assets change

```json
// package.json
{
  "scripts": {
    "view:build": "stack54 build",
    "start:dev": "NODE_ENV=development tsx ./src/main.ts",
    "dev": "nodemon --exec 'npm run start:dev' --watch build/server -e js",
    "view:dev": "nodemon --exec 'npm run view:build' --watch resources -e js,ts,svelte"
  }
}
```

Run both processes during development:

```bash
npm run dev
npm run view:dev
```

---

### When to use which?

* **Vite dev server**
  Recommended for most projects. Faster startup, on-demand compilation, and less manual setup.

* **Standalone**
  Useful for custom setups, unsupported servers, or when you want full control over rebuilds.