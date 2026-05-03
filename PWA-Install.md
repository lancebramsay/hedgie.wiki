# PWA Install

Open Hedgie can be installed to your home screen or desktop as a Progressive Web App (PWA). Once installed it opens in its own window without a browser, launches faster, and works fully offline.

---

## Android / Desktop (Chrome, Brave, Edge)

A 📲 button appears in the Open Hedgie tab bar when your browser supports installation.

1. Tap or click the **📲 button**
2. Confirm the install prompt
3. Open Hedgie appears on your home screen or desktop

Once installed the button disappears automatically and won't reappear.

---

## iOS / iPadOS (Safari)

Apple does not provide a programmatic install API — the Add to Home Screen option is only accessible through the browser's own Share button. A blue instruction banner appears at the top of the page guiding you through the steps:

1. Tap the **Share** ⬆ button in the Safari toolbar (bottom center on iPhone, top right on iPad)
2. Scroll down and tap **Add to Home Screen**
3. Confirm the name and tap **Add**

Open Hedgie then appears on your home screen with the hedgehog icon and the name "Open Hedgie 🦔".

> **Safari only on iOS.** Other iOS browsers (Chrome, Brave, Firefox) do not support Add to Home Screen from their share sheets. If you're using a different browser, open the page in Safari first.

Once the app is running in standalone mode (opened from the home screen icon), the install banner automatically hides.

---

## iPadOS 13+

On iPad running iPadOS 13 or later, the desktop-mode user agent can make detection tricky. Open Hedgie uses both the user agent string and `navigator.maxTouchPoints > 1` to detect iPad in desktop mode, so the install banner should appear correctly regardless of which desktop mode setting you have enabled.

---

## After installing

- The app opens in a standalone window without the browser toolbar
- All features work exactly the same as the browser version
- Sync, backups, and settings are all preserved — the PWA and browser version share the same `localStorage`

---

## Keeping the PWA up to date

iOS Safari caches PWA content aggressively. If Open Hedgie appears to be showing a stale version after an update:

1. Open the app
2. Settings → Data → **⟳ Force refresh**

This busts the cache and loads the latest version from the server.

Alternatively, you can open [hedgie.pages.dev](https://hedgie.pages.dev) directly in Safari (not from the home screen icon) and the browser will fetch the latest version normally.

---

**→ Next:** [[Data Management]] — Backing up your data
