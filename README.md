# RAHA

A small fragrance-store concept I built for scents that feel personal, warm, and worth coming back to.

RAHA is a perfume storefront built with plain HTML, CSS, and JavaScript. There is no framework or build step. Supabase handles accounts, favourites, reviews, orders, checkout, and stock, and the finished site can be deployed to Vercel as a static site.

The idea was simple: make choosing a fragrance feel less like filling out a form and more like finding something that belongs to you.

![RAHA monogram](public/media/raha-monogram.svg)

---

## What it can do

- Open with a slow, visual house film and a first-scent introduction
- Browse a collection of 30 original fragrance compositions
- Search the collection and filter by scent family
- Open individual product pages with notes, prices, availability, ratings, and comments
- Save favourite scents to Supabase
- Keep a shopping bag in the browser between page visits
- Create an account, sign in, reset a password, and optionally use Google sign-in
- Check out through a protected Supabase function that verifies stock and totals on the server
- View previous orders and favourites from the customer account area
- Leave a review or rating after signing in
- Manage products, orders, reviews, and stock from the protected admin studio
- Filter inventory by low-stock and out-of-stock status
- Work comfortably on desktop and mobile

I kept the visual direction dark and warm, with a lot of amber, texture, and space. I also tried to write the product copy like someone describing a scent, rather than like a template for perfume advertising.

---

## The collection

The current collection includes names such as `Nocturne`, `Saffron Veil`, `Velvet Oud`, `Dawn Resin`, `Golden Hour`, `Fig Noir`, `After Rain`, `Blue Hour`, and `White Oud`, along with 21 other scents.

Product images live in `public/media/perfumes/`. Each image uses the same slug as its perfume and product-page URL, so the catalog, detail pages, and fallback data stay in sync.

---

## Running it locally

You need Python 3.10+ or any other static file server.

```bash
git clone https://github.com/Uohaana/raha.git
cd raha
python3 -m http.server 3000 --bind 0.0.0.0
```

Then open:

```text
http://localhost:3000/
```

There is no install step and no compile step. The important part is that the server exposes `public/` at the site root, because the pages expect `/media/...` URLs to work.

---

## Supabase setup

Apply the SQL files in this order:

1. `supabase/schema.sql`
2. `supabase/catalog_30.sql`
3. `supabase/secure_checkout.sql`
4. `supabase/optimized_catalog_assets.sql`
5. `supabase/favorites.sql`
6. `supabase/private_admin_helper_v4.sql`
7. `supabase/security_hardening.sql`
8. `supabase/security_hardening_v2.sql`

The public Supabase URL and publishable browser key are in `supabase-config.js`. Never commit a service-role key, database password, admin password, OAuth secret, or private customer data.

---

## Pages

`/` · `/collection.html` · `/products/*.html` · `/about.html` · `/account.html` · `/studio-vault-9x.html` · `/stock.html`

Guests can browse the collection without signing in. Account features, favourites, reviews, orders, and the protected checkout flow require Supabase to be configured.

---

## Project layout

```text
.
├── index.html                 homepage and house film
├── collection.html            collection, bag, reviews, and checkout
├── account.html               customer authentication and dashboard
├── products/                  individual fragrance pages
├── about.html                 the RAHA house story
├── studio-vault-9x.html       protected admin overview
├── stock.html                 protected inventory management
├── styles.css                 shared design tokens and layout rules
├── humanized-overrides.css    RAHA typography, navigation, and brand layer
├── script.js                  shared motion and navigation behavior
├── favorites.js               favourites and admin navigation
├── account.js                 account controller
├── collection.js              collection, bag, reviews, and checkout
├── product-page.js            product-page controller
├── stock.js                   stock controller
├── studio.js                  admin controller
├── supabase-config.js         Supabase config and fallback catalog
├── public/media/              logo, product images, and film assets
├── supabase/                  database schema and migrations
└── vercel.json                deployment and security headers
```

I split the JavaScript into smaller controllers instead of keeping everything in one giant script. Product IDs, URL slugs, local images, and Supabase records still need to match, otherwise the collection and detail pages start disagreeing with each other.

---

## Checks

Check JavaScript syntax:

```bash
for file in *.js; do node --check "$file"; done
```

Check formatting:

```bash
npx prettier@3.6.2 --check "*.html" "products/*.html" "*.js" "*.css" "*.json" "*.md"
```

Check Git whitespace errors:

```bash
git diff --check
```

---

## Deploying to Vercel

Import the repository into Vercel with no build command and no output directory. The repository itself is the deployable site.

`vercel.json` adds security headers, content-type protection, frame protection, referrer and browser-permission restrictions, a content-security policy, and long-lived caching for static media.

---

## Adding a new perfume

1. Choose a unique slug.
2. Add the product to Supabase.
3. Add the same slug to the fallback catalog in `supabase-config.js`.
4. Add a matching image to `public/media/perfumes/`.
5. Add a matching page under `products/`.
6. Keep the slug identical in the database, filename, and URL.
7. Run the checks above before pushing.

You can change the copy, notes, prices, films, and typography fairly safely. Changes to the data shape or the way products are identified may also need changes in the controllers and database.

---

## Project note

RAHA is a noncommercial portfolio demonstration and fragrance-store concept. The product names, images, copy, logo, and visual direction are original project assets for this implementation.
