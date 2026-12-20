# Money Space

A personal envelope-budgeting web app in Japanese yen. Record income and expenses; salary is split automatically across budget categories, unused monthly budgets move into protected Main Savings at month end, and rollover funds accumulate toward goals.

## Features
- Opening balance setup separate from monthly salary allocation
- Automatic salary splitting (whole-yen, no rounding loss); bonuses and other income go to Main Savings
- Monthly-reset and rollover categories, with automatic month-end close (idempotent, recalculated for late receipts)
- Safe-to-spend cards, live expense preview, over-budget acknowledgement
- Can I Afford This? simulator, goals, fund transfers
- Subscriptions with auto-recorded renewals (no duplicates), recurring transactions
- Monthly and yearly reports with suggestions, reconciliation, JSON backup export/import
- Foreign-currency expenses store original amount and rate

## Storage
Data is saved in the browser (localStorage). Export a backup regularly from Settings.
Cross-device sync is not included yet.

## Run locally
It is a single static file. Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Deploy to Vercel
Import this repository in Vercel. No build step is needed: framework preset "Other", output directory `.`.
