# Handoff — Rockford Lake Company

Last updated: 2026-07-07

## Status: live, in demo mode

The site is public and working right now: **https://coltonsawyer14-gif.github.io/rockford-lake-co/**

It's running with placeholder products and a fake (localStorage) cart. Nobody can buy anything real yet — that's the one thing left to finish.

## What's done

- [x] Full single-page site built (`index.html`): hero, product grid, size selectors, cart drawer, about/story section, newsletter signup, footer. Dark blue / light blue / white palette per the brand ask.
- [x] Git repo initialized, committed, pushed to `github.com/coltonsawyer14-gif/rockford-lake-co`.
- [x] GitHub Pages enabled and confirmed live and serving.
- [x] Shopify Buy Button integration code is written and wired up — it's just waiting on real credentials (see below).

## What's next: connect Shopify (the only remaining step)

1. User creates a Shopify store (shopify.com), adds real products/photos/prices/sizes, groups them into a collection.
2. In Shopify admin: **Sales channels → + → Buy Button → Create Buy Button → Collection Buy Button** → pick the collection → copy the generated embed code.
3. Hand that embed code to Claude next session. It contains three values that need to go into the `SHOPIFY` object near the bottom of `index.html`'s `<script>` tag:
   - `domain` (e.g. `rockford-lake-co.myshopify.com`)
   - `storefrontAccessToken`
   - `collectionId` (a long number)
4. Claude fills those in, commits, pushes. That's it — the demo grid and demo cart auto-disappear (see the `if(SHOPIFY.domain && ...)` gate in the code) and the real Shopify catalog/cart/checkout take over. Orders will show up in the Shopify admin like any normal Shopify store.

No other work is planned beyond this. If the user wants a custom domain (e.g. rockfordlakecompany.com) instead of the github.io URL, that's a GitHub Pages custom-domain setting, not a code change — buy the domain, add it in repo Settings → Pages.

## Reference

See [../CLAUDE.md](../CLAUDE.md) for the architecture decisions and the working GitHub-Pages-via-API deployment recipe (Bash, not PowerShell — see that file for why).
