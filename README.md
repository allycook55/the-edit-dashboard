# The Edit — Personal Dashboard (Phase 1)

A free, local-first Progressive Web App starter. It uses browser IndexedDB directly; no React build step, account, database service, bank connection, or subscription is required.

## Included in this first build
- Home overview with editable top-three priorities and quick note
- Manual home-savings goal and balance snapshot
- Manually entered account balances and expense items
- Career salary targets and development-item list
- AM/PM skincare checklist and simple sleep log
- Life experiences list
- Weekly planning checklist and notes
- JSON export/import backup
- PWA manifest and service worker for home-screen use/offline shell

## Important storage details
- Dashboard data is stored in IndexedDB in the browser on the device.
- It does **not** sync between iPhone and PC.
- Browser data can be lost if website data is cleared, so export backups periodically.
- IndexedDB is not an encrypted vault. Protect the device with its passcode and do not store passwords, full account numbers, or highly sensitive identity documents here.
- The app shell can be hosted free on an HTTPS static host. Hosting serves the app files; the dashboard records remain local to the browser.

## Preview locally
For a quick desktop preview, run a local static server in this folder, then open its URL. For PWA installation on iPhone, publish the folder to an HTTPS static host, open that URL in Safari, tap Share → Add to Home Screen.

## iPhone installation
1. Publish the folder contents to a static HTTPS host.
2. Open the site in Safari on iPhone.
3. Tap Share → Add to Home Screen.
4. Tap Add.

## Next build phase
Add validated home affordability / mortgage / closing-cost calculators, configurable bill reminders and pay-cycle tracking, editable routines, career competency matrix, and richer charts. Confirm current financial inputs before pre-populating any values.


## Next phase: Finance + Projects
This update adds mortgage payment, down payment/closing-cost and rough affordability estimates; manual paycheck and bill tracking; and a Projects workspace with categories, status, target dates, descriptions, notes, task checklists, and multiple photo attachments.

Project photos are resized in the browser before being saved into the same local IndexedDB app state. The existing JSON export/import includes project photos as part of the state. Photos can still use significant device storage, and browser storage is not an encrypted vault. Keep image sizes reasonable, export backups regularly, and store backups privately. The dashboard still does not sync between devices.

The finance calculators are estimates for planning only and are not a loan offer or mortgage preapproval. Confirm all inputs and assumptions independently.
