<div align="center">

# AVEN

**Full-Stack Luxury Footwear E-Commerce Platform & Admin Operations Console**

Considered footwear storefront built from the ground up with **Next.js 16 App Router**, **React 19**, **Turso (libSQL)**, **Razorpay**, and **Cloudinary** — engineered for serverless deployment, cryptographic payment integrity, and responsive editorial UX.

[![Next.js](https://img.shields.io/badge/Next.js-16.3.4-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.8-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Turso](https://img.shields.io/badge/Turso-libSQL-4FF8D2?style=flat-square&logo=sqlite&logoColor=0e0e0c)](https://turso.tech/)
[![Razorpay](https://img.shields.io/badge/Payments-Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white)](https://razorpay.com/)
[![Cloudinary](https://img.shields.io/badge/Media-Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)](https://cloudinary.com/)

<br />

<img src="public/hero-shoe.png" alt="AVEN FW26 Collection Hero Sneaker" width="460" />

<br />

[Overview](#-overview) · [Architecture](#-architecture) · [Key Engineering Highlights](#-key-engineering-highlights) · [Features](#-features) · [API Reference](#-api-reference) · [Setup](#-local-development-setup) · [Roadmap](#-future-roadmap)

</div>

---

## 📌 Overview

**AVEN** is a production-oriented, full-stack men's footwear e-commerce application consisting of **two cohesive web applications** inside a single Next.js 16 App Router codebase:

1. **Customer Storefront** — A minimalist editorial shopping experience with interactive scroll/mouse parallax, live catalog search, multi-facet filtering, persistent cart & wishlist, multi-step checkout, Razorpay payment verification, and self-service order tracking/cancellation.
2. **Admin Operations Console (`/admin`)** — A fully responsive back-office dashboard (desktop sidebar + mobile slide-out drawer + mobile bottom quick-nav) for sales analytics, product/gallery CRUD, batch UK-size & hex-color variant management, fulfillment, and one-click Razorpay refund approvals.

| Metric | Scope |
| :--- | :--- |
| **App Router Pages** | **20** (11 customer + 9 admin) |
| **REST API Endpoints** | **32** route handlers across public, customer, and admin tiers |
| **Database Tables** | **10** normalized relational tables on Turso Edge SQLite |
| **Auth Model** | Dual role-based JWT (`users` & `admins`) with `bcryptjs` hashing |
| **Media Pipeline** | Client-side Canvas compression → streamed Cloudinary CDN uploads |
| **Currency Handling** | Integer **paise** end-to-end (`₹1 = 100 paise`) to prevent rounding drift |

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Client["Client Layer (Next.js App Router + React 19)"]
        Store["Customer Storefront<br/>(11 Pages)"]
        Admin["Admin Console<br/>(9 Pages)"]
    end

    subgraph Server["Serverless API Layer (32 Route Handlers)"]
        PublicAPI["Public Catalog & Auth APIs"]
        UserAPI["Customer APIs<br/>(getUserFromRequest)"]
        AdminAPI["Admin APIs<br/>(withAdminAuth)"]
    end

    subgraph Services["External Services & Storage"]
        Turso[("Turso (libSQL)<br/>10 Relational Tables")]
        Razorpay["Razorpay API<br/>(Orders, HMAC Verify, Refunds)"]
        Cloudinary["Cloudinary CDN<br/>(upload_stream Storage)"]
    end

    Store --> PublicAPI
    Store --> UserAPI
    Admin --> AdminAPI
    Admin --> PublicAPI

    PublicAPI --> Turso
    UserAPI --> Turso
    UserAPI --> Razorpay
    AdminAPI --> Turso
    AdminAPI --> Razorpay
    AdminAPI --> Cloudinary
```

### Database Schema (Entity-Relationship Overview)

```mermaid
erDiagram
    users ||--o{ addresses : "saves"
    users ||--o{ cart_items : "holds"
    users ||--o{ wishlist_items : "bookmarks"
    users ||--o{ orders : "places"

    products ||--o{ product_variants : "has"
    products ||--o{ product_images : "displays"
    products ||--o{ wishlist_items : "saved in"

    product_variants ||--o{ cart_items : "added to"
    product_variants ||--o{ order_items : "purchased as"

    addresses ||--o{ orders : "ships to"
    orders ||--o{ order_items : "contains"

    users {
        int id PK
        string name
        string email
        string password_hash
        datetime created_at
    }
    admins {
        int id PK
        string email
        string password_hash
    }
    products {
        int id PK
        string name
        string description
        string category
        int base_price "paise"
        string image_url
        int is_active "soft-delete flag"
        datetime created_at
    }
    product_variants {
        int id PK
        int product_id FK
        string size "UK 6 - UK 10"
        string color
        string color_hex
        int stock
        int price_override "paise (nullable)"
    }
    product_images {
        int id PK
        int product_id FK
        string url
        string image_url
        int sort_order
    }
    orders {
        int id PK
        int user_id FK
        int address_id FK
        string status "paid | shipped | delivered | cancelled"
        int total_amount "paise"
        string razorpay_order_id
        string razorpay_payment_id
        string shiprocket_awb
        string cancellation_status "none | requested | approved | rejected"
        string cancellation_reason
        datetime created_at
    }
```

---

## ⚙️ Key Engineering Highlights

### 1. Cryptographic Checkout & Automated Refund Lifecycle
Every payment is created, validated, and refunded server-side with **zero trust placed on client totals**:
- **Order Creation (`POST /api/checkout/create-order`)** verifies variant stock against the database, recomputes the authoritative total in **integer paise** (honoring variant `price_override` when set), and creates a Razorpay order.
- **HMAC-SHA256 Verification (`POST /api/checkout/verify`)** validates the `razorpay_order_id|razorpay_payment_id` digest against `RAZORPAY_KEY_SECRET` before persisting the order, inserting `order_items`, decrementing variant stock, and clearing the cart.
- **Refund & Inventory Restoration (`POST /api/admin/orders/[id]/cancel/approve`)** triggers a real Razorpay refund (`razorpay.payments.refund`), restores purchased quantities back to `product_variants.stock`, and marks the order `cancelled` / `approved`.

```mermaid
sequenceDiagram
    actor Customer
    participant UI as Checkout UI
    participant API as Next.js API
    participant DB as Turso (libSQL)
    participant RZP as Razorpay

    Customer->>UI: Confirm shipping & pay
    UI->>API: POST /api/checkout/create-order
    API->>DB: Verify cart stock & compute total (paise)
    API->>RZP: Create Razorpay order (INR)
    RZP-->>API: razorpayOrderId
    API-->>UI: Return orderId, amount, keyId

    Customer->>RZP: Complete payment in Razorpay Modal
    RZP-->>UI: order_id, payment_id, signature

    UI->>API: POST /api/checkout/verify
    API->>API: Verify HMAC-SHA256 signature
    API->>DB: Insert orders + order_items
    API->>DB: Decrement variant stock & clear cart
    API-->>UI: 201 Created { orderId, status: "paid" }
```

### 2. Serverless-Safe Media Pipeline (Zero Filesystem Dependency)
- Early iterations hit read-only filesystem (`EROFS`) errors on Vercel serverless functions when writing uploads locally.
- Solved via a **two-stage cloud media pipeline**:
  1. **Browser-side Canvas compression** (`lib/compressImage.js`) resizes high-res uploads (max 1600×1600, skipping SVGs/GIFs and files under 400 KB) to keep requests comfortably below Vercel's 4.5 MB payload limit.
  2. **Streamed Cloudinary upload** (`POST /api/admin/products/[id]/images`) pipes buffers directly to `cloudinary.uploader.upload_stream` into the `aven-products` folder, saving CDN URLs in Turso.
- Includes a standalone migration script (`scripts/migrate-images-to-cloudinary.mjs`) that migrated legacy base64 database images to Cloudinary URLs and updated product cover thumbnails.

### 3. Perceptual RGB Color-Naming Engine (`lib/colors.js`)
When admins pick or enter any 3- or 6-digit hex color code for a footwear variant, the app automatically resolves the closest human-readable fashion color name from a curated **93-color palette** (plus **10 footwear quick presets**) using a perceptually-weighted Euclidean RGB distance formula:

$$d^2 = 2(\Delta R)^2 + 4(\Delta G)^2 + 3(\Delta B)^2$$

Weighting green (4×), blue (3×), and red (2×) mirrors human eye sensitivity for much more accurate color naming than naive unweighted RGB distance.

### 4. Dual Role-Based JWT Auth & Higher-Order Route Guard
- Passwords hashed with `bcryptjs` (salt rounds: `10`).
- Separate `users` and `admins` tables with distinct 7-day JWT tokens (`authToken` and `adminAuthToken`).
- Admin endpoints are wrapped with the `withAdminAuth(handler)` HOF (`lib/withAdminAuth.js`), verifying `Bearer` token integrity and enforcing `decoded.role === "admin"` before any handler logic executes.

### 5. Referential Data Integrity via Smart Soft Deletes
In `DELETE /api/admin/products/[id]`, deleting a product checks whether any historical `order_items` reference its variants:
- **Referenced in past orders** → soft-deletes (`is_active = 0`) so customer order history and revenue analytics remain intact.
- **No order history** → cleanly purges the product, its variants, and gallery images from Turso (while always removing active cart and wishlist references).

### 6. Polished Motion, Performance & SEO
- **React Compiler enabled** (`reactCompiler: true`) in `next.config.mjs` with **Tailwind CSS v4** `@theme` design tokens (`#0e0e0c` ink, `#f2efe6` paper, `#b7e8f7` ice-blue accent).
- **60/120fps Hero Parallax** (`components/HeroSection.js`) driven by `requestAnimationFrame` combining scroll parallax, desktop mouse tracking, 3D counter-parallax badges, metallic gradient text shimmer, and an infinite ticker marquee.
- **IntersectionObserver Scroll Reveals** (`components/ScrollReveal.js`) with staggered delays.
- **Event-Driven UI Sync**: `useCartCount` and `useWishlistCount` hooks broadcast `cart-updated` / `wishlist-updated` window events so header badges stay synchronized across views without extra state-management bloat.
- **Dynamic SEO**: `app/sitemap.js` dynamically queries active products from Turso, `app/robots.js` disallows private/admin routes, and `app/layout.js` configures OpenGraph, Twitter Cards, and Web Manifest metadata.

---

## ✨ Features

### Customer Storefront
- **Editorial Homepage** — Dynamic hero, category strip (Sneakers / Boots / Trainers), Recent Products & Offers sections loaded live from Turso with graceful empty states, plus brand craft story.
- **Catalog & Discovery (`/products`)** — Live navbar search dropdown with instant suggestions, desktop sidebar filters & mobile bottom-sheet sort/filter modals (category, price range, UK/EU size, color swatch, sort options).
- **Product Detail Page (`/products/[id]`)** — Multi-image gallery, interactive color swatches & UK size selector, live stock checks, variant price overrides, add-to-cart & wishlist toggles.
- **Persistent Cart & Wishlist** — Quantity updates, stock guardrails, optimistic wishlist toggling with live navbar badges.
- **Multi-Step Checkout (`/checkout`)** — Guided Shipping → Payment → Review flow, full saved address CRUD, and Razorpay Checkout modal integration.
- **Account & Order Management (`/account`, `/orders`)** — Profile view, saved addresses, order history, order confirmation receipt, and self-service cancellation requests on `paid` orders.

### Admin Operations Console (`/admin`)
- **Dedicated Responsive Shell** — Sticky top bar with live-store shortcut, desktop sidebar, mobile slide-out drawer, mobile bottom quick-nav bar, and live pending-cancellation badge counter.
- **Analytics Dashboard (`/admin/analytics`)** — Total revenue (completed orders), order count, actionable pending cancellation card, proportional order status breakdown bars, and Top 5 best-selling products.
- **Product & Variant Manager (`/admin/products`)** — Create/edit/delete products, multi-image drag/select upload with cover photo selection, and a 2-step batch **Color + UK 6–10 Size/Stock** configurator with live hex auto-naming.
- **Order Fulfillment (`/admin/orders`)** — Inspect customer order details, mark `paid` orders as `shipped` with generated AWB tracking numbers.
- **Cancellation Queue (`/admin/cancellations`)** — Review customer cancellation reasons; approve (triggers Razorpay refund + stock restore) or reject requests.

---

## 🔌 API Reference

All **32** route handlers live under `app/api/`. Auth tiers: **Public** (no token), **Customer** (`Bearer <authToken>`), **Admin** (`Bearer <adminAuthToken>` with `role: "admin"`).

<details>
<summary><b>Public & Customer Endpoints (18 routes)</b></summary>

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/products` | Public | List active products with aggregated variants, sizes & colors (filter by `?category=`) |
| `GET` | `/api/products/[id]` | Public | Fetch single product with variants (incl. `color_hex`) & sorted gallery images |
| `GET` | `/api/images/[id]` | Public | Legacy endpoint serving base64-stored images with immutable cache headers |
| `GET` | `/api/test-db` | Public | Database connectivity check listing SQLite tables |
| `POST` | `/api/auth/signup` | Public | Register customer account (`bcryptjs` hash) and return 7-day JWT |
| `POST` | `/api/auth/login` | Public | Authenticate customer credentials and return 7-day JWT |
| `GET` | `/api/account` | Customer | Fetch authenticated customer profile |
| `GET, POST, PUT, DELETE` | `/api/addresses` | Customer | List, create, update, or delete saved shipping addresses |
| `PUT, DELETE` | `/api/addresses/[id]` | Customer | Update or delete a specific shipping address |
| `GET, POST` | `/api/cart` | Customer | Retrieve cart items joined with variant/product info; add/increment item |
| `PUT, DELETE` | `/api/cart/[itemId]` | Customer | Update cart item quantity or remove item |
| `GET, POST` | `/api/wishlist` | Customer | List or add wishlisted products (idempotent duplicate handling) |
| `DELETE` | `/api/wishlist/[productId]` | Customer | Remove a product from the wishlist |
| `POST` | `/api/checkout/create-order` | Customer | Validate stock, compute authoritative paise total, create Razorpay order |
| `POST` | `/api/checkout/verify` | Customer | Verify HMAC-SHA256 signature, create order, decrement stock, clear cart |
| `GET` | `/api/orders` | Customer | List authenticated customer's orders |
| `GET` | `/api/orders/[id]` | Customer | Get detailed view of a specific order |
| `POST` | `/api/orders/[id]/cancel` | Customer | Submit cancellation request (allowed on `paid` orders) |

</details>

<details>
<summary><b>Admin Endpoints (14 routes)</b></summary>

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/admin/auth/login` | Public | Authenticate admin user and issue JWT with `role: "admin"` |
| `GET` | `/api/admin/analytics` | Admin | Revenue, completed order count, status breakdown, top 5 products, pending cancellations |
| `GET, POST` | `/api/admin/products` | Admin | List active products or create a new catalog item |
| `GET, PUT, DELETE` | `/api/admin/products/[id]` | Admin | Fetch, update, or smart soft/hard delete a product |
| `GET, POST` | `/api/admin/products/[id]/images` | Admin | List gallery images or stream multi-image uploads to Cloudinary |
| `DELETE` | `/api/admin/products/[id]/images/[imageId]` | Admin | Delete a product gallery image |
| `POST` | `/api/admin/variants` | Admin | Create/upsert single or batch UK-size variants with hex color & stock |
| `PUT, DELETE` | `/api/admin/variants/[id]` | Admin | Update or delete a specific product variant |
| `GET` | `/api/admin/orders` | Admin | List all orders joined with customer metadata |
| `GET` | `/api/admin/orders/[id]` | Admin | Fetch single order detail for fulfillment review |
| `POST` | `/api/admin/orders/[id]/ship` | Admin | Mark `paid` order as `shipped` and assign tracking AWB |
| `POST` | `/api/admin/orders/[id]/cancel/approve` | Admin | Trigger Razorpay refund, restore variant stock, cancel order |
| `POST` | `/api/admin/orders/[id]/cancel/reject` | Admin | Reject pending cancellation request |
| `GET` | `/api/admin/cancellations` | Admin | List all orders with `cancellation_status = 'requested'` |

</details>

---

## 🛠 Tech Stack

| Layer | Technology | Version |
| :--- | :--- | :--- |
| **Framework** | Next.js (App Router, React Compiler) | `16.3.4` |
| **UI Library** | React / React DOM | `19.2.8` |
| **Styling** | Tailwind CSS v4 + `@tailwindcss/postcss` | `^4` |
| **Typography** | `next/font/google` (Space Grotesk, Inter, JetBrains Mono) | Built-in |
| **Database** | Turso (libSQL) via `@libsql/client` | `^0.18.0` |
| **Payments** | Razorpay Node SDK + Node `crypto` (HMAC-SHA256) | `^2.9.8` |
| **Media CDN** | Cloudinary Node SDK (`upload_stream`) | `^2.11.0` |
| **Auth & Security** | `jsonwebtoken` + `bcryptjs` | `^9.0.3` / `^3.0.3` |
| **Tooling** | ESLint 9 + `eslint-config-next` + `babel-plugin-react-compiler` | `^9` / `16.3.4` / `1.0.0` |

---

## 📂 Project Structure

```text
aven/
├── app/
│   ├── (customer)/                # Customer storefront route group (11 pages)
│   │   ├── page.js                # Editorial homepage (dynamic SSR)
│   │   ├── products/              # Catalog listing (filters/sort) & [id] detail page
│   │   ├── cart/                  # Shopping bag
│   │   ├── wishlist/              # Saved items
│   │   ├── checkout/              # 3-step checkout + Razorpay integration
│   │   ├── order-confirmation/    # Post-payment confirmation receipt
│   │   ├── orders/                # Order history & [id] detail/cancel
│   │   ├── account/               # Profile & saved addresses
│   │   └── auth/                  # Customer sign-in / sign-up
│   ├── admin/                     # Admin console (9 pages)
│   │   ├── layout.js              # Responsive shell (sidebar + drawer + bottom nav)
│   │   ├── login/                 # Admin authentication
│   │   ├── analytics/             # Revenue, status breakdown & top sellers
│   │   ├── products/              # Catalog table, /new, and [id] variant/image studio
│   │   ├── orders/                # Orders list & [id] shipping fulfillment
│   │   └── cancellations/         # Refund approval / rejection queue
│   ├── api/                       # 32 RESTful Next.js route handlers
│   ├── layout.js                  # Root fonts, SEO metadata, OpenGraph & Twitter cards
│   ├── globals.css                # Tailwind v4 @theme design tokens
│   ├── robots.js                  # Dynamic robots.txt rules
│   └── sitemap.js                 # Dynamic XML sitemap from Turso DB
├── components/                    # Shared UI components
│   ├── HeroSection.js             # RAF parallax, shimmer headline & marquee ticker
│   ├── Navbar.js                  # Live search dropdown, badges & mobile drawer
│   ├── HomeProductSections.js     # Recent & Offers grids with optimistic wishlist
│   ├── HomeBestSellers.js         # Best sellers product grid
│   └── ScrollReveal.js            # IntersectionObserver slide/fade animations
├── lib/                           # Core services, auth & utilities
│   ├── db.js                      # Turso libSQL client
│   ├── auth.js                    # bcryptjs + JWT sign/verify helpers
│   ├── withAdminAuth.js           # HOF middleware guard for admin routes
│   ├── getAdminFromRequest.js     # Admin Bearer token extraction & role check
│   ├── getUserFromRequest.js      # Customer Bearer token extraction
│   ├── razorpay.js                # Razorpay SDK instance
│   ├── cloudinary.js              # Cloudinary v2 SDK config
│   ├── colors.js                  # 93-color palette & perceptual RGB naming engine
│   ├── compressImage.js           # Client-side Canvas image compression
│   ├── apiClient.js               # Authenticated fetch wrapper + 401 redirect
│   ├── useCartCount.js            # Event-synced cart badge hook
│   └── useWishlistCount.js        # Event-synced wishlist badge hook
├── scripts/                       # Maintenance & migration utilities
│   ├── clean-store-data.mjs       # Safely resets catalog/order tables (keeps users/admins)
│   └── migrate-images-to-cloudinary.mjs  # Migrates legacy base64 DB images to Cloudinary
├── public/                        # Static hero/product assets & web manifest
├── .env.example                   # Environment variable template
└── next.config.mjs                # React Compiler & Cloudinary remote image patterns
```

---

## 🚀 Local Development Setup

### 1. Clone & Install

```bash
git clone https://github.com/shankss-18/aven.git
cd aven
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env.local` and fill in your credentials:

```bash
cp .env.example .env.local
```

| Variable | Purpose | Required |
| :--- | :--- | :---: |
| `TURSO_DATABASE_URL` | Turso libSQL connection URL (`libsql://<db>.turso.io`) | Yes |
| `TURSO_AUTH_TOKEN` | Turso database authentication token | Yes |
| `JWT_SECRET` | Strong random secret used to sign customer & admin JWTs | Yes |
| `RAZORPAY_KEY_ID` | Razorpay API Key ID (test or live) | Yes |
| `RAZORPAY_KEY_SECRET` | Razorpay secret for order creation, HMAC verification & refunds | Yes |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name for product images | Yes |
| `CLOUDINARY_API_KEY` | Cloudinary API key | Yes |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret | Yes |
| `NEXT_PUBLIC_BASE_URL` | Public site URL for canonical SEO, sitemap & OG tags (`http://localhost:3000` locally) | Yes |
| `NEXT_PUBLIC_RAZORPAY_KEY_ID` | Public Razorpay Key ID exposed to checkout browser script | Optional |

### 3. Run the App

```bash
npm run dev      # Start dev server at http://localhost:3000
npm run lint     # Run ESLint
npm run build    # Create production build
npm start        # Run production server locally
```

### 4. Utility Scripts

```bash
# Migrate any legacy base64 DB images in product_images to Cloudinary CDN
node scripts/migrate-images-to-cloudinary.mjs

# Reset catalog & order tables (preserves users, admins, and addresses)
node scripts/clean-store-data.mjs
```

### Deploying to Vercel
1. Import this repository into [Vercel](https://vercel.com/).
2. Add all variables from `.env.example` in **Settings → Environment Variables**.
3. Set `NEXT_PUBLIC_BASE_URL` to your deployed domain (for accurate `sitemap.xml`, `robots.txt`, and OpenGraph tags).
4. Deploy — `next.config.mjs` already whitelists `res.cloudinary.com` and `*.vercel.app` image origins.

---

## 🧭 Future Roadmap

Transparency on current scope and planned engineering improvements:
- [ ] **Live Shipping Integration** — Replace the current mock AWB generator (`MOCKAWB...` in `/api/admin/orders/[id]/ship`) with live Shiprocket shipment creation & tracking webhooks.
- [ ] **Razorpay Webhooks & DB Transactions** — Add webhook reconciliation for asynchronous payment captures/failures and wrap checkout stock decrements inside explicit libSQL transactions.
- [ ] **Cookie-Based HttpOnly Auth** — Upgrade client `localStorage` JWT storage to `HttpOnly`, `SameSite=Lax` cookies with CSRF protection.
- [ ] **Request Validation & Testing** — Add schema validation (e.g., Zod) across API payloads plus Vitest/Playwright E2E tests for checkout and admin workflows.
- [ ] **Remove Debug Endpoint** — Gate or remove `/api/test-db` in production builds.

---

## 👤 Author

Built by **[@shankss-18](https://github.com/shankss-18)**

If you're a recruiter or engineer reviewing this repository and would like to walk through the architecture, trade-offs, or live demo, feel free to reach out!
