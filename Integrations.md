Integrations allow you to modify the build output or add custom functionality to your application.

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

Called for each template file

### transformHtml

Called for each template file in the [`views`](./configuration#views) config during the client build phase

## Ordering

All integrations run in the order that they are provided. For instance, for the array [express(), island()] in a user’s stack.config.js, express will run before island.

## Official Integrations

Integrations provided and maintained by stack54.

- [island](https://github.com/joshamaju/stack54/tree/main/integrations/island#readme)
- [express](https://github.com/joshamaju/stack54/tree/main/integrations/express#readme)
- [hono](https://github.com/joshamaju/stack54/tree/main/integrations/hono#readme)