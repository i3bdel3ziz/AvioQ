# AvioQ

A single-page tool for the Doha Bank Qatar Airways Privilege Club Visa Infinite card:

- **Calculate** – Avios and Qpoints from a QAR spend (or spend from Avios), with tier progress and first-year bonuses.
- **Tracker** – monthly allowances (cinema, gym, valet, car wash) and card-year goals (fee waiver, Gold fast-track, Qpoints cap).
- **Benefits** – travel, lifestyle and shopping benefits as published by Doha Bank.
- **Valet** – every eligible Mr Valet / Wait Valet location with a Google Maps link, search, favourites and a one-tap "log a use".
- **Rates** – earn rates and the rules behind the numbers.

English and Arabic (RTL). Light and dark mode. Installable on a phone as an app.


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
