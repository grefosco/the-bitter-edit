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

Make recipe and design edits in `index.html`. **Increment both `BUNDLED_VERSION` in `index.html` and `APP_VERSION` and `CACHE` in `sw.js`** whenever cached files change. Current version: `1.5.0`, cache `bitter-edit-v8`. After GitHub Pages deploys, open Overview → Check for updates. Tap Install available update when prompted. The app reloads under the new service worker; confirm offline access in airplane mode.

The inventory is based on published menu information, **not real-time bar stock confirmation**. Verify off-menu availability and cross-bar ingredient sharing with the bartenders.

## Display conventions

Cocktail ratios are explicitly specified only for easy-to-explain recipes (such as Negroni 1:1:1, Boulevardier 1.5:1:1 and Black Manhattan 2:1). Measurements in ml and oz remain authoritative. The header displays the running service-worker version when available, including while offline; the Overview update panel retains its update controls.

## v1.4.0 — Palate and filters

- Brief explicitly avoids fennel, anise/licorice, coffee and cacao/chocolate notes.
- Removed cacao-forward cocktails, the absinthe-led Sazerac and Improved Whiskey Cocktail, Cynar Highball, and soda-based Americano.
- Added exploratory spirit swaps including mezcal, tequila, aged rum and cachaça. **Cachaça is not confirmed** in published resort inventories; cross-bar combinations need verification.
- Both cocktail sections support simultaneous search and filtering by bar, base spirit and sensory notes.

### v1.4.1 follow-up

Updated the Smoke & Mirrors recommendation to avoid cacao and absinthe signatures and expanded bilingual bartender guidance with the user's flavor exclusions.

## v1.5.0 — Non-gin Chartreuse cocktails

Added Greenpoint, Final Ward, a whiskey-forward Tipperary, and an experimental Reposado & Chartreuse Martini to Discovery. All four clearly disclose cross-bar ingredient requirements; unconfirmed orange bitters and potentially anise-like Chartreuse notes are flagged. Existing filters work automatically from ingredients and flavor tags.
