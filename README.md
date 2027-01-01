# VaultCode Gift Cards - Source of Truth

This folder is the **real working copy** (source of truth) for the VaultCode gift-card site deployed on Netlify.

## Live site / Netlify
- **Netlify project:** `vaultcode-giftcards` (Legoman910's team, project ID `368d7c6e-9d52-4982-9d86-506c964bbede`)
- **Live URL:** https://vaultcode-giftcards.netlify.app/ (currently set to **Private** in Netlify until ready)
- **Netlify overview:** https://app.netlify.com/projects/vaultcode-giftcards/overview
- **GitHub repo:** https://github.com/Legoman910/vaultcode-giftcards
- **Deploy mode:** Git-backed deploy from GitHub (`main` publishes to production). Manual "Dropped files" is no longer the live method.

## Canonical source file
- `index.html` - the site page.

Provenance check (SHA256): `0FDBCD8C93CC2A7161BD59675B5B49A6CB381B088420E562FC98AB4A66E809EC`
- Matches `C:\Users\Max Smith\Downloads\VaultCode.html` (original download copy).

## Safe test version (workflow)
- **Production branch:** `main` (what goes live on the real site)
- **Test branch:** `dev` (safe place to make/check changes before going live)
- **Test/preview URL:** `https://dev--vaultcode-giftcards.netlify.app/` (Netlify branch preview for `dev`)

How to make changes safely:
1. Work on the `dev` branch in this folder.
2. Commit and push `dev` to GitHub.
3. Check the preview at `https://dev--vaultcode-giftcards.netlify.app/`.
4. Only when it looks right, merge `dev` into `main` and push `main`.
5. Netlify deploys `main` to the live site.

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
Current order flow is an HTML form posting to FormSubmit (`https://formsubmit.co/legoman910@protonmail.com`). FormSubmit was unreachable (NXDOMAIN) as of 2027-01-01; if it remains down, switch to Web3Forms or Netlify Forms before accepting submissions.
1. Customer sends crypto, then submits the order email.
2. Check the email for: customer email, product, card amount, USD amount to pay, payment method, TX hash, notes.
3. Verify the payment (correct network, correct address, correct amount, TX confirmed).
4. If payment is good and order can be fulfilled: deliver the code by email and keep a record.
5. If there is a problem (wrong amount/network, unavailable, can't fulfill): contact the customer by email and resolve (replace or refund per policy).
6. Keep records: date, customer email, product, amount, crypto/payment method, TX hash, status (paid/delivered/refunded).

## Refund / replacement rule (current)
- If we can't fulfill an order, or there is a valid issue with the code: replacement or refund after order + transaction verification.
- Ask customer for order email and transaction hash.

## Other local copies (NOT source of truth)
- `C:\Users\Max Smith\Desktop\VaultCode\index.html` - older/different version. Do not deploy.
- `C:\Users\Max Smith\Desktop\VaultCode-netlify\index.html` - different product (not the gift-card store). Do not deploy to this Netlify project.
- `C:\Users\Max Smith\Downloads\VaultCode.html` - identical to original captured copy (archive/reference).

## Rule
Make changes **only** in this folder/repo. Test on `dev` first, then merge to `main` to go live.
