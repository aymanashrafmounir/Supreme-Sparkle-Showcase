# Security

## Public Showcase Policy

This repository contains documentation only. It does not expose implementation code, production catalog data, customer records, images, D1 database IDs, R2 object keys, or secrets.

## Production Controls

- Admin routes require a signed session cookie
- Public checkout validates price, stock, phone, and address fields server-side
- Admin login is rate-limited
- Cart, checkout, order, and admin responses use no-store cache headers
- R2 upload path validates file type and size
- Public catalog cache is invalidated through a version key

