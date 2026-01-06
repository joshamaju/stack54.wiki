# Integrations

Integrations allow you to extend Stack54 by modifying the build output or adding custom functionality to your application.

They hook into different stages of the development and build lifecycle, letting you adjust configuration, transform templates, or augment the dev server without changing core behavior.

Integrations are **opt-in**, ordered, and composable.

---

## When should I write an integration?

You should reach for an integration when you want to:

* Modify generated HTML or template output
* Add behavior during build or dev server startup
* Inject scripts, markers, or metadata at build time
* Adapt Stack54 to a specific server runtime or framework
* Build higher-level features on top of Stack54 without forking it

If you just need app-level logic, configuration, or components, you probably **don’t** need an integration.

---

## Official integrations

* [express](https://github.com/joshamaju/stack54/tree/main/integrations/express#readme)
* [hono](https://github.com/joshamaju/stack54/tree/main/integrations/hono#readme)
* [service worker](https://github.com/joshamaju/stack54/tree/main/integrations/service-worker#readme)
* [island](https://github.com/joshamaju/stack54/tree/main/integrations/island#readme)

---

## Quick reference

```ts
interface Integration {
  name: string;

  buildStart?: () => void | Promise<void>;
  buildEnd?: () => void | Promise<void>;

  transform?: (
    code: string,
    filename: string
  ) => void | string | Promise<void | string>;

  config?: (
    config: any,
    env: { command: "build" | "serve" }
  ) => UserConfig | Promise<UserConfig | void>;

  configResolved?: (
    config: ResolvedConfig
  ) => void | Promise<void>;

  configureServer?: (
    server: ViteDevServer
  ) => Maybe<void> | (() => Maybe<void>);
}
```

---

## API reference

### `name`

Every integration **must** have a name.

This is used for identification, debugging, and ordering.

---

## Hooks

### `config`

Allows you to modify user and internal [configuration](./003-%E2%80%90-Configuration) before it is fully resolved.

This hook runs early and may return partial config overrides.

---

### `configResolved`

Called after all integrations have finished running their [`config`](./integrations#config) hooks.

At this point, the configuration is finalized and read-only.

---

### `configureServer`

Allows you to configure or extend the development server.

This hook only runs in development mode and can optionally return a cleanup function.

---

### `buildStart`

Called once when the build process begins.

---

### `buildEnd`

Called once when the build process finishes.

---

### `transform`

Called for each template file in the `[views](./003-%E2%80%90-Configuration)` config during the **client build phase**.

This hook allows you to inspect or modify template output.

#### Function form

```ts
(code: string, filename: string) =>
  void | string | Promise<void | string>;
```

#### Object form

```ts
{
  order: "pre" | "post";
  handle: (code: string, filename: string) =>
    void | string | Promise<void | string>;
}
```

* `pre` runs before other transforms
* `post` runs after other transforms

> Note: Returning `void` means no changes are applied.

---

## Ordering

Integrations run **in the order they are provided**.

For example:

```ts
integrations: [express(), island()]
```

`express` will run before `island` for **all hooks**.

---

## Minimal example

Here’s a small integration that logs when the build starts and appends a comment to every template:

```ts
export function exampleIntegration() {
  return {
    name: "example",

    buildStart() {
      console.log("Build started");
    },

    transform(code: string) {
      return `${code}\n<!-- processed by example -->`;
    }
  };
}
```

Register it in your config:

```ts
import { exampleIntegration } from "./example";

export default {
  integrations: [exampleIntegration()]
};
```

---

## Important notes

* `transform` only runs for templates listed in the `views` configuration
* Transforms run **during the client build phase**
* Integrations should be deterministic and side-effect aware
* Prefer integrations over ad-hoc build scripts when extending Stack54 behavior