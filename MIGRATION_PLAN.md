# samc.how — Astro Migration Plan

Status: **Draft v5 (simplified; brief downtime acceptable). Awaiting confirmation.**
Prepared: 2026-12-03

## Goal

Replace the 2019 Hugo site with a minimal Astro site on the existing free Render
service, ready for exploring how to show projects visually later.

**Out of scope:** old content, posts/blog of any kind, projects display,
interactive components, analytics, server-side rendering.

## Stack

- Astro (latest stable), TypeScript strict, plain CSS, `@astrojs/sitemap`.
- No UI framework, no content collections, no MDX until the projects work needs them.
- npm with a committed lockfile; Node pinned via `.node-version`.
- URLs: `trailingSlash: 'always'`, `build.format: 'directory'`.

## Steps

### 1. Scaffold (branch `astro-migration`)

- Remove everything Hugo: `config.toml`, `archetypes/`, `content/`, `static/`,
  `netlify.toml`, the `themes/cactus` submodule.
- Scaffold Astro (minimal template), add sitemap, Prettier, `.node-version`.
- `build` script = `astro check && astro build`.
- Short README: run, build, and the Render settings from step 3.

### 2. Minimal site

- A few design tokens, light/dark via `prefers-color-scheme`, system or
  self-hosted font.
- `BaseLayout` with title, description, OG tags, favicon.
- Pages: `/` (name, one-line intro, links), `404`, and `/about/` only if wanted.
- Layout leaves room for a future projects section.
- Check: `npm run build && npm run preview` looks right on desktop + mobile;
  Lighthouse is healthy.

### 3. Go live

1. Merge to `master` (the auto-deploy will fail on the old Hugo settings; that's fine).
2. In the Render dashboard, update the existing service:
   - Build command `npm ci && npm run build`, publish directory `dist`
   - `NODE_VERSION` env var; delete old `HUGO_*` env vars
   - Header `/_astro/*` → `Cache-Control: public, max-age=31536000, immutable`
3. Redeploy and open `https://samc.how`.

If the service turns out to be a Web Service rather than a Static Site: delete
it, create a free Static Site from the repo with the settings above, and
re-attach `samc.how` (update DNS if Render asks).

## Later

Explore how to represent projects visually → projects data + first
interactive island (pick a UI framework then) · security headers/CSP ·
dependency updates (Dependabot) · optional analytics.

## Open questions (needed by step 2)

1. Keep an `/about/` page, or just a short intro on the home page?
2. Which links on the home page (GitHub, LinkedIn, email, other)?

---

## Review history (short)

- **v1→v2:** I found that merging would break the old service's Hugo build and
  added safeguards. Pinned Node, put `astro check` in the build, fixed the
  trailing-slash setting, forbade an SPA catch-all rewrite, deferred CSP.
- **v3:** Removed posts entirely, and the speculative `projects` schema with them.
- **v4:** Kept the existing Render service instead of moving the domain; dropped
  `render.yaml` (a dashboard-created service ignores it).
- **v5:** Downtime acceptable, so I removed the auto-deploy pause, rollback tag, pre-merge
  phase, and extra headers. Folded upkeep tasks into "Later". The one remaining
  real risk (old build settings) is handled by step 3 in order.
