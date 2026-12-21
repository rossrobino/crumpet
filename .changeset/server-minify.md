---
"crumpet": minor
---

The server bundle is minified, so it starts a little faster, and has a source map next to it, `dist/server/app.js.map`, so errors point at the app's own files. Function and class names are kept.

The server is also built for production, whatever `NODE_ENV` is. Without `NODE_ENV=production`, Bun inlined `process.env.NODE_ENV` as `"development"` in the server bundle and used the development JSX runtime.
