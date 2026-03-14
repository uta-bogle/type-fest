# TypeDoc Documentation Site

**Date:** 2026-03-13
**Status:** Approved

## Goal

Build a searchable, browsable documentation site for type-fest that deploys automatically to GitHub Pages. The site generates entirely from existing JSDoc comments and the existing README — maintainers do no extra work after the initial setup.

## Problem

type-fest has 150+ types, but discovery requires scrolling a long README or using IDE command-click. No searchable web reference exists. New users struggle to know what the library offers.

## Solution

Use TypeDoc to generate a static HTML documentation site from the existing `index.d.ts` entry point. A GitHub Action builds and deploys the site on every push to `main`. The existing `@category` tags in every source file automatically organize the sidebar. The existing `readme.md` becomes the home page.

## Architecture

```
source/*.d.ts  ──┐
index.d.ts     ──┼──► TypeDoc ──► static HTML ──► GitHub Pages
readme.md      ──┘        ▲
                           │
                    typedoc.json
                           ▲
               .github/workflows/docs.yml
```

On every push to `main`, the GitHub Action installs dependencies, runs TypeDoc, and deploys the `docs-site/` output directly to GitHub Pages via `upload-pages-artifact` and `deploy-pages`. No generated files are committed to the repo.

## Files Changed

| File | Change |
|---|---|
| `typedoc.json` | New — TypeDoc configuration |
| `.github/workflows/docs.yml` | New — build and deploy action |
| `package.json` | Add `typedoc` devDependency; add `docs` and `docs:serve` scripts |
| `.gitignore` | Add `docs-site/` |

**No source files are modified.**

## TypeDoc Configuration (`typedoc.json`)

```json
{
  "entryPoints": ["index.d.ts"],
  "out": "docs-site",
  "name": "type-fest",
  "readme": "readme.md",
  "includeVersion": true,
  "categorizeByGroup": true,
  "searchInComments": true,
  "navigationLinks": {
    "GitHub": "https://github.com/sindresorhus/type-fest"
  }
}
```

**Key settings:**

- `entryPoints: ["index.d.ts"]` — TypeDoc follows re-exports and documents every public type. Internal types in `source/internal/` are excluded because they are not re-exported.
- `categorizeByGroup: true` — uses existing `@category` tags (already present on every type) to group the sidebar. No new metadata required.
- `searchInComments: true` — indexes JSDoc descriptions in the built-in search, not just type names.
- `readme: "readme.md"` — the existing README becomes the home page. No new landing page file needed.

## GitHub Action (`.github/workflows/docs.yml`)

```yaml
name: Deploy Docs
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
      - run: npm ci
      - run: npx typedoc
      - uses: actions/upload-pages-artifact@v3
        with:
          path: docs-site/
      - uses: actions/deploy-pages@v4
        id: deployment
```

`workflow_dispatch` allows manual re-runs from the GitHub Actions UI without requiring a new commit.

`node-version: lts/*` tracks the latest Node.js LTS automatically — no version pinning to maintain.

## Local Development Scripts

Two scripts added to `package.json`:

```json
"docs": "typedoc",
"docs:serve": "npm run docs && npx http-server docs-site -o"
```

- `npm run docs` — generates the site to `docs-site/`.
- `npm run docs:serve` — generates the site then opens a local preview. Uses `npx http-server` so no additional devDependency is required.

## One-Time Setup (Repository Settings)

After merging, a maintainer must enable GitHub Pages once in the repository settings:

1. Go to **Settings → Pages**
2. Set source to **GitHub Actions**

This is a one-time step. All subsequent deployments are fully automatic.

## New Dependencies

| Package | Type | Purpose |
|---|---|---|
| `typedoc` | devDependency | Generates the documentation site |

No runtime dependencies added. `http-server` is used via `npx` and requires no installation.

## Out of Scope

- Custom TypeDoc theme or CSS overrides
- Algolia DocSearch integration
- Tutorial or guide pages beyond existing JSDoc comments
- Versioned documentation (one site per latest `main`)

## Success Criteria

- Visiting the GitHub Pages URL shows a searchable docs site organized by category
- Every public type has its own page with its JSDoc description, `@example` blocks, and type parameters
- Pushing a commit to `main` triggers an automatic rebuild and deploy
- Running `npm run docs:serve` previews the site locally
- `npm test` continues to pass unchanged
