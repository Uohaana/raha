# RAHA

## What this project is:

RAHA is a perfume storefront that I built with plain HTML, CSS and JavaScript. It uses Supabase for accounts, favourites, reviews, orders, checkout and stock.

There is no framework and there is no build step. The website can be deployed as a static website on Vercel.

The idea of the project: Make choosing a perfume feel more personal instead of making it feel like filling out a normal form.

![RAHA monogram](public/media/raha-monogram.svg)

## The main parts:

The film part: The homepage introduces the fragrance house and the first scent with visual content.

The shop part: The user can browse 30 perfume compositions and open a separate page for every product.

The account part: The user can create an account, sign in, reset a password and see orders and favourites.

The bag part: The user can add products to the bag and keep the bag in the browser while moving between pages.

The review part: A signed-in user can leave a review and rating.

The admin part: Admins and editors can manage products, orders, reviews and stock.

The security part: Supabase Auth and Row Level Security protect the account and admin data.

## Why it matters:

The website has both the visual part and the store part. It is not only a landing page. It also includes the product data, account flow, favourites, reviews, checkout and stock management.

## The collection:

The collection contains 30 scents. Some of them are:

- Nocturne
- Saffron Veil
- Velvet Oud
- Dawn Resin
- Golden Hour
- Fig Noir
- After Rain
- Blue Hour
- White Oud

The perfume images are inside `public/media/perfumes/`. The image filename, product slug and product URL need to use the same name.

## Running the project:

You need Python 3.10+ or another static file server.

```bash
git clone https://github.com/Uohaana/raha.git
cd raha
python3 -m http.server 3000 --bind 0.0.0.0
```

Then open:

```text
http://localhost:3000/
```

The important part: The server needs to expose `public/` at the site root because the pages use `/media/...` paths for the images and videos.

## Supabase setup:

Apply the SQL files in this order:

1. `supabase/schema.sql`
2. `supabase/catalog_30.sql`
3. `supabase/secure_checkout.sql`
4. `supabase/optimized_catalog_assets.sql`
5. `supabase/favorites.sql`
6. `supabase/private_admin_helper_v4.sql`
7. `supabase/security_hardening.sql`
8. `supabase/security_hardening_v2.sql`

The public Supabase URL and publishable browser key are inside `supabase-config.js`. These are browser values, not service-role secrets.

Do not commit:

- A Supabase service-role key
- A database password
- An admin password
- An OAuth secret
- Private customer data

Google sign-in also needs to be enabled in the Supabase Auth provider settings if it is going to be used.

## Main pages:

`/` · `/collection.html` · `/products/*.html` · `/about.html` · `/account.html` · `/studio-vault-9x.html` · `/stock.html`

## Project structure:

```text
.
├── index.html                 Homepage and house film
├── collection.html            Collection, bag, reviews and checkout
├── account.html               Customer authentication and dashboard
├── products/                  Individual fragrance pages
├── about.html                 RAHA house story
├── studio-vault-9x.html       Protected admin overview
├── stock.html                 Protected inventory management
├── styles.css                 Shared design tokens and layout rules
├── humanized-overrides.css    RAHA typography, navigation and brand layer
├── script.js                  Shared motion and navigation behavior
├── favorites.js               Favourites and admin navigation
├── account.js                 Account controller
├── collection.js              Collection, bag, reviews and checkout
├── product-page.js            Product-page controller
├── stock.js                   Stock controller
├── studio.js                  Admin controller
├── supabase-config.js         Supabase config and fallback catalog
├── public/media/              Logo, product images and film assets
├── supabase/                  Database schema and migrations
└── vercel.json                Deployment and security headers
```

The JavaScript is split into smaller controllers. The product IDs, slugs, image names and Supabase records must stay connected or the collection and product pages will not match.

## Checks:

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

## Adding a new perfume:

1. Choose a unique slug.
2. Add the product to Supabase.
3. Add the same slug to the fallback catalog in `supabase-config.js`.
4. Add the matching image to `public/media/perfumes/`.
5. Add the matching page inside `products/`.
6. Keep the same slug in the database, image filename and URL.
7. Run the checks before pushing.

## Important note:

RAHA is a noncommercial portfolio demonstration and fragrance-store concept. The product names, images, copy, logo and visual direction are original project assets.
