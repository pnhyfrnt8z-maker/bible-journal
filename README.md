# My Journal Bible v58.3

GitHub Pages-ready package.

## Publish
1. Create or open a GitHub repository.
2. Upload **all files and folders** from this ZIP (not the ZIP itself).
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Open the published GitHub Pages URL.

The app entry point is `index.html`. Keep `manifest.webmanifest`, `sw.js`, and the `icons` folder beside it.

Note: The service worker caches the app shell for offline reopening after the first successful online load. Content fetched from external sources may still require internet access.
