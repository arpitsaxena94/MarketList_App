# MarketList PWA

## Included
- Original MarketList app interface and shopping-list features
- PWA manifest and app icons
- Service worker for app-shell caching and offline launch
- Install prompt button where supported
- Existing shopping data remains in browser localStorage on that device

## Run locally
PWA service workers require HTTPS or localhost. Do not open `index.html` directly with `file://`.

### Option A: Python
Open PowerShell in this folder:
```powershell
py -m http.server 5500
```
Then open http://localhost:5500

### Option B: Node
```powershell
npx serve .
```

## Install
1. Open the app URL in Chrome.
2. Wait for the service worker to register (first load needs internet/local server).
3. Select **Install App** if the button appears, or Chrome menu → Install app / Add to Home screen.

## Deploy
Upload the contents of this folder to any static HTTPS host (for example GitHub Pages, Netlify, or a static hosting service). Keep `index.html`, `manifest.webmanifest`, `sw.js`, and `icons/` at the same site root.

## Offline note
After the first successful online load, the app shell is cached and the app can reopen offline. Shopping list records use localStorage, so they remain on the same browser/device and are not synced across devices.
