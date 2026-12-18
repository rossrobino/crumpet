---
"crumpet": patch
---

The client is built for production by `build()` and for development by the dev server, whatever `NODE_ENV` is. Without `NODE_ENV=production`, Bun inlined `process.env.NODE_ENV` as `"development"` in the production client, which could ship the development build of a library such as React. An app's own `define` of `process.env.NODE_ENV` still wins.
