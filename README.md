# Star Vanguard — GitHub Pages Bundle

## Deploy to GitHub Pages
1. Extract all files in this archive (including `.nojekyll`) directly into the root of your GitHub repository.
2. Commit and push to your `main` branch.
3. In your repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
5. Visit `https://<your-username>.github.io/<your-repo>/` once the deployment finishes.

## Included Files
- `index.html` — Self-contained 3D rail shooter game with safe-area & PWA metadata
- `manifest.json` — Web App Manifest using relative `./` paths for project subpath hosting
- `sw.js` — Service worker for asset caching
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `icon.svg`, `icon-192.png`, `icon-512.png` — App icons
