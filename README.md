# VaultCode Gift Cards - Source of Truth

This folder is the **real working copy** (source of truth) for the VaultCode gift-card site deployed on GitHub Pages.

## Live site / deploy
- **Live URL:** https://legoman910.github.io/vaultcode-giftcards/
- **GitHub repo:** https://github.com/Legoman910/vaultcode-giftcards
- **Deploy mode:** GitHub Pages from `main`; HTTPS enforced. Manual "Dropped files" is not used.
- **Netlify project:** `vaultcode-giftcards` exists but production is paused/private and is not the live site.
- **Web3Forms dashboard:** form `VaultCode Orders`, account `maxwellfsmith1996@gmail.com`; notifications currently go to that Gmail address. `legoman910@protonmail.com` is linked but unverified.

## Canonical source file
- `index.html` - the site page.

Provenance check (SHA256): `E1EC3A93F1D34441EE0E6915B2DC9CDB490B08AA4D1A1DD19A6F98CD24A536F0`
- Current `index.html`; matches the deployed GitHub Pages build at `db7b5a7`.

## Safe test version (workflow)
- **Production branch:** `main` (what goes live on GitHub Pages)
- **Test branch:** `dev` (safe place to make/check changes before going live)
- There is no Netlify branch preview for this workflow. Test on `dev` locally or with a temporary preview, then merge to `main` and push.

How to make changes safely:
1. Work on the `dev` branch in this folder.
2. Commit and push `dev` to GitHub.
3. Test locally or in a temporary preview.
4. Only when it looks right, merge `dev` into `main` and push `main`.
5. GitHub Pages rebuilds and publishes `main` to the live site.

## How to update prices / products
1. Open `index.html` on the `dev` branch.
2. Update the product cards (names, amounts, "you pay" text).
3. Update the order form `<select>` options for card and amount.
4. Update the price rule in the JavaScript (`getPayAmount()` / `updatePrice()`) if the pricing rule changes. The form also has hidden fields (`usd_to_pay`, `order_id`, `payment_address`) set by JS before submit.
5. Update the policy text if the offer changes.
6. Test on the dev preview, then merge to `main`.

## How to update payment addresses (VERY IMPORTANT)
1. Confirm the new address is correct and you control it.
2. In `index.html`, update the matching button in the payment section:
   - `data-asset`, `data-network`, `data-address`
3. Double-check the network name shown to customers.
4. Test: click the payment button, confirm the address and warning text change correctly.
5. Do a small real test transaction before taking normal orders.
6. Never change addresses quietly without a clear reason; keep a record.

Current addresses (confirm/verify before use):
- SOL (Solana): `7wmV7VEfKhN3DqRZbUJrk188ZEyhGmaFMiaMCFAtv74W`
- BTC (Bitcoin mainnet): `bc1qrfnpzdq04sgr9k96hgkflag3xgynur493826fh`
- ETH (Ethereum mainnet, EVM): `0x7fd3b65714fd28e5A57795069a1ebE4FaA293d67`
- BNB (BNB Smart Chain, BEP-20): `0x7fd3b65714fd28e5A57795069a1ebE4FaA293d67`
- BASE (Base network): `0x7fd3b65714fd28e5A57795069a1ebE4FaA293d67`

## How to handle orders (current manual process)
Current order flow is an HTML form posting to **Web3Forms** (`https://api.web3forms.com/submit`), with a public access key configured in `index.html` and a redirect to `thank-you.html`. Web3Forms was used for the cutover on 2027-01-01; FormSubmit and Netlify Forms are no longer live. Note: server-side Web3Forms API requests return HTTP 403 (Pro-only), so submissions must go through the browser form or the dashboard test button.

1. Check the Web3Forms dashboard submission for: customer email, product, card amount, USD amount to pay, payment method, TX hash, notes, and order ID.
2. Verify the payment (correct network, correct address, correct amount, TX confirmed).
3. If payment is good and order can be fulfilled: deliver the code by email and keep a record.
4. If there is a problem (wrong amount/network, unavailable, can't fulfill): contact the customer by email and resolve (replace or refund per policy).
5. Keep records: date, customer email, product, amount, crypto/payment method, TX hash, status (paid/delivered/refunded).
6. Review the dashboard regularly and remove/ignore test submissions.

## Refund / replacement rule (current)
- If we can't fulfill an order, or there is a valid issue with the code: replacement or refund after order + transaction verification.
- Ask customer for order email and transaction hash.

## Other local copies (NOT source of truth)
- `C:\Users\Max Smith\Desktop\VaultCode\index.html` - older/different version. Do not deploy.
- `C:\Users\Max Smith\Desktop\VaultCode-netlify\index.html` - different product (not the gift-card store). Do not deploy to this Netlify project.
- `C:\Users\Max Smith\Downloads\VaultCode.html` - identical to original captured copy (archive/reference).

## Rule
Make changes **only** in this folder/repo. Test on `dev` first, then merge to `main` to go live.
