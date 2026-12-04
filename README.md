# The Bitter Edit

A mobile-first, offline-capable cocktail companion for SLS Playa Mujeres.

## Deployment

The website is entirely static, with no build step or external dependencies.

**Netlify:** Connect this GitHub repository, deploy the `main` branch, leave the build command blank, and use `.` as the publish directory. Netlify redeploys whenever changes are pushed.

**GitHub Pages:** Go to Settings → Pages → Deploy from a branch → `main` → `/(root)`.

## Install on iPhone

Open the published HTTPS address in **Safari**, use Share → **Add to Home Screen**, and launch from the new icon. Open the app online until it reports *Offline ready*, then test reopening in Airplane Mode.

## Files

- `index.html`: dashboard, recipes, bar inventories and interactive UI.
- `manifest.webmanifest`: app installation metadata.
- `sw.js`: offline service worker and cache.
- `icon.svg`: vector app icon.

## Updating

Make recipe and design edits in `index.html`. **Increment both `BUNDLED_VERSION` in `index.html` and `APP_VERSION` and `CACHE` in `sw.js`** whenever cached files change. Current version: `1.2.0`, cache `bitter-edit-v3`. For subsequent versions, remove the one-time migration `self.skipWaiting()` from the service worker install handler so users can choose when to activate a downloaded update. After GitHub Pages deploys, open Overview → Check for updates. Tap Install available update when prompted. The app reloads under the new service worker; confirm offline access in airplane mode.

The inventory is based on published menu information, **not real-time bar stock confirmation**. Verify off-menu availability and cross-bar ingredient sharing with the bartenders.

## Recipe parts

Each recipe displays ml and oz plus a simplified whole-number ratio for its main fixed-quantity ingredients (7.5 ml or more). Drops, dashes, rinses, syrup micro-measures, variable ranges, and unpublished house portions stay in absolute units. The same ratio appears in the Spanish bartender view.
