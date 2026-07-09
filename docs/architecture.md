# Architecture

## Overview

The production app uses a static React frontend on Cloudflare Pages and a serverless API through Pages Functions. D1 stores catalog and order data, R2 stores product images, and KV carries lightweight cache-version state.

## Main Areas

- Storefront: home, shop, product detail, checkout, order success, order tracking
- API: catalog, cart, checkout, orders, media, promotions, consultations
- Admin: password login, product CRUD, image uploads, order management, consultation inbox
- Data: D1 migrations for products, variants, carts, orders, promotions, and customer leads
- Storage: R2-backed product image pipeline
- Cache: public catalog responses use versioned cache keys

## Key Decisions

- Cloudflare Pages keeps hosting and API deployment together.
- D1 is enough for boutique ecommerce data volume and free-tier operations.
- R2 separates heavy product media from the repository.
- Cache invalidation uses a catalog version in KV instead of trying to purge every URL.

