# VaultCode Gift Cards — Source of Truth

This folder is the **real working copy** (source of truth) for the VaultCode gift-card site deployed on Netlify.

## Live site / Netlify
- **Netlify project:** `vaultcode-giftcards` (Legoman910's team, project ID `368d7c6e-9d52-4982-9d86-506c964bbede`)
- **Live URL:** https://vaultcode-giftcards.netlify.app/ (currently set to **Private** in Netlify until ready)
- **Netlify overview:** https://app.netlify.com/projects/vaultcode-giftcards/overview
- **GitHub repo:** https://github.com/Legoman910/vaultcode-giftcards
- **Deploy mode:** Git-backed deploy from GitHub (main branch publishes to production). The old manual “Dropped files” deploy is no longer the live version.

## Canonical source file
- `index.html` — the live production page captured from https://vaultcode-giftcards.netlify.app/ on 2026-12-28.

Provenance check (SHA256): `0FDBCD8C93CC2A7161BD59675B5B49A6CB381B088420E562FC98AB4A66E809EC`
- Matches `C:\Users\Max Smith\Downloads\VaultCode.html` (identical copy).

## Safe test version (workflow)
- **Production branch:** `main` (what goes live on the real site)
- **Test branch:** `dev` (safe place to make/check changes before going live)
- **Test/preview URL:** `https://dev--vaultcode-giftcards.netlify.app/` (Netlify branch preview for `dev`)

How to make changes safely:
1. Work on the `dev` branch in this folder.
2. Commit and push `dev` to GitHub.
3. Check the preview at `https://dev--vaultcode-giftcards.netlify.app/` (and the Netlify deploy preview).
4. Only when it looks right, merge `dev` into `main` and push `main`.
5. Netlify deploys `main` to the live site.

## Other local copies (NOT source of truth)
- `C:\Users\Max Smith\Desktop\VaultCode\index.html` — older/different version (10,817 B). Do not deploy.
- `C:\Users\Max Smith\Desktop\VaultCode-netlify\index.html` — **different product** ("VaultCode - Digital Asset Security / Founding access"), not the gift-card store. Do not deploy to this Netlify project.
- `C:\Users\Max Smith\Downloads\VaultCode.html` — identical to canonical `index.html` (kept as original download).

## Rule
Make changes **only** in this folder/repo. Test on `dev` first, then merge to `main` to go live. Any other copy should be treated as an archive/reference unless it is deliberately brought back into this source.
