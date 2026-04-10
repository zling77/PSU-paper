# PSU Paper Website

**Hierarchical Control in Symptom Networks of Adolescent Problematic Smartphone Use**

> Ling Zhang · Jing Zhang · Xizhe Zhang — Nanjing Medical University, 2025

A single-page academic paper website built with [Astro](https://astro.build), hosted on GitHub Pages.

---

## Table of Contents

- [Project Structure](#1-project-structure)
- [Requirements](#2-requirements)
- [Local Development](#3-local-development)
- [Editing Content](#4-editing-content)
- [Replacing Assets](#5-replacing-assets)
- [Build](#6-build)
- [Deploy to GitHub Pages](#7-deploy-to-github-pages)
- [Configuration Reminder](#8-configuration-reminder)
- [Common Commands](#9-common-commands)
- [Recommended Edit Order](#10-recommended-edit-order)

---

## 1. Project Structure

```
.
├─ src/
│  └─ pages/
│     └─ index.astro       # Main page — all content lives here
├─ public/
│  ├─ fig1.png             # Figure 1: study overview
│  ├─ fig2.png             # Figure 2: network topology
│  ├─ fig3.png             # Figure 3: MDS driver core
│  └─ paper.pdf            # Full manuscript PDF (optional)
├─ .github/
│  └─ workflows/
│     └─ deploy.yml        # GitHub Actions auto-deploy workflow
├─ astro.config.mjs        # Astro configuration
├─ package.json            # Dependencies and scripts
└─ README.md               # This file
```

---

## 2. Requirements

- Node.js v20 or v22 (recommended)
- npm v10+

Check your versions:

```bash
node -v
npm -v
```

---

## 3. Local Development

Install dependencies and start the dev server:

```bash
npm install
npm run dev
```

Then open in your browser:

```
http://localhost:4321/PSU-paper
```

> **Note:** Because `base` is set to `/PSU-paper` in `astro.config.mjs`, the local URL includes the repo name. Visiting `localhost:4321` alone will show a 404.

---

## 4. Editing Content

All page content — title, authors, abstract, findings, hierarchy, driver nodes, regression table, and BibTeX — is written directly in:

```
src/pages/index.astro
```

Open it in VS Code and use `Ctrl+F` to search for the text you want to change.

### Key fields to update

| Field | Search for |
|---|---|
| Paper title | `Hierarchical Control in` |
| Authors | `Ling Zhang` |
| Affiliations | `Early Intervention Unit` |
| Abstract | `abstract-cell-label` |
| PDF link | `PDF · Coming` |
| Code link | `Code · Coming` |
| BibTeX entry | `zhang2025hierarchical` |

---

## 5. Replacing Assets

### 5.1 Figures

Place your figure files in the `public/` folder:

```
public/
  fig1.png    ← Figure 1: study overview
  fig2.png    ← Figure 2: network topology
  fig3.png    ← Figure 3: MDS driver core
```

Then in `index.astro`, find each placeholder block and replace it with an `<img>` tag:

```html
<!-- Before -->
<div class="teaser-placeholder"> ... </div>

<!-- After -->
<img src="/PSU-paper/fig1.png" alt="Figure 1" />
```

Repeat for fig2 and fig3.

### 5.2 PDF

Place your PDF in `public/`:

```
public/
  paper.pdf
```

In `index.astro`, find the PDF button (search for `PDF · Coming`) and update it:

```html
<a class="link-btn" href="/PSU-paper/paper.pdf" target="_blank">
  ...
  PDF
</a>
```

Also remove `style="opacity:0.45;cursor:not-allowed;"` and `onclick="return false;"` from that element.

---

## 6. Build

Generate static files for deployment:

```bash
npm run build
```

Output is written to the `dist/` directory. To preview the build locally:

```bash
npm run preview
```

---

## 7. Deploy to GitHub Pages

The repository includes an auto-deploy workflow at `.github/workflows/deploy.yml`. Every push to `main` automatically builds and deploys the site.

### First-time setup

1. Go to your repository on GitHub
2. Navigate to **Settings → Pages**
3. Under **Build and deployment**, select **GitHub Actions**
4. Save

If deployment fails due to environment restrictions, also check:

1. **Settings → Environments → github-pages**
2. Confirm the `main` branch is allowed to deploy
3. Remove any unnecessary protection rules

### Push to deploy

```bash
git add .
git commit -m "update paper content"
git push origin main
```

Once deployed, your site will be live at:

```
https://zling77.github.io/PSU-paper/
```

---

## 8. Configuration Reminder

Before deploying, confirm that `astro.config.mjs` is correctly set to your GitHub username and repository name. Incorrect values will break image, style, and script paths after deployment.

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://zling77.github.io',  // your GitHub username
  base: '/PSU-paper',                 // your repository name
});
```

---

## 9. Common Commands

```bash
# Install dependencies
npm install

# Start local dev server
npm run dev

# Build for production
npm run build

# Preview build output locally
npm run preview
```

---

## 10. Recommended Edit Order

If this is your first time customizing this site for your own paper, follow this order:

1. Edit the paper title, authors, and abstract in `src/pages/index.astro`
2. Replace figure files in `public/` (fig1.png, fig2.png, fig3.png)
3. Add your PDF to `public/` and update the PDF button link
4. Run `npm run dev` to check the result locally
5. Run `npm run build` to confirm the build succeeds
6. Push to `main` — GitHub Actions will deploy automatically

---

## License

© 2025 Ling Zhang, Jing Zhang, Xizhe Zhang · Nanjing Medical University. All rights reserved.

Supported by NSFC [62176129] · NSFC–Jiangsu Joint Fund [U24A20701] · HK RGC Strategic Target Grant [STG1/M-501/23-N]
