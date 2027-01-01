# Handoff — VaultCode Gift Cards

## Source of truth / repo
- Canonical folder: `C:\Users\Max Smith\Desktop\vaultcode-giftcards-site` (git repo)
- GitHub: https://github.com/Legoman910/vaultcode-giftcards (public)
- Branches: `dev` and `main` (both pushed/synced; local currently on `dev`)
- Netlify project: `vaultcode-giftcards` (site was set **Private**). Production deploys are **paused** on Netlify due to credits used (main pushes were skipped by Netlify).

## What’s done
- Locked canonical site copy and connected GitHub↔Netlify. Safe workflow: `dev` → preview → `main`.
- Store/catalog: Amazon/Steam/Google Play (USA), $10–$50, price = half value, pre-orders open, no custom requests.
- Payment addresses confirmed (no change needed):
  - SOL: `7wmV7VEfKhN3DqRZbUJrk188ZEyhGmaFMiaMCFAtv74W`
  - BTC: `bc1qrfnpzdq04sgr9k96hgkflag3xgynur493826fh`
  - ETH/BNB/BASE: `0x7fd3b65714fd28e5A57795069a1ebE4FaA293d67` (same EVM address, intentional)
- Replaced mailto order flow with a real form + order ID + thank-you page.
  - Netlify Forms version tested end-to-end on dev preview (submission captured in Netlify; email notification configured to `legoman910@protonmail.com`).
  - No-cost fallback deployed in code: **FormSubmit** form backend + **GitHub Pages** deploy workflow (commit `ee1493f` on `main`/`dev`).
- Branding/QA: favicon/OG/404, copy fixes, form validation/labels.
- Runbook: `README.md`. Master plan: `vaultcode-master-plan.html` and `VaultCode-Master-Plan.pdf` on Desktop.

## Current live/deploy status
- **Netlify production:** not updated with latest form due to paused credits.
- **GitHub Pages:** workflow added (`.github/workflows/pages.yml`, deploys on `main`). Confirm it’s enabled/live (expected URL: `https://legoman910.github.io/vaultcode-giftcards/`).

## Manual steps needed (blocked on you)
1. **GitHub Pages:** GitHub repo → Settings → Pages → Source = **GitHub Actions** (if not already enabled). Confirm site loads.
2. **FormSubmit (one-time):** first form submission sends a confirmation email to `legoman910@protonmail.com` — click to confirm. After that, orders email to you.
3. If staying on Netlify instead: wait for credits reset/upgrade, then deploy `main`.
4. Optional: replace FormSubmit with Web3Forms (needs a Web3Forms access key) for a nicer dashboard.

## Next recommended work
- Confirm GitHub Pages live + do a real test order submission (then delete test).
- Add/verify order handling process (payment verification, delivery, refund/replacement tracking).
- Add basic abuse protection beyond honeypot, domain/HTTPS, 2FA on accounts, monitoring.
- Real end-to-end small crypto test before taking normal orders.

## Debug log — 2027-01-01
- Fixed blank order ID in the price summary on first load (it was generated after rendering).
- Fixed corrupted text: `Don?t`, `You?ll`, `We?ll` in index.html and `Thanks ? ... We?ll` in thank-you.html.
- Fixed duplicate `cryptoAsset` id / stale JS reference.
- Fixed absolute asset/root links that broke under a GitHub Pages project path; the 404 home link now detects Netlify vs GitHub Pages.
- Fixed the GitHub Pages workflow to deploy only site files (no HANDOFF/README/archive).
- Verified in headless Chromium: price updates, payment tabs/copy, empty-submit validation, FormSubmit payload, thank-you order ID/email, 404 page.
- Manual: confirm the first FormSubmit submission email to legoman910@protonmail.com so orders start arriving.

## Desktop cleanup note
- Older duplicate folders `VaultCode` and `VaultCode-netlify` were archived into `vaultcode-giftcards-site/_archive_old_copies/` and removed from Desktop (newest canonical kept).
