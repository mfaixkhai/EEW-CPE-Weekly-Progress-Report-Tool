# JET Progress Checker

WEB APP Live at https://mfaixkhai.github.io/EEW-CPE-Weekly-Progress-Report-Tool/

Installable web app (PWA) for checking JET report progress:

- **Single Can**: progress per item and pipe (Cutting, Marking, Forming, Welding, Calibration, Expander, NDT, Final Control).
- **CW**: progress per CW Item and sub pipe (Cutting, Fit up, Welding, NDT, Final Control).

The .xlsx file is read on the device and never uploaded anywhere. After the first visit the app works offline.

## Hosting (GitHub Pages)

1. Repo **Settings → Pages**.
2. Source: **Deploy from a branch**, pick the branch and `/ (root)`, then Save.
3. Open the URL shown there, e.g. `https://<user>.github.io/EEW-CPE-Weekly-Progress-Report-Tool/`.

Any static host works (Netlify, Cloudflare Pages, an internal web server). It must be served over HTTPS for install and offline support.

## Install

- **Android / Chrome / Edge**: tap **Install app** in the page, or browser menu → *Install app* / *Add to Home screen*.
- **iPhone / iPad (Safari)**: Share → *Add to Home Screen*.
- On desktop Chrome/Edge, the installed app can open `.xlsx` files directly (right click → Open with).

## Updating

After changing any file, bump `VERSION` in `sw.js` so installed copies pick up the new version.

## Files

| File | Purpose |
|---|---|
| `index.html` | The app |
| `manifest.webmanifest` | App name, icons, install settings |
| `sw.js` | Service worker (offline cache) |
| `vendor/xlsx.full.min.js` | SheetJS 0.18.5 (Apache-2.0), bundled for offline use |
| `icons/` | App icons |
