# TypeScript

Stack54 supports TypeScript out of the box, including proper typing for **Node**, **Vite**, and **Svelte**.

This page walks through the minimal setup required to get full TypeScript and Svelte type support.

---

## Setup

### 1. Create a project-level `tsconfig.json`

At the root of your project, create a `tsconfig.json` and extend the base config provided by Stack54.

This base config includes sensible defaults for:

* Node.js
* Svelte
* Vite
* Modern JavaScript targets

```json
{
  "extends": "stack54/tsconfigs/base"
}
```

---

### 2. Add Svelte and Vite type declarations

Create an `env.d.ts` file inside your `src` directory and add the following references:

```ts
/// <reference types="svelte" />
/// <reference types="vite/client" />
```

This ensures:

* Svelte files are correctly typed
* `import.meta.env` and other Vite globals are available

---

### 3. Ensure TypeScript includes your source files

Make sure your `tsconfig.json` includes the `src` directory so the declaration file is picked up.

```json
{
  "include": ["src"]
}
```