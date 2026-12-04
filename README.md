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

Make recipe and design edits in `index.html`. **Increment the cache name in `sw.js`** (e.g. `bitter-edit-v2`) whenever any cached file changes. After deploying, visit the app online and close/reopen it to activate the updated version.

The inventory is based on published menu information, **not real-time bar stock confirmation**. Verify off-menu availability and cross-bar ingredient sharing with the bartenders.
