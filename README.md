# TAX CALCULATION — by YAGNESH PIPROTAR

Offline Indian income tax computation, advance tax, and planning tool packaged as a **Progressive Web App (PWA)** ready for **GitHub Pages**.

## Files to Upload to Your GitHub Repository

Upload **only** these web/PWA files (do not upload private Excel workbooks or notes unless you intend to share them publicly):

```text
index.html
manifest.json
sw.js
favicon.ico
.nojekyll
README.md
icons/
  icon.svg
  icon-192.png
  icon-512.png
  icon-maskable-192.png
  icon-maskable-512.png
  apple-touch-icon.png
  favicon-16x16.png
  favicon-32x32.png
```

> All paths in `index.html`, `manifest.json`, and `sw.js` are relative (`./...`), so the PWA works both on a project URL (`https://<username>.github.io/<repo>/`) and a root site (`https://<username>.github.io/`).

## How to Host on GitHub Pages

1. Create a new repository on GitHub (for example, `tax-calculation`).
2. Upload the files above to the root of the `main` branch (preserving the `icons/` folder).
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
6. Wait 1–2 minutes and open your live URL:
   `https://<your-username>.github.io/<repo-name>/`

## How to Install as an App (PWA)

- **Desktop (Chrome / Edge):** Click the **Install App** button in the top header (or the install icon in the browser address bar).
- **Android (Chrome):** Tap **⋮ → Install app / Add to Home screen**.
- **iPhone / iPad (Safari):** Tap **Share → Add to Home Screen**.

Once opened online once, the entire tool works **100% offline**, and all saved computation data remains in your browser's local storage.

## Updating the App Later

Whenever you update `index.html`:
1. Bump `CACHE_NAME` in `sw.js` (e.g., `"tax-calculation-v1"` → `"tax-calculation-v2"`).
2. Commit and push the updated `index.html` and `sw.js` to GitHub.
3. Users will automatically receive the latest version the next time they open the app online.
