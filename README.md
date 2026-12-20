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

## Storage and sync
With Supabase configured (`window.MS_CONFIG` near the bottom of `index.html`), you sign in with an emailed link and your data syncs across devices. Each user can only read their own rows (row level security).
Without configuration, or if you choose "Use without signing in", data is saved in the browser only. Export a backup regularly from Settings either way.

### Supabase setup
Tables: `ms_meta` (one settings row per user) and `ms_tx` (one row per transaction), both with RLS policies `auth.uid() = user_id`, and added to the `supabase_realtime` publication. Set Authentication > URL Configuration > Site URL and Redirect URLs to the deployed site.
Only the publishable (anon) key belongs in the code. Never commit the service_role / secret key.

## Run locally
It is a single static file. Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Deploy to Vercel
Import this repository in Vercel. No build step is needed: framework preset "Other", output directory `.`.

## Install on your phone
Open the site and use **Add to Home Screen** (Safari share menu on iPhone, or the Chrome menu on Android). It opens full screen like an app.
