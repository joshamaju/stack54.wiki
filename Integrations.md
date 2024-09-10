Integrations allow you to modify the build output or add custom functionality to your application.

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