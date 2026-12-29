# VaultCode Gift Cards — Source of Truth

This folder is the **canonical source of truth** for the VaultCode gift-card site deployed on Netlify.

## Canonical deployment
- **Netlify project:** `vaultcode-giftcards` (Legoman910’s team, project ID `368d7c6e-9d52-4982-9d86-506c964bbede`)
- **Live URL:** https://vaultcode-giftcards.netlify.app/
- **Netlify overview:** https://app.netlify.com/projects/vaultcode-giftcards/overview
- **Current deploy mode (as of 2026-12-28):** manual "Dropped files" publish (no connected Git repo/build)

## Canonical source file
- `index.html` — the live production page captured from https://vaultcode-giftcards.netlify.app/ on 2026-12-28.

Provenance check (SHA256): `0FDBCD8C93CC2A7161BD59675B5B49A6CB381B088420E562FC98AB4A66E809EC`
- Matches `C:\Users\Max Smith\Downloads\VaultCode.html` (identical copy).

## Other local copies (NOT source of truth)
- `C:\Users\Max Smith\Desktop\VaultCode\index.html` — older/different version (10,817 B). Do not deploy.
- `C:\Users\Max Smith\Desktop\VaultCode-netlify\index.html` — **different product** ("VaultCode - Digital Asset Security / Founding access"), not the gift-card store. Do not deploy to this Netlify project.
- `C:\Users\Max Smith\Downloads\VaultCode.html` — identical to canonical `index.html` (kept as original download).

## Rule
Make changes **only** in this folder, then deploy from this folder/repo. Any other copy should be treated as an archive/reference unless explicitly reconciled back into this source.
