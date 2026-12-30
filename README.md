# Shree Ganesh Mobile Showroom — GitHub Pages Deployment Guide

Complete React + Vite + TypeScript + Tailwind CSS website for **Shree Ganesh Mobile Showroom** (Ekta Complex, Main Bazar, Tharad, Gujarat — 385565), pre-configured for **free GitHub Pages hosting**.

All relative paths, icons, showroom photos, product images, routing (`HashRouter`), `.nojekyll`, `404.html`, and the ready-made `dist/` production build are already included.

---

## What Is Included in This Package

- **`dist/`** — Production-ready static website build (`index.html`, compiled CSS & JS, all showroom & product images, `.nojekyll`, and `404.html`). You can upload the contents of this folder directly if you do not want to run any build commands.
- **`src/`** — Complete React + TypeScript source code, styles, catalog data, components, pages, Admin Panel, and bundled product photography.
- **`public/`** — Owner showroom photos, logo, `.nojekyll`, and `404.html`.
- **`.github/workflows/deploy.yml`** — Automatic GitHub Pages deployment workflow for GitHub Actions.
- **Configuration files** — `package.json`, `vite.config.ts` (`base: './'`), `tsconfig.json`, `index.html`, `firebase-applet-config.json`, `firestore.rules`, `firebase-blueprint.json`, `eslint.config.js`, and `.env.example`.

---

## Option 1: Automatic Deployment with GitHub Actions (Recommended)

This deploys the complete project and automatically updates your live website whenever you push changes to the `main` branch.

1. **Extract** this ZIP file on your computer.
2. **Create a new repository** on [github.com/new](https://github.com/new) (for example: `shree-ganesh-mobile`). Keep it **Public** (free GitHub Pages requires a public repo on the free plan). Do not add a README inside GitHub yet.
3. **Upload all extracted project files** (including the hidden `.github/` folder, `src/`, `public/`, `package.json`, `vite.config.ts`, `index.html`, `firebase-applet-config.json`, etc.) to the `main` branch of your repository:
   - Using Git CLI:
     ```bash
     git init
     git add .
     git commit -m "Initial commit: Shree Ganesh Mobile Showroom"
     git branch -M main
     git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
     git push -u origin main
     ```
   - *(Note: If uploading via the GitHub web interface, make sure hidden folders like `.github` are included, or use Option 2 below.)*
4. In your GitHub repository, open **Settings → Pages**.
5. Under **Build and deployment → Source**, choose **GitHub Actions**.
6. Wait 1–2 minutes for the **Deploy to GitHub Pages** workflow under the **Actions** tab to finish with a green checkmark.
7. Your website will be live at:
   ```text
   https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
   ```

---

## Option 2: Instant Static Upload (No Build Needed)

If you only want to upload the pre-built website files directly on GitHub without running Node.js or GitHub Actions:

1. Create a new **Public** repository on GitHub (for example: `shree-ganesh-mobile`).
2. Open the **`dist/`** folder from this ZIP.
3. Upload **everything inside `dist/`** (so `index.html`, `.nojekyll`, `404.html`, `assets/`, and `src/` sit directly at the root of the repository — do **not** put them inside an extra `dist/` folder).
4. Commit the files to the `main` branch.
5. Open **Settings → Pages**.
6. Under **Build and deployment → Source**, choose **Deploy from a branch**.
7. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
8. After 1–2 minutes, your site will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`.

---

## Run Locally (Optional)

Make sure [Node.js](https://nodejs.org/) (v20 or v22) is installed, then run:

```bash
npm install
npm run dev
```

To generate a fresh production build in `dist/`:

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

---

## Important Note for the Owner Admin Panel (`/#/admin`)

All public showroom pages (Home, Mobiles, Brands, Accessories, Services, EMI, About, Contact, search, filters, gallery, and WhatsApp links) work immediately on GitHub Pages.

To sign in to the **Owner Admin Panel** (`https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/#/admin`) using Google Sign-In on your GitHub Pages URL:

1. Open the [Firebase Console](https://console.firebase.google.com/) and select project **`meta-correlate-7tpdm`**.
2. Go to **Authentication → Settings → Authorized domains**.
3. Click **Add domain** and enter your GitHub Pages domain (for example: `YOUR_USERNAME.github.io` — without `https://` or the repository path).
4. Save, then visit `/#/admin` and sign in with the authorized owner Google account.
5. Click **Sync Starter Catalog** once if you have not yet saved the initial catalog to cloud storage.

> **Security Reminder:** Before sharing the website broadly, review your Firestore rules (`firestore.rules`) and enable Firebase Storage rules in the Firebase Console if you plan to upload image files directly from the Admin Panel (pasting HTTPS image URLs also works).

---

## Routing & Asset Notes

- Uses **`HashRouter`**, so every page (`#/mobiles`, `#/brands/samsung`, `#/product/samsung-galaxy-s25-ultra`, `#/accessories`, `#/services`, `#/emi`, `#/about`, `#/contact`, `#/admin`) loads and refreshes cleanly on GitHub Pages without server-side configuration.
- Configured with **`base: './'`** in `vite.config.ts` so all CSS, JavaScript, and image paths resolve accurately on root sites, repository subpaths (`username.github.io/repo/`), and custom domains.
- **`.nojekyll`** prevents GitHub Pages from ignoring any static files or folders.
- **`404.html`** redirects stray non-hash URLs smoothly back to the website.
- Fonts (**Plus Jakarta Sans** and **DM Sans**) load via Google Fonts CDN with clean system fallbacks.
