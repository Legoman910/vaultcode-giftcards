# Handoff — VaultCode Gift Cards

## Source of truth / repo
- Canonical folder: `C:\Users\Max Smith\Desktop\vaultcode-giftcards-site` (git repo)
- GitHub: https://github.com/Legoman910/vaultcode-giftcards (public)
- Branches: `dev` and `main`; local main is at `db7b5a7`. GitHub Pages deploys from `main`; HTTPS enforced.
- Netlify project: `vaultcode-giftcards` exists but production is paused/private and is **not** the live site.

## What's done
- Locked canonical site copy and connected GitHub↔GitHub Pages. Safe workflow: `dev` → preview/verify → `main`.
- Store/catalog: Amazon/Steam/Google Play (USA), $10–$50, price = half value, orders open, no custom requests.
- Payment addresses confirmed (no change needed):
  - SOL: `7wmV7VEfKhN3DqRZbUJrk188ZEyhGmaFMiaMCFAtv74W`
  - BTC: `bc1qrfnpzdq04sgr9k96hgkflag3xgynur493826fh`
  - ETH/BNB/BASE: `0x7fd3b65714fd28e5A57795069a1ebE4FaA293d67` (same EVM address, intentional)
- Replaced mailto order flow with a real form + order ID + thank-you page.
  - Current live backend: **Web3Forms** free form backend (`https://api.web3forms.com/submit`), with a public access key configured in `index.html`.
  - Custom redirect to `thank-you.html` verified end-to-end on live (test order `VC-20270101-100002-K496I`).
  - FormSubmit and Netlify Forms are no longer the live flow. FormSubmit remains NXDOMAIN as a historical outage; server-side Web3Forms API requests return 403 (Pro-only), but the browser/client-side form works.
- Branding/QA: favicon/OG/404, copy fixes, form validation/labels.
- Runbook: `README.md`. Master plan: `vaultcode-master-plan.html` and `VaultCode-Master-Plan.pdf` on Desktop.

## Current live/deploy status
- **GitHub Pages:** enabled and live; verified `https://legoman910.github.io/vaultcode-giftcards/` on 2027-01-01.
- **Web3Forms:** form `VaultCode Orders` exists under account `maxwellfsmith1996@gmail.com`; dashboard test submissions and the live redirect test were recorded. Notifications currently go to that Gmail address. `legoman910@protonmail.com` was added as a linked email but is unverified.
- **Netlify:** not updated with latest form due to paused credits; ignore for production.

## Manual steps needed (blocked on you)
1. **Web3Forms recipient:** confirm the notification address is intended. It is currently Gmail. If Protonmail is required, verify the linked email in the Web3Forms dashboard (verification email was sent; no mailbox access from this session).
2. **Web3Forms dashboard:** review submissions, delete/ignore test submissions, and confirm delivery to the chosen recipient.
3. If staying on Netlify instead: wait for credits reset/upgrade, then deploy `main`. Do not use Netlify for the current live site.
4. Monitoring: the recurring cron was stopped. Manual checks only; recreate a scheduled check if wanted.
5. Optional: replace Web3Forms with another backend if you need a different inbox or better abuse controls.

## Next recommended work
- Confirm the first real order notification arrives and that order ID/email/customer details match.
- Add/verify order handling process (payment verification, delivery, refund/replacement tracking).
- Add basic abuse protection beyond honeypot, domain/HTTPS, 2FA on accounts, monitoring.
- Real end-to-end small crypto test before taking normal orders.

## Debug log — 2027-01-01
- Fixed blank order ID in the price summary on first load (it was generated after rendering).
- Fixed corrupted text: `Don?t`, `You?ll`, `We?ll` in index.html and `Thanks ? ... We?ll` in thank-you.html.
- Fixed duplicate `cryptoAsset` id / stale JS reference.
- Fixed absolute asset/root links that broke under a GitHub Pages project path; the 404 home link now detects Netlify vs GitHub Pages.
- Fixed the GitHub Pages workflow to deploy only site files (no HANDOFF/README/archive).
- Verified in headless Chromium: price updates, payment tabs/copy, empty-submit validation, Web3Forms payload, thank-you order ID/email, 404 page.
- Manual: confirm the first real Web3Forms submission email and recipient so orders start arriving.
- Backend cutover: replaced FormSubmit with Web3Forms. `7406808` wired the backend with a placeholder key, `94d87db` added the real public key, `9ab6e48` added the custom redirect, `db7b5a7` updated the form comment. Verified live submission redirected to `thank-you.html` with order ID `VC-20270101-100002-K496I`.

## Desktop cleanup note
- Older duplicate folders `VaultCode` and `VaultCode-netlify` were archived into `vaultcode-giftcards-site/_archive_old_copies/` and removed from Desktop (newest canonical kept).
