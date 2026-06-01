# MultiShop — Multi-Tenant E-Commerce Platform

A React + TypeScript marketplace platform where multiple vendors can run their own branded stores under one roof.

## What's inside

Five separate portals that work together:

- **Landing Page** — public-facing site with store listings, pricing, and demo request
- **Admin Console** — platform-level dashboard for managing tenants, vendors, orders, and revenue
- **Vendor Dashboard** — each vendor's workspace for managing their own products, orders, and store appearance
- **Customer Hub** — unified shopping experience across all stores with a single cart
- **Tenant Storefront** — individual branded store pages on custom subdomains

## Tech stack

- React 18 + TypeScript
- Vite
- Tailwind CSS
- Redux Toolkit (state management)
- Framer Motion (animations)
- Lucide React (icons)

## Getting started

```bash
npm install
npm run dev
```

Open `http://localhost:5173` and you'll land on the platform homepage.

## Trying out the roles

The navbar has a **Dashboard** dropdown where you can switch between views:

- **Home** — the public landing page
- **Vendor Dashboard** — try managing a store (use any demo vendor)
- **Customer** — shop across stores with a unified cart
- **Storefront** — see what a vendor's public store looks like

The **Admin Console** is accessible via the "SOFTWARE" button on the landing page.

## Project structure

```
src/
  components/       # All page-level components
    ui/             # Reusable UI pieces
  context/          # SaaSContext — global state provider
  data/             # Seed data for tenants, products, orders
  store/            # Redux store and slices
  types.ts          # Shared TypeScript types
```

## Notes

- All data is in-memory. Refreshing the page resets everything (by design for this demo).
- The five demo stores (Indus, Kora, Grantha, Akasha, Vedic) each have their own products, theme, and order history.
- Payment flows are mocked — no real transactions happen.
