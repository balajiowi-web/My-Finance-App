# My Finance – iPhone Home Screen App

## What this is
This is an installable Progressive Web App (PWA) for iPhone. Add it to the iPhone Home Screen from Safari; it opens in an app-like standalone window and its finance records are stored in that iPhone's Safari website storage.

## Important: one-time HTTPS hosting is required
iOS does not reliably support installing an offline PWA directly from a ZIP or a `file://` page. You must publish these app files at an HTTPS address and open that address in Safari once. The service worker then caches the app shell. After that, the app can open offline.

Hosting contains only the app program files. Your finance records are not uploaded to the hosting provider and the app has no cloud sync, analytics, login, or bank connection.

## Install on iPhone
1. Publish the contents of this folder (keep the `icons` folder) to any static HTTPS host you control, such as a private GitHub Pages repository or another static web host.
2. On the iPhone, open the published HTTPS URL in **Safari** (not an in-app browser).
3. Wait for the page to finish loading while online. This first visit downloads the app shell for offline use.
4. Tap **Share** (square with upward arrow).
5. Choose **Add to Home Screen**. If needed, scroll down in the Share sheet to find it.
6. Name it **My Finance**, ensure **Open as Web App** is enabled if that option appears, then tap **Add**.
7. Launch My Finance from the new Home Screen icon. Open it once while online before relying on offline access.

## Data and privacy
- Finance data is saved in local browser storage on this iPhone, under this app's website origin.
- No account, server-side database, cloud sync, or bank integration is included.
- Do not clear Safari website data for the app's domain; doing so can erase the local records.
- iOS may clear website storage in some circumstances. Use **Backup → Export backup** regularly and keep the JSON file in a secure location. The exported JSON is not password-encrypted.
- A backup file saved in Files/iCloud Drive is a separate copy; the live app data remains on the iPhone.
- Anyone who can unlock the iPhone and open the app may be able to see its data. This version does not provide a separate app PIN or Face ID lock.

## Included modules
Overview/net worth, income and expenses, assets/investments, home-loan payoff estimate, PPF and EPF projections, financial goals, and JSON export/restore. Currency display is INR.

## Calculation notes
Loan projection assumes a constant interest rate and monthly payments. PPF/EPF projections use a simplified monthly-compounding estimate, not the exact statutory PPF monthly-balance/annual-credit method or EPFO annual interest posting rules. Rates are editable assumptions and are not live rates. Verify official balances and statements before making financial decisions.

## Update the app
When you publish a new version, update the cache name in `service-worker.js` (for example, `my-finance-ios-v2`) and replace the hosted files. Open the app online once to receive the update.
