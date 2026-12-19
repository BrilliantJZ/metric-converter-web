# Metric converter (web)

Imperial ⇄ metric converter for phone and computer browsers. Same interface as the
ESP32-S3 7" touchscreen converter: ft·in → mm/cm/m, metric → ft·in (rounded to 1/4–1/32"),
L × W area, and ft² ⇄ m², with a tap-to-edit history.

Live site: https://brilliantjz.github.io/metric-converter-web/

## Install on a phone
- **iPhone/iPad:** open the site in Safari → Share → **Add to Home Screen**. It then opens full screen with no browser bars and works offline.
- **Android:** open in Chrome → ⋮ menu → **Install app** (or Add to Home screen).

History is saved on each device separately (browser storage).

## Files
- `index.html` – the whole app (HTML, CSS, JS in one file)
- `manifest.webmanifest`, `icons/` – home-screen app name and icons
- `sw.js` – offline support. **Bump `VERSION` in `sw.js` whenever you change the site.**
