# My Library — iPhone Home Screen app

This is a Progressive Web App (PWA) package. iPhone Safari can add it to the Home Screen after it is hosted at an HTTPS address.

## Install on iPhone
1. Publish the contents of this folder to a static HTTPS host (for example, GitHub Pages, Netlify, or Cloudflare Pages).
2. Open the published `https://...` address in **Safari** on your iPhone.
3. Tap **Share** → **Add to Home Screen**.
4. If shown, turn on **Open as Web App**, then tap **Add**.

## Files
- `index.html` — the library app
- `manifest.webmanifest` — app name, icon, and standalone display settings
- `service-worker.js` — caches the app shell for repeat/offline opening
- `icons/` — iPhone and PWA icons

## Notes
- A local HTML file opened from Files cannot be installed as a Home Screen web app; the app must be served from HTTPS.
- Your library data remains in browser storage on that device. Export/backup important books before clearing Safari website data or changing devices.
- The app shell can open offline after its first successful load, but URL importing requires an internet connection and some story sites block browser fetching. EPUB rendering may also need its external EPUB.js library to be available.
