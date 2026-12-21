# crumpet

## 0.3.0

### Minor Changes

- ecab160: The server bundle is minified, so it starts a little faster, and has a source map next to it, `dist/server/app.js.map`, so errors point at the app's own files. Function and class names are kept.
  
  The server is also built for production, whatever `NODE_ENV` is. Without `NODE_ENV=production`, Bun inlined `process.env.NODE_ENV` as `"development"` in the server bundle and used the development JSX runtime.

## 0.2.1

### Patch Changes

- c49a58c: The client is built for production by `build()` and for development by the dev server, whatever `NODE_ENV` is. Without `NODE_ENV=production`, Bun inlined `process.env.NODE_ENV` as `"development"` in the production client, which could ship the development build of a library such as React. An app's own `define` of `process.env.NODE_ENV` still wins.

## 0.2.0

### Minor Changes

- 85c1950: `vercel()` runs the function on Vercel's Bun 1.4 runtime, `bun1.4.x`, instead of `bun1.x`, which is Bun 1.3. Set `config: { runtime: "bun1.x" }` to stay on 1.3.

## 0.1.1

### Patch Changes

- baeb763: The dev server prints `dev` instead of `crumpet dev` when it starts.

## 0.1.0

### Minor Changes

- 08e5249: The first minor release, now used in production on Vercel.
  
  - `build()` runs the dev server with in-memory client builds and page reloads, or writes `dist/` with hashed files and a manifest.
  - `client.head()` and `client.url()` give the server the client's tags and file URLs.
  - `public` serves a folder's files at fixed paths before the app, in dev, in production and on Vercel.
  - Fonts stay separate hashed files instead of being inlined into CSS.
  - The dev server only answers localhost, IP addresses and the app's hostname, and its reload socket checks the origin.
  - `vercel()` writes Vercel's Build Output API, with ISR, images and trailing-slash options. It builds on Vercel's Bun 1.4.4 and runs on its Bun 1.3.14.
