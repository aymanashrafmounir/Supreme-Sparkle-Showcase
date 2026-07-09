# Deployment

The production project targets Cloudflare Pages.

## Required Services

- Cloudflare Pages project
- D1 database
- R2 bucket
- KV namespace
- Wrangler CLI

## Example Bindings

```toml
[[d1_databases]]
binding = "DB"
database_name = "supreme_sparkle"
database_id = "replace-with-d1-id"

[[r2_buckets]]
binding = "PRODUCT_IMAGES"
bucket_name = "supreme-sparkle-images"

[[kv_namespaces]]
binding = "CACHE_KV"
id = "replace-with-kv-id"
```

## Example Secrets

```env
ADMIN_PASSWORD=
ADMIN_JWT_SECRET=
WHATSAPP_NUMBER=
```

