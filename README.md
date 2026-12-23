# My Finance — offline personal finance prototype

## Included
- Overview: assets, liabilities, net worth, monthly expenses
- Income and expense entry
- Assets and investments register
- Home-loan payoff estimator with optional extra monthly prepayment
- PPF and EPF projection calculators
- Financial goals tracker
- JSON export and restore

## Run immediately
1. Copy `index.html` to your Android phone.
2. Open it in Chrome (or another modern browser).
3. Data is stored in that browser's local storage on that device.
4. Keep regular JSON backups using the Backup tab.

This is an offline browser prototype, not yet a signed native Android APK. To make a native APK, import this UI into a Flutter/Android project and build/sign it with Android tooling.

## Important limitations
- No bank connectivity, automatic account sync, live market prices, or tax advice.
- Local browser storage is not encrypted. Use device screen lock and do not store passwords, PINs, OTPs or full card details.
- Exported JSON backups are not encrypted; store them securely.
- Projections are estimates and use editable assumptions.
