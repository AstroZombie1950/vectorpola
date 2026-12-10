# Vector Pola (Вектор пола)

Русская версия: [README.ru.md](README.ru.md)

An online flooring store (`vectorpola.ru`). The storefront is **vanilla PHP/HTML/CSS/JS** with no frameworks or bundlers, running on Beget shared hosting. A catalogue of ~7,800 products; the source of truth is a flat JSON file, and the storefront reads a fast SQLite cache.

---

## Contents

- [Stack and principles](#stack-and-principles)
- [Data architecture](#data-architecture)
- [Catalogue](#catalogue)
- [Project structure](#project-structure)
- [Routing](#routing)
- [Storefront features](#storefront-features)
- [Admin](#admin)
- [Forms and leads](#forms-and-leads)
- [Image pipeline](#image-pipeline)
- [Design system](#design-system)
- [Running locally](#running-locally)

---

## Stack and principles

- **PHP** (8.x) on Beget shared hosting. Extensions: `pdo_sqlite`, `mbstring`, `zip` (the last one for XLSX export).
- **Vanilla** HTML/CSS/JS. No frameworks, npm, Composer, bundlers or Cloudflare — on purpose.
- **Data:** the canonical `data/products.json` + the derived `data/catalog.sqlite` (read cache).
- **Leads:** a Telegram bot. **Subscriptions:** flat JSON + export.
- Manual asset cache-busting with `?v=N`.

Why this way: the project is small, the hosting is cheap with no rights for daemons or cron tuning, and no build step means "upload the file — it works". Storefront speed comes from the storage architecture, not from infrastructure.

---

## Data architecture

The key idea: **`products.json` is the source of truth, `catalog.sqlite` is a derived read cache**.

```
                    writes                       reads (fast)
   Admin    ─────────────────►  products.json  ◄─────────────  (rebuild)
                                      │                              │
                                      │  vp_rebuild_sqlite()         │
                                      ▼                              ▼
                                catalog.sqlite  ─────────────►  Storefront
                                 (21+1 columns,                 (category, product page,
                                  facets, indexes)               search, sitemap, popular, promo)
```

- **The storefront reads only SQLite** through PDO. Previously a 17.5 MB JSON file was decoded on every request — that is gone.
- **The admin writes to JSON**, after which SQLite is rebuilt **once per request** via `register_shutdown_function` (important for imports in a loop — otherwise it would rebuild on every row).
- **Atomic rebuild:** write to `catalog.sqlite.tmp`, then `rename`. On error the `tmp` file is deleted and the old database stays live.
- **Resilient to schema drift:** queries to new columns (`vp_promo_products`, `productsListPaged`) are wrapped in try/catch. If the PHP is uploaded before the database is rebuilt, the storefront and admin do not fail with a 500 — they degrade gracefully (an empty block / JSON fallback) until the rebuild.
- Manual rebuild: `/admin/rebuild-db.php` (behind login).

### SQLite tables

- **`products`** (22 columns). Boolean flags: `active`, `in_stock`, `popular`, `promo`. `search_text` = `lower(name + brand)` for case-insensitive Cyrillic search. Indexes: `slug`, `(category, active)`, `price`, `(popular, active)`, `(promo, active)`.
- **`product_facets`** (`product_id, category, active, facet_key, facet_value`) — brand + configured specs. Indexes on `(category, facet_key, active)`, `product_id`, `(facet_key, facet_value)`.

### Product schema (`products.json`)

```json
{
  "id": "p_xxx", "slug": "...", "name": "", "sku": "",
  "category": "laminat", "brand": "",
  "price": 0, "old_price": null, "unit": "м²", "pack_area": 0,
  "in_stock": true, "active": true, "popular": false, "promo": false,
  "images": ["/uploads/products/..webp"], "specs": {},
  "seo_title": "", "seo_description": "", "description": "", "updated_at": "..."
}
```

### Key functions (`source/php/catalog.php`)

`vp_db()`, `vp_hydrate()`, `vp_find_product()`, `vp_category_query()`, `vp_category_facets()`, `vp_category_price_bounds()`, `vp_category_count(s)()`, `vp_popular_products()`, `vp_promo_products()`, `vp_search_products()`, `vp_sitemap_rows()`, `vp_rebuild_sqlite()`, `vp_slugify()`.
URL helpers: `vp_product_url($p)` → `/catalog/{category}/{slug}/`, `vp_category_url($cat)` → `/catalog/{cat}/`.

---

## Catalogue

~**7,800 products** (about 7,760 active). The data is normalised: no `0 ₽` prices, no duplicate slugs, brands filled in, spec keys canonicalised. The numbers change as the catalogue grows — the current ones are always in the database.

**9 categories** (`VP_CATEGORIES`), 4 of them filled, 5 lead to a "Section being filled" page:

| Slug | Name | Status |
| --- | --- | --- |
| `laminat` | Laminate | filled |
| `kvarcvinil` | Rigid vinyl / SPC | filled |
| `parketnaya-doska` | Parquet board | filled |
| `inzhenernaya-doska` | Engineered board | filled |
| `vinil` | Vinyl flooring | empty |
| `massivnaya-doska` | Solid wood board | empty |
| `probka` | Cork flooring | empty |
| `plintus-podlozhka` | Skirting and underlay | empty |
| `soputstvuyushchie` | Accessories | empty |

**Filters (`VP_FILTERS`)** — checked against the real specs:

- **laminat:** Brand · Wear class · Thickness
- **kvarcvinil:** Brand · Wear class · Thickness · Installation type
- **parketnaya-doska:** Brand · Wood species · Finish · Thickness
- **inzhenernaya-doska:** Brand · Installation type · Finish · Thickness · Wood species

Product images are `/uploads/products/*.webp`, brought to a uniform **800×800**.

---

## Project structure

```
/
├── index.php              # Home: popular carousel, promo carousel, subscription form, search, brands
├── category.php           # Category page (SQLite, facets, pagination, auto-submitting filters)
├── product.php            # Product page (SQLite, Offer schema, gallery, area calculator)
├── catalog-index.php      # /catalog/ — category tiles with counters
├── search.php             # /search/?q= — search (noindex,follow)
├── cart.php               # /cart/ — cart
├── sitemap.php            # Dynamic sitemap from SQLite
├── og-image.jpg           # OG preview (temporary — a known debt)
├── .htaccess              # HTTPS (commented out on test) + www, deny /data/, routing, gzip, expires
├── robots.txt             # Disallow /admin/ /source/php/ /data/ /search/ /cart/
│
├── about/ contacts/ delivery/ returns/ brands/   # content pages
│
├── data/
│   ├── products.json      # Source of truth (~17.5 MB)
│   ├── catalog.sqlite     # Read cache (generated, deploy before the PHP)
│   └── subscribers.json   # Subscriptions (created on the first sign-up)
│
├── source/
│   ├── css/     main.css · inner-pages.css · catalog.css · product.css · cart.css
│   ├── js/      main.js · cart.js · product.js
│   ├── include/ header.php · footer.php · metrika.html
│   ├── php/     catalog.php · config.php · send.php · subscribe.php
│   └── img/     hero · popular · no-image · logo · brands/*
│
├── uploads/products/      # ~7,840 webp 800×800 (in .gitignore, uploaded with rsync)
│
└── admin/
    ├── products.php        # CRUD + pagination/search + "Popular" / "Promo" / import / export tabs
    ├── subscribers.php     # Subscriptions: list, delete, CSV/XLSX export
    ├── rebuild-db.php      # Manual SQLite rebuild
    ├── dashboard.php · settings.php · help.php
    └── php/                auth · product-save · products-data · upload · import · export ·
                            xlsx-reader · xlsx-writer · layout-top · layout-bottom · admin-config
```

---

## Routing

Through `.htaccess` (`mod_rewrite`, all rules inside `<IfModule mod_rewrite.c>`):

| URL | File |
| --- | --- |
| `/catalog/` | `catalog-index.php` |
| `/catalog/{cat}/` | `category.php?cat=` |
| `/catalog/{cat}/{slug}/` | `product.php?cat=&slug=` |
| `/cart/` | `cart.php` |
| `/search/` | `search.php` |
| `/sitemap.xml` | `sitemap.php` |

Content pages live in their own folders (`/about/`, `/contacts/` and so on).

---

## Storefront features

- **Category:** facets, price range, "in stock", sorting, pagination. Filters submit automatically (desktop — immediately, mobile — on a button, price — on Enter). Pagination is indexable (self-canonical + rel prev/next), filter combinations are noindex.
- **Product page:** gallery, area calculator (a typeable input with recalculation), "add to cart", "buy in one click", Offer schema (`priceValidUntil` + `itemCondition`).
- **Search** (`/search/`): by name + brand, multi-word, empty → a hint, garbage → "nothing found", pagination, `noindex,follow`.
- **Popular:** a checkbox in the admin → the `popular` column → a carousel on the home page (scroll-snap, arrows fade at the edges). Empty → the section is hidden.
- **Promo:** a "Promo" checkbox in the admin → the `promo` column → a carousel on the home page with a struck-through `old_price`. Empty → the section is hidden.
- **Promo subscription:** a form on the home page (name/email/phone with a mask and validation) → `subscribe.php` → `data/subscribers.json`.
- **No-image placeholder:** two layers — empty `images` → fallback, and `onerror` on a 404.

The carousels are generic: the JS attaches to any `.products` inside a `.section` with `.arrows`.

---

## Admin

Behind login (`admin/php/auth.php` → `requireLogin()`).

- **Catalogue:** product CRUD, server-side pagination/search, tabs:
  - **Product list** — a table with a category filter.
  - **Popular** / **Promo** — products with the matching checkbox.
  - **Add / Edit** — the product form with toggles: "Show on site" (`active`), "In stock" (`in_stock`), "Popular" (`popular`), "Promo" (`promo`).
  - **Import / Export** — XLSX (own `xlsx-reader.php` / `xlsx-writer.php`, no external libraries) + a template.
- **Subscriptions:** subscriber list (newest first), delete by email (POST + confirm + PRG redirect), **CSV** export (BOM + `;`) and **XLSX**.
- **Settings:** change login/password, recovery email.
- **Database rebuild:** `rebuild-db.php`.

After a save or import, SQLite is rebuilt automatically (`register_shutdown_function`).

---

## Forms and leads

- **`source/php/send.php`** — requests (consultation, one click, cart, delivery) → **Telegram**. Separate connect/read timeouts (5 / 15 s), `error_log()` + a `data/leads-failed.log` fallback so a lead is not lost if the API fails. The success callback is isolated from the `try/catch`.
- **`source/php/subscribe.php`** — promo subscription → `data/subscribers.json`. All three fields are validated, deduplicated by email (the same address does not create a new entry — it updates name/phone/date), written under `flock`. Telegram is not called.
- **Client** (`main.js`): a single form initialiser reads `data-endpoint` and `data-success`; the phone mask and validation (`required`, 11-digit `tel`, `email` format, `minlen`) are reused.

The `/data/` folder is closed in `.htaccess` and `robots.txt` — the subscriptions JSON is never exposed.

---

## Image pipeline

Local scripts (Python/PIL, on the owner's machine, **not in the repository**):

- **Products:** detect white margins by bbox → crop → cover-fill to **800×800 webp**. The `MAX_UP` parameter limits upscaling (on a wood texture the blur is not noticeable).
- **Brand logos:** SVG via `cairosvg` at high resolution, PNG/JPG via PIL with margin cropping → **320×180 webp, white background, logo fitted with breathing room**.
- Upload to the host — rsync (without `-z`, without `--delete`).

Brands (8, hard-coded in `index.php` and `brands/index.php` — change both when editing): Alpine Floor, AGT, Aqua Floor, KRONOTEX, MY Step, PRIMAVERA, EVERSENSE, Geometrika.

---

## Design system

- Tokens in `:root` (`main.css`). Accent **"honey amber" `--accent: #F2A516`** (+ dark/soft/on-accent), dark `--dark: #2B2F38`, `--ink/--muted/--line/--bg/--bg-soft/--bg-cream`, radii `--radius: 10px` / `--radius-lg: 16px`, `--maxw: 1280px`.
- Mobile-first breakpoints: **600 / 768 / 900 (burger) / 1024 / 1100 / 1280**.
- Storefront buttons: `.btn` + `.btn--accent` / `.btn--outline`. In the admin — `.btn-primary` / `.btn-secondary` / `.btn-danger`.
- **Grid rule:** any new grid uses `repeat(N, minmax(0, 1fr))`, not a bare `1fr` (otherwise Safari/iOS gets horizontal scrolling — a column does not shrink below its min-content).

---

## Running locally

Requires PHP with `pdo_sqlite`, `mbstring`, `zip`.

```bash
# from the project root
php -S localhost:8000
```

Open `http://localhost:8000/`. Pretty catalogue URLs need Apache with `mod_rewrite` (PHP's built-in server does not apply `.htaccess` rules — call `category.php?cat=...` directly or run Apache).

Before the first run make sure `data/catalog.sqlite` matches the code's schema; if in doubt, rebuild it via `/admin/rebuild-db.php` or call `vp_rebuild_sqlite()`.

### Configuration

`source/php/config.php` — bot credentials and constants. Do not commit real values to a public repo; fill in your own:

```php
<?php
const TG_TOKEN   = 'YOUR_BOT_TOKEN';   // @BotFather
const TG_CHAT_ID = 'YOUR_CHAT_ID';
```

Admin credentials — `admin/php/admin-config.php`.

---

## Deployment

Beget shared hosting, upload over SSH/rsync (port 22). Real logins and paths are kept outside the repository.

---

*A commercial project, developed solo.*

## Author

**Ivan Safronov** — web developer.
Other online stores: [ivansafronov.site/en/shop/](https://ivansafronov.site/en/shop/)
Portfolio and contacts: [ivansafronov.site/en/](https://ivansafronov.site/en/)
