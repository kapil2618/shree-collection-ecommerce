# Shree Collection

Full-stack e-commerce storefront, inventory ledger, and admin operations platform built for an apparel retail brand in Butwal, Nepal. Implemented with zero frontend framework overhead, Vercel Node.js serverless endpoints, and PostgreSQL (Supabase) with row-level stock locking and FIFO cost-batch accounting.

**Live deployment:** [shree-collection-opal.vercel.app](https://shree-collection-opal.vercel.app/)  
**Status:** Complete production build maintained as a portfolio reference (storefront has not processed live customer traffic).

---

## Core Capabilities

* **Customer Storefront (`index.html`, `catalog.html`, `product.html`, `checkout.html`):** Category and variant browsing, persistent client-side cart (`cart.js`), SEO metadata (`sitemap.xml`, `robots.txt`, `llms.txt`, Open Graph tags), and manual eSewa QR payment checkout (`assets/qr-code.png`) with order confirmation (`checkout-success.html`).
* **Payment Verification & Rejection Audit (`api/admin/orders/verify.js`):** Manual eSewa QR orders enter a pending verification state until reviewed in the admin console. Verification and rejection transitions write to an explicit audit trail (`sql/009_payment_verification.sql`, `sql/010_payment_rejection_audit.sql`).
* **Concurrency-Safe Variant Inventory (`sql/011_variant_inventory.sql`, `sql/013_decrement_for_update.sql`):** Tracks stock per product variant and uses PostgreSQL `FOR UPDATE` row locks during stock decrements to prevent overselling under concurrent checkouts. Anonymous client access to stock mutation functions is explicitly revoked (`sql/014_revoke_decrement_from_anon.sql`).
* **FIFO Cost-Batch Accounting (`api/admin/batches.js`, `api/admin/inventory/cost.js`):** Records incoming inventory by purchase batch and unit cost (`sql/015_inventory_cost_batches.sql`), allocates sold units against the oldest open cost layers (`sql/016_orders_batch_allocations.sql`), and reconciles manual stock adjustments against FIFO layers (`sql/016_adjust_stock_fifo_sync.sql`, `sql/017_reconcile_inventory_batches.sql`).
* **Unified Online + In-Store Operations (`admin.html`, `api/admin/offline-sale.js`):** Supports walk-in retail sales alongside online orders from a single shared inventory pool, plus catalog CRUD, product image uploads, homepage media management, and `bcryptjs`-backed admin authentication with password rotation (`lib/admin-auth.js`, `api/admin/change-password.js`).

---

## Architecture Decisions & Trade-offs

* **Vanilla HTML/CSS/JS over a SPA framework:** Apparel storefronts live or die on initial mobile load speed over inconsistent regional networks. Shipping static HTML with modular vanilla JavaScript avoids framework hydration cost and bundler churn while keeping page loads fast.
* **PostgreSQL enforcement over application-layer checks:** Stock decrements, FIFO batch allocation, and permission boundaries live in SQL migrations and database functions rather than trusting browser requests. Revoking `anon` execute grants on stock decrement RPCs forces all inventory mutations through server-side API routes.
* **Manual eSewa QR verification flow:** Designed around local Nepal retail constraints where small boutiques often operate without formal merchant gateway API contracts. Separating order submission from payment verification lets the operator confirm incoming eSewa transfers before finalizing fulfillment.
* **Minimal runtime dependency footprint:** The entire Node.js runtime depends only on `bcryptjs`, keeping serverless cold starts small and eliminating third-party dependency drift.

---

## Request & Privilege Boundaries

1. **Public Storefront Reads:** Browser pages read published catalog, variant stock, and homepage imagery through `config.js` and `db.js` using read-scoped Supabase rules.
2. **Checkout & Order Submission:** Customer orders post to `/api/orders`, which validates items server-side and records the order alongside eSewa payment reference metadata.
3. **Privileged Admin Operations:** Admin login authenticates through `/api/login` using `bcryptjs` password verification via `lib/admin-auth.js`. All routes under `/api/admin/*` validate the admin session before invoking service-role database operations (order verification, offline sales, product edits, image uploads, and FIFO batch adjustments).

---

## Repository Structure

```text
.
├── index.html                  # Storefront homepage
├── catalog.html                # Filterable apparel catalog
├── product.html                # Product detail and variant selector
├── checkout.html               # Cart review and eSewa QR payment submission
├── checkout-success.html       # Order confirmation view
├── contact.html                # Store contact and location page
├── admin.html                  # Authenticated store operations dashboard
├── 404.html                    # Custom fallback page
├── main.js                     # Shared storefront UI logic
├── catalog.js                  # Catalog filtering and rendering
├── cart.js                     # Client-side cart state management
├── admin.js                    # Admin dashboard UI controller
├── config.js                   # Client runtime configuration
├── db.js                       # Client data access layer
├── styles.css                  # Storefront and dashboard styling
├── api/
│   ├── login.js                # Admin authentication endpoint
│   ├── orders.js               # Customer order creation endpoint
│   └── admin/
│       ├── products.js         # Product catalog CRUD
│       ├── orders.js           # Admin order listing and updates
│       ├── orders/verify.js    # eSewa payment verification handler
│       ├── inventory.js        # Variant stock adjustments
│       ├── inventory/cost.js   # Inventory cost valuation queries
│       ├── batches.js          # FIFO purchase batch management
│       ├── offline-sale.js     # In-store walk-in sale recording
│       ├── homepage-images.js  # Homepage banner management
│       ├── upload-image.js     # Product image upload handler
│       └── change-password.js  # Admin credential rotation
├── lib/
│   └── admin-auth.js           # Session validation and bcryptjs helpers
├── sql/                        # Ordered PostgreSQL schema, grants, RLS, and FIFO migrations (000-019)
├── tools/
│   └── dev-server.js           # Lightweight local server for static files and /api/* routes
├── assets/                     # Favicons, brand logo, OG card, and eSewa QR asset
├── public/                     # Search console verification file
├── package.json                # Node.js runtime manifest
└── vercel.json                 # Vercel routing and deployment config
```

---

## Local Development

### Prerequisites

* Node.js 20+
* A Supabase (PostgreSQL) project initialized with the ordered migrations in `sql/` (`000_full_init.sql` through `018_homepage_images.sql`)

### Setup

```bash
git clone [https://github.com/kapil2618/shree-collection.git](https://github.com/kapil2618/shree-collection.git)
cd shree-collection
npm install
```

Create a `.env.local` file in the root directory with your server-side credentials (verify exact key names against `api/` and `lib/admin-auth.js`):

| Variable | Scope | Purpose |
| :--- | :--- | :--- |
| `SUPABASE_URL` | Server | Supabase project endpoint used by `/api/*` routes |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only | Privileged key for admin mutations and stock decrements |
| `ADMIN_SESSION_SECRET` | Server-only | Signing key for admin authentication tokens/cookies |

Start the local development server (serves static pages and `/api/*` serverless routes together):

```bash
node tools/dev-server.js --port 9090
```

Open `http://127.0.0.1:9090` for the storefront or `http://127.0.0.1:9090/admin.html` for the admin console.

---

## Author

Built and maintained by [Kapil Paudel](https://github.com/kapil2618).
