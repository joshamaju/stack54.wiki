## Creating a new application

```bash
npx create-stack54 hello-world
cd hello-world
```

## Start the development server

```bash
npm run dev
```

## Build for production

```bash
npm run build
```

## Project structure

```md
.
├── bin/
│   └── server.js
├── src/
│   ├── entry.(js|ts)
│   └── views
├── static
└── stack.config.js
```

### `bin/server.js`

Bootstraps your application server in production.

### `src/entry.(js|ts)`

Application entry point, necessary for integrating your application server with the vite dev server in development.

### `src/views`

Your template files folder.

### `static`

Static/public files like images etc not touched during build.

### `stack.config.js`

stack54 configuration file. [more](./configuration)

---

[Next - Views](./Views)