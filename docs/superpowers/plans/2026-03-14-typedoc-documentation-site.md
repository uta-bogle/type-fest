# TypeDoc Documentation Site Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a TypeDoc-powered documentation site that auto-deploys to GitHub Pages on every push to `main`, built entirely from existing JSDoc comments with zero ongoing maintainer effort.

**Architecture:** TypeDoc reads `index.d.ts`, follows all re-exports, and generates a static HTML site organized by the existing `@category` tags. A GitHub Action builds and deploys the site on push to `main` using the modern `upload-pages-artifact` / `deploy-pages` pipeline. Nothing generated is committed to the repo.

**Tech Stack:** TypeDoc 0.28.x, GitHub Actions, GitHub Pages

**Spec:** `docs/superpowers/specs/2026-03-13-typedoc-documentation-site-design.md`

---

## Chunk 1: Local TypeDoc setup

### Task 1: Install TypeDoc

**Files:**
- Modify: `package.json` (devDependencies)

- [ ] **Step 1: Install TypeDoc as a devDependency**

```bash
npm install --save-dev typedoc
```

- [ ] **Step 2: Verify it installed correctly**

```bash
npx typedoc --version
```

Expected output: `TypeDoc 0.28.x`

- [ ] **Step 3: Commit**

```bash
git add package.json package-lock.json
git commit -m "Add typedoc devDependency"
```

---

### Task 2: Add TypeDoc configuration

**Files:**
- Create: `typedoc.json`

- [ ] **Step 1: Create `typedoc.json` at the repo root**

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

- [ ] **Step 2: Run TypeDoc to verify the config works**

```bash
npx typedoc
```

Expected: TypeDoc runs without errors and creates a `docs-site/` directory.

Watch for warnings — TypeDoc will print warnings for any JSDoc tags it doesn't recognize. A few warnings are fine; errors are not.

- [ ] **Step 3: Spot-check the output**

Open `docs-site/index.html` in a browser. Verify:
- The README content appears on the home page
- The sidebar shows category groups (Utilities, Type Guard, String, Array, etc.)
- Clicking a type name (e.g. `Merge`) opens a page with its description and `@example` block

- [ ] **Step 4: Commit**

```bash
git add typedoc.json
git commit -m "Add typedoc.json configuration"
```

---

### Task 3: Add npm scripts and .gitignore entry

**Files:**
- Modify: `package.json` (scripts)
- Modify: `.gitignore`

- [ ] **Step 1: Add scripts to `package.json`**

In the `"scripts"` block, add two entries alongside the existing `test:*` scripts:

```json
"docs": "typedoc",
"docs:serve": "npm run docs && npx http-server docs-site -o"
```

- [ ] **Step 2: Add `docs-site/` to `.gitignore`**

Add this line to `.gitignore`:

```
docs-site/
```

- [ ] **Step 3: Verify `npm run docs` works**

```bash
npm run docs
```

Expected: TypeDoc regenerates `docs-site/` without errors.

- [ ] **Step 4: Verify `npm run docs:serve` works**

```bash
npm run docs:serve
```

Expected: TypeDoc builds, then `http-server` starts and opens the browser at `http://localhost:8080` (or similar). Verify the site loads.

Kill the server with `Ctrl+C` when done.

- [ ] **Step 5: Verify `docs-site/` is gitignored**

```bash
git status
```

Expected: `docs-site/` does not appear in the output. If it does, the `.gitignore` entry is not working — check for typos.

- [ ] **Step 6: Commit**

```bash
git add package.json .gitignore
git commit -m "Add docs scripts and gitignore docs-site"
```

---

## Chunk 2: GitHub Actions deployment

### Task 4: Add GitHub Actions workflow

**Files:**
- Create: `.github/workflows/docs.yml`

- [ ] **Step 1: Create the workflow directory if it doesn't exist**

```bash
mkdir -p .github/workflows
```

- [ ] **Step 2: Create `.github/workflows/docs.yml`**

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

- [ ] **Step 3: Verify the workflow file is valid YAML**

```bash
npx js-yaml .github/workflows/docs.yml
```

Expected: No errors. Output will be the parsed YAML object — that's fine.

Alternatively, if `js-yaml` is not available:
```bash
node -e "require('fs').readFileSync('.github/workflows/docs.yml', 'utf8')" && echo "File readable"
```

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/docs.yml
git commit -m "Add GitHub Actions workflow for docs deployment"
```

---

### Task 5: Document the one-time maintainer setup step

**This task requires repo admin access and cannot be completed by a contributor.** Include the instructions below in the PR description so the maintainer can action them when merging.

> **Note on GitHub Pages coexistence:** Sindre's organization-level GitHub Pages domain (`sindresorhus.github.io`) is mapped to `sindresorhus.com` via a separate repository. This does not affect project-level Pages. The type-fest docs will be served from `sindresorhus.github.io/type-fest` independently, and the two coexist without conflict.

- [ ] **Step 1: Add the following to the PR description**

```
## Maintainer setup (one-time)

After merging, please enable GitHub Pages for this repository:

1. Go to **Settings → Pages**
2. Under **Source**, select **GitHub Actions**
3. Save

The first deployment will trigger automatically on the next push to `main`,
or you can trigger it manually via **Actions → Deploy Docs → Run workflow**.

The docs site will be available at: https://sindresorhus.github.io/type-fest/
```

---

## Final verification

- [ ] Run `npm test` to confirm existing tests still pass unchanged

```bash
npm test
```

Expected: All tests pass. TypeDoc setup touches no source files, so this should be clean.

- [ ] Confirm `docs-site/` is not tracked by git

```bash
git status
git ls-files docs-site
```

Expected: Both commands show nothing for `docs-site/`.
