Integrations allow you to modify the build output or add custom functionality to your application.

## Official Integrations

Integrations provided and maintained by stack54.

- [island](https://github.com/joshamaju/stack54/tree/main/integrations/island#readme)
- [express](https://github.com/joshamaju/stack54/tree/main/integrations/express#readme)
- [hono](https://github.com/joshamaju/stack54/tree/main/integrations/hono#readme)

## Quick Reference

```ts
interface Integration {
    name: string;
    buildStart?: () => void | Promise<void>;
    buildEnd?: () => void | Promise<void>;
    transformHtml?: (code: string, filename: string) => void | string | Promise<void | string>;
    transform?: (code: string, filename: string, opts: { ssr: boolean }) => void | string | Promise<void | string>;
    config?: (config: any, env: { command: "build" | "serve" }) => UserConfig | Promise<UserConfig | void>;
    configResolved?: (config: ResolvedConfig) => void | Promise<void>;
    configurePreviewServer?: (server: PreviewServer) => void | Promise<void>;
}
```

## API Reference

### name

Every integration must have a name

## Hooks

### config

Allows you to modify user and internal configs

### configResolved

Called after all integrations [`config`](./integrations#config) hook

### configureServer

Configure application development server

### buildStart

Called when build starts

### buildEnd

Called when build ends

### transform

Type - `object` or `function`

Called for each template file

- `function`: `(code: string, filename: string, opts: { ssr: boolean }) => void | string | Promise<void | string>;`
- `object`:
  - order: `pre` or `post`;
  - handle: `function`;

### transformHtml

Type - `object` or `function`

Called for each template file in the [`views`](./configuration#views) config during the client build phase

- `function`: `(code: string, filename: string) => void | string | Promise<void | string>;`
- `object`:
  - order: `pre` or `post`;
  - handle: `function`;

## Ordering

All integrations run in the order that they are provided. For instance, for the array [express(), island()] in a user’s stack.config.js, express will run before island.