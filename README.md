# Hitung Kas — PWA v1.0.0

Rupiah kencleng counter: live totals per keystroke, configurable denominations, labels (Utama, Jumat, Taman, Parkir), history, and a WhatsApp-ready rekap.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, icon, colours, standalone mode |
| `sw.js` | Service worker, makes the app open offline |
| `icons/` | 192 and 512 px icons, plus a maskable one for Android |

A PWA must be served over HTTPS (or localhost) for the service worker and "Install app" to work. Opening `index.html` straight from a file manager will run the counter, but it will not install or work offline.

## Hosting option A: GitHub Pages (recommended)

1. Create a public repository, e.g. `hitung-kas`, on github.com.
2. Upload all files in this folder (keep the `icons/` folder) to the repository root.
3. Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
4. After a minute the app is live at `https://<username>.github.io/hitung-kas/`.

## Hosting option B: Netlify Drop (no Git)

1. Open https://app.netlify.com/drop and sign in.
2. Drag this whole folder onto the page.
3. You get an `https://<random-name>.netlify.app` address. Rename it under Site settings if you like.

## Install on Android

1. Open the hosted address in Chrome.
2. Tap the menu (⋮) → "Install app" (or "Add to Home screen").
3. Launch "Hitung Kas" from the home screen. It opens full screen and works without internet after the first visit.

## Releasing an update

1. Change the files.
2. In `sw.js`, bump `VERSION` (e.g. `hitung-kas-v1.0.1`). Without this, phones keep the cached old version.
3. Upload the changed files. The phone picks up the update on the next launch; close and reopen the app once if it doesn't show yet.

## Data

Counts, labels and history are stored in the phone's browser storage for this app's address only. They are not synced, and uninstalling the app or clearing Chrome's site data erases them. Changing the hosting address also starts with empty data.
