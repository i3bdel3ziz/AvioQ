# Doha Bank – QR Privilege Club Calculator

A single-page tool for the Doha Bank Qatar Airways Privilege Club Visa Infinite card:

- **Calculate** – Avios and Qpoints from a QAR spend (or spend from Avios), with tier progress and first-year bonuses.
- **Tracker** – monthly allowances (cinema, gym, valet, car wash) and card-year goals (fee waiver, Gold fast-track, Qpoints cap).
- **Benefits** – travel, lifestyle and shopping benefits as published by Doha Bank.
- **Valet** – every eligible Mr Valet / Wait Valet location with a Google Maps link, search, favourites and a one-tap "log a use".
- **Rates** – earn rates and the rules behind the numbers.

English and Arabic (RTL). Light and dark mode. Installable on a phone as an app.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JS). No build step. |
| `manifest.json` | Makes the page installable ("Add to Home Screen"); includes shortcuts to Valet and Tracker. |
| `sw.js` | Service worker: caches the app so it opens offline. |
| `icon-*.png` | App icons. |

## Deploy on GitHub Pages

1. Create a new repository (for example `qr-avios`) and upload these files to its root.
2. In the repository go to **Settings → Pages**.
3. Under **Build and deployment**, set *Source* to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/qr-avios/`.
5. On your phone open that address, then **Share → Add to Home Screen** (iOS) or the **Install app** prompt (Android). Open `…/#valet` to land on the valet list.

Every later change is just a commit to `main`; Pages redeploys automatically. If a change does not show on an installed copy, bump `CACHE` in `sw.js` (for example `qr-avios-v2`) so the service worker refreshes.

## Where your data lives

On GitHub Pages the tracker, favourites and settings are stored **in the browser you use** (localStorage). They are not sent anywhere. To move them to another device, open **Tracker → Move my data to another device**, copy, paste on the other device, Apply.

(When the same file is viewed inside claude.ai it also syncs to the signed-in account; that path is simply skipped on GitHub.)

## Updating rates or benefits

All figures are in `index.html`:

- Earn rates and bonuses: the `CARD` object near the top of the script.
- Monthly allowances: `DEFAULT_CAPS`.
- Benefit descriptions and valet locations: the `BEN` array (English and Arabic text side by side).
- Official source links: the `SRC` array.

Sources: Doha Bank card features and offer pages, and the Qatar Airways Privilege Club partner page, checked October 2026.
