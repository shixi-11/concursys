# Project guide for coding agents

Static company website with no package installation step. Read [README.md](README.md) for the structure and [design/brief.md](design/brief.md) for the design intent.

## Commands

```sh
node server.mjs                                # preview at http://127.0.0.1:4317
npm run build                                  # regenerate page shells, metadata, sitemap
npm run check                                  # syntax, ten languages, page resources
node --test design/execution-demo.test.mjs     # execution demo state machine
node design/check-layout.mjs                   # layout sweep; needs the preview running and Chrome
```

Pushing to `main` deploys `public/` as it is. There is no build step on the host, so regenerate pages with `npm run build` and commit the result.

## Rules that are easy to miss

- Generated pages live in `public/` next to hand-written files. Change the source content or `design/build-pages.mjs`, then rebuild; do not patch generated pages.
- A copy change must reach all ten languages. Arabic is right-to-left.
- English is at the root and other languages have their own path. Keep the redirects for older addresses working.
- Keep established capabilities, ongoing work and roadmap items clearly separated. The interactive examples are educational models, not live network data.
- This repository is public. Do not commit credentials, private documents or internal notes.
