# Features

- Public product catalog with filtering and sorting
- Product detail pages with image fallback behavior
- Cash-on-delivery checkout
- Order lookup using order number and phone
- Shade consultation lead capture with WhatsApp follow-up
- Admin login with HTTP-only session cookie
- Product create, update, archive, and image upload flows
- Order status management
- Promotion management
- R2 media streaming endpoint
- Cloudflare D1 migrations and seeds

## Implementation Highlights

- Server-side stock and price validation during checkout
- No-store responses for checkout and admin routes
- Cached public catalog routes with version bumping after admin mutations
- Egyptian phone and governorate validation in checkout flows

