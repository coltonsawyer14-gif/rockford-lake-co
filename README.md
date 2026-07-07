# Rockford Lake Company — Storefront

Single-page storefront (dark blue / light blue / white) with a working cart, hosted free on GitHub Pages. Checkout and order processing are handled by Shopify via the Buy Button SDK — Shopify takes payment, manages orders, inventory, shipping, and emails. This site never touches card data.

Everything lives in one file: [index.html](index.html).

## Publish to a public URL (GitHub Pages, ~2 minutes)

1. Create a new **public** repo on GitHub named `rockford-lake-co` (github.com → New repository, no README).
2. In this folder run (replace `YOURUSER`):
   ```
   git remote add origin https://github.com/YOURUSER/rockford-lake-co.git
   git push -u origin main
   ```
3. On GitHub: repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / root → Save.
4. Your site is live at `https://YOURUSER.github.io/rockford-lake-co/` within a minute or two.

Optional: buy `rockfordlakecompany.com` (~$12/yr, e.g. Namecheap/Cloudflare) and set it as the custom domain in that same Pages settings screen.

## Connect Shopify (turns on real checkout)

Until connected, the site shows demo products with a working demo cart.

1. Sign up at shopify.com (Basic plan; there's a cheaper "Starter" plan that also works for Buy Buttons).
2. Add your real products (photos, prices, sizes) and put them in a **collection** (e.g. "All").
3. In Shopify admin: **Sales channels → + → Buy Button** → *Create Buy Button* → *Collection Buy Button* → pick your collection → copy the embed code.
4. In the embed code find these three values and paste them into the `SHOPIFY` object near the bottom of `index.html`:
   - `domain` (like `rockford-lake-co.myshopify.com`)
   - `storefrontAccessToken`
   - the collection `id` (a long number)
5. Commit and push. The demo products disappear and your real catalog, cart, and Shopify checkout take over — orders show up in your Shopify admin like any other Shopify store.

## Editing

- Colors: the `:root` CSS variables at the top of `index.html`.
- Demo products / copy / story text: search for `DEMO_PRODUCTS` and the `Our Story` section.
