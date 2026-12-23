# Velvet Eclipse

A local-first, vintage-gothic productivity journal and fictional mystery experience.

## Run locally
1. Install Node.js (LTS).
2. Open this folder in a terminal.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL printed by Vite.

## Build
Run `npm run build`. The production site is generated in `dist/`.

## Deploy with GitHub Pages
This project uses Vite with a relative base path. Upload the project files to a GitHub repository, enable GitHub Pages with a GitHub Actions workflow for Vite, and deploy the `dist` output.

## Notes
Data is stored in this browser's LocalStorage. It is not synced between devices. The included monthly case is a starter mystery; add more monthly case data in `src/App.tsx` to expand the mystery library.
