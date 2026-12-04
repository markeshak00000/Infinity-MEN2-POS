# INFINITY MEN2 POS — Enhanced Edition

Developed by **ENG. Mark Eshak / INFINITY MEN2**.

A mobile-first, bilingual (Arabic / English) point-of-sale and retail management front-end demo.

## What's improved in this edition

- **Local persistence:** product, customer, sale, held-order, settings and language data are saved in this browser on this device using `localStorage`.
- **Accurate report periods:** today, yesterday, last 7 days, current month and all-time filters now use sale timestamps instead of returning every sale.
- **Real 7-day chart:** chart bars are calculated from recorded sales; no synthetic sales values are generated.
- **Historical cost snapshots:** sale records store the product cost at checkout so later cost edits do not rewrite past profit calculations.
- **Refund accounting:** refunds restore item quantities and reverse the related customer's order count, total spend and loyalty points.
- **Safer product editing:** validates names, positive prices, non-negative cost/stock/thresholds and duplicate barcodes.
- **Barcode scanner keyboard support:** focus the POS product search input, scan a barcode with a keyboard-emulating scanner, and press Enter; the matching product is added.
- **JSON backup:** export/download a JSON backup and import a saved JSON backup file or paste its contents.
- **CSV sales report:** download the sales history as a CSV file for spreadsheet review.
- **Receipt printing:** open a clean print view for a completed sale.
- **PWA shell:** manifest, install metadata, original app icons and a service worker for offline app-shell access after the first successful visit.
- **Mobile polish:** touch improvements, visible keyboard focus, reduced-motion support, and a wider layout on tablet/desktop screens.

## Run locally

Open `index.html` in a modern browser. For service-worker/PWA behavior, run the folder from a local HTTP server or publish it over HTTPS (for example, GitHub Pages).

## Publish to GitHub Pages

Upload the contents of this folder to the root of your `Infinity-MEN2-POS` repository, preserving this structure:

- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `assets/icon-192.png`
- `assets/icon-512.png`

Commit and push the changes. GitHub Pages will serve the updated app at the existing project URL.

## Data and security notes

- This is still a **front-end demo**, not a production financial system.
- Data is stored in the current browser profile on the current device only. It is not synced to other devices and there are no user accounts or server-side database.
- Clearing browser site data, using private browsing, changing browsers or devices may remove or hide local data. Download backups regularly.
- Cash/card/wallet are recorded as payment methods for demo purposes. The app does not connect to a payment processor or charge cards/wallets.
- The barcode flow supports scanners that behave like a keyboard. Camera-based scanning has not been added.
- The print feature uses the browser print dialog. It does not connect directly to a receipt printer driver.
- Offline app-shell caching starts only after the first successful HTTPS visit and service-worker installation.
- Sales reports are operational summaries, not certified accounting or tax reports.

## Suggested smoke test

1. Add a test product with a unique barcode.
2. Add it to the cart using search, then test a keyboard barcode scanner (or paste the code and press Enter).
3. Complete a cash sale and verify change.
4. Reload the page and confirm the product and sale remain.
5. Open Reports and try Today / Yesterday / Week / Month / All.
6. Refund the test sale and verify stock/customer totals are adjusted.
7. Download a JSON backup, change a test item, then import the backup.
8. Open the sale receipt and test print preview.
9. Download the CSV report and open it in Excel or Google Sheets.
