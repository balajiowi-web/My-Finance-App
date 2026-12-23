# My Finance update: automatic balance calculation

- Current balance = opening balance + all recorded income - all recorded expenses.
- Set the opening balance to the bank balance before the transactions tracked in this app.
- The transaction form previews the balance after the entered income or expense.
- Saving or deleting a transaction recalculates the balance immediately.
- Existing local finance data is preserved because the app keeps the same local storage key.

## Publish the update
1. Open your `my-finance-app` repository on GitHub.
2. Choose Add file → Upload files.
3. Upload the updated `index.html` and `service-worker.js`, replacing the old versions.
4. Commit the changes.
5. Wait for GitHub Pages to publish, then open the app in Safari while online and refresh/reopen it.

Do not reset the app or clear Safari website data. Your existing local finance records remain in the same on-device browser storage.

This release tracks one overall balance. Separate balances for multiple bank accounts can be added as a later feature.
