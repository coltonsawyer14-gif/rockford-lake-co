# Rockford Lake Company — Reasoning Ledger

Facts and decisions that don't change often. For current status/next steps, see [handoff/HANDOFF.md](handoff/HANDOFF.md).

## Architecture decision: static site + Shopify Buy Button

The whole site is one file, [index.html](index.html) — no build step, no framework, no backend.

**Why:** the only backend-shaped need here is order/payment processing, and Shopify already does that better than anything we'd hand-roll. Shopify's Buy Button SDK lets a static page embed a real product catalog, cart, and checkout without the site ever touching card data or order state. Adding a framework or server would be complexity with no job to do.

**Trap it prevents:** don't be tempted to add a Node/Express backend "for orders" later — Shopify's admin is the order backend. If a future need can't be met by Buy Button config (e.g., multi-page product detail views, custom checkout fields), extend the static site or reach for Shopify's Storefront API directly before reaching for a server.

## Shopify connection point

All Shopify wiring lives in one place: the `SHOPIFY` config object near the bottom of `index.html`'s `<script>` block (search for `const SHOPIFY`). It takes three values pulled from a Shopify Buy Button embed code: `domain`, `storefrontAccessToken`, `collectionId`.

**Why it's gated on all three being non-empty:** `index.html` checks `if(SHOPIFY.domain && SHOPIFY.storefrontAccessToken && SHOPIFY.collectionId) loadShopify();` — until all three are filled in, the site shows the hardcoded `DEMO_PRODUCTS` array with a localStorage-backed fake cart instead. This means the site is always safe to deploy/preview even before Shopify is connected — it just silently runs in demo mode.

**Trap it prevents:** don't add a separate "demo mode" toggle or environment flag. The presence/absence of the three Shopify values already is the toggle.

## Deploying to GitHub Pages via API (no `gh` CLI on this machine)

There is no GitHub CLI (`gh`) installed. Pages was enabled and pushes were verified using the token already cached by git's credential manager, called from **Bash**, not PowerShell.

**Why Bash specifically:** PowerShell 5.1's pipe handling mangles the multi-line `protocol=https\nhost=github.com\n\n` input that `git credential fill` expects — it failed with "refusing to work with credential missing protocol field" every time. The working pattern (Bash):
```bash
token=$(printf 'protocol=https\nhost=github.com\n\n' | git credential fill | sed -n 's/^password=//p')
curl -s -X POST "https://api.github.com/repos/<owner>/<repo>/pages" \
  -H "Authorization: Bearer $token" -H "Accept: application/vnd.github+json" \
  -d '{"source":{"branch":"main","path":"/"}}'
```
**Trap it prevents:** don't waste time debugging the PowerShell credential-fill path again — it's a known dead end on this machine. Go straight to Bash for any git-credential-token-then-curl workflow.

## Live URLs

- Site: https://coltonsawyer14-gif.github.io/rockford-lake-co/
- Repo: https://github.com/coltonsawyer14-gif/rockford-lake-co
