# 2027 Upskilling Checklist — Offline Android PWA

A self-contained, zero-dependency Progressive Web App (PWA) built from your 46-item quarter-by-quarter 2027 upskilling plan.

## Files Included
- `index.html` — Complete mobile-first app (46 items, 9 categories, search, quarter dashboard, weekly study timer/log, dark/light mode, per-item notes, JSON export/import).
- `manifest.json` — Android install metadata (`display: standalone`, icons, theme color).
- `sw.js` — Offline Service Worker (caches every app file locally so it works offline).
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — Android launcher & adaptive icons.
- `README.md` — This setup guide (optional on GitHub Pages).

## How to Install on Your Samsung Galaxy S23 Ultra (Free, ~3 Minutes)
1. **Unzip** this archive on your Windows 11 laptop.
2. Create a new **GitHub** repository (e.g. `upskilling-2027`), upload all 6 app files (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`) directly into the root of the repository (not inside a subfolder), and commit.
3. In the repository, go to **Settings → Pages**. Under *Build and deployment*, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
4. Wait ~1–2 minutes until GitHub shows your HTTPS URL: `https://<your-username>.github.io/upskilling-2027/`.
   *(Note: Free GitHub Pages sites are publicly accessible URLs—safe here because all checkmarks, notes, and logged hours stay locally on your phone, never on GitHub.)*
5. Open that URL on your **Samsung Galaxy S23 Ultra** (do not use Incognito mode):
   - **Google Chrome:** Tap **⋮** (top right) → **Add to Home screen** / **Install app** → **Install**.
   - **Samsung Internet:** Tap the **+** icon in the address bar (or menu → **Add page to → Home screen**).

## Optional: Turn Into a Sideloadable `.apk`
If you prefer an `.apk` file over browser WebAPK install, paste your live GitHub Pages URL into **PWABuilder** (`pwabuilder.com`), choose **Package for stores → Android**, and back up the signing key for future updates. Keep in mind that without placing `/.well-known/assetlinks.json` at the matching domain/path (note: GitHub project subpaths like `/repo-name/` don't serve root `/.well-known/`—you need a root site like `username.github.io` or a custom domain/Cloudflare Pages/Netlify), a Wrapped Trusted Web Activity APK may display a browser address bar.

## Data Privacy & Backups
- Everything (checkmarks, notes, study hours, theme) saves locally in your phone's browser storage (`localStorage`). Nothing leaves your device.
- Periodically tap **Backup → Export** to save a `.json` copy before clearing browser data or changing phones.
