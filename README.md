# samc.how

Personal site, built with [Astro](https://astro.build) and hosted on Render as a Static Site.

## Develop

Requires Node 24+ (see `.node-version`).

```sh
npm install
npm run dev       # local dev server
npm run build     # type-check + build to dist/
npm run preview   # serve the built site
npm run format    # prettier
```

## Deploy

Render auto-deploys `master`. Service settings (configured in the Render dashboard):

| Setting           | Value                                                              |
| ----------------- | ------------------------------------------------------------------ |
| Service type      | Static Site                                                        |
| Build command     | `npm ci && npm run build`                                          |
| Publish directory | `dist`                                                             |
| Env var           | `NODE_VERSION=24`                                                  |
| Header            | `/_astro/*` → `Cache-Control: public, max-age=31536000, immutable` |
