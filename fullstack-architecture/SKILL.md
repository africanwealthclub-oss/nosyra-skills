---
name: fullstack-architecture
description: Use when building a complex website, web app, dashboard backend, or any system with a database, API, admin area, or user accounts. Covers project structure, React/TypeScript frontend architecture, PHP/MySQL REST API conventions, schema design, validation, file uploads, error handling, shared-hosting (cPanel) deployment, and Next.js alternatives.
---

# Full-Stack Architecture

Default stack: React + TypeScript + Vite (or Next.js) frontend, PHP 8+ REST API, MySQL/MariaDB. Design the data model and API contract before building screens.

## 1. Process

1. List entities, relationships, roles, and the 5 to 10 core user flows.
2. Draft schema (tables, keys, indexes) and API endpoint list.
3. Define TypeScript types and Zod schemas mirroring API responses.
4. Build backend endpoint by endpoint with validation and auth, then the UI against it.
5. Seed realistic data. Test every flow end to end.

## 2. Repository layout

```
/frontend
  src/
    app/            routes, providers, layouts
    components/ui/  design-system primitives
    features/<x>/   components, hooks, api, schemas, types per feature
    lib/            api client, utils, formatters
    styles/         tokens, globals
/api
  public/index.php  single entry (front controller)
  src/
    Controllers/ Services/ Repositories/ Middleware/ Validation/ Support/
  config/           env loading, db, cors
  migrations/       numbered SQL files
  .env              never committed
```

Keep controllers thin: validate, authorize, call service, return JSON. SQL lives in repositories.

## 3. API conventions

- REST, plural nouns: `GET /api/products`, `POST /api/products`, `GET /api/products/{id}`, `PATCH`, `DELETE`.
- JSON envelope: `{ "data": ..., "meta": { "page":1, "perPage":20, "total":134 } }`; errors: `{ "error": { "code":"VALIDATION_FAILED", "message":"...", "fields": { "email":"Invalid email" } } }`.
- Status codes: 200, 201, 204, 400, 401, 403, 404, 409, 422, 429, 500. Never 200 for errors.
- Pagination `?page=&perPage=` (cap perPage at 100), sorting `?sort=-created_at`, filtering `?status=paid&q=term`, date ranges `?from=&to=`.
- Versioning: `/api/v1`. Idempotency keys for payment and order creation.
- Never expose internal IDs where enumeration matters; check ownership on every record (see `auth-rbac-security`).

## 4. PHP backend standards

- Strict types, PSR-4 autoload via Composer, PDO only, always prepared statements, `PDO::ERRMODE_EXCEPTION`, `utf8mb4`.
- Central exception handler returning the error envelope; log details server-side, never leak stack traces.
- Request validation layer (required, type, length, enum, exists). Reject unknown fields on writes.
- Transactions for multi-step writes (order + items + stock).
- Env config via `.env` (vlucas/phpdotenv or manual); `.env` outside web root or denied by `.htaccess`.
- CORS: allow only known origins, handle `OPTIONS` preflight.
- Rate limit sensitive endpoints (login, reset, checkout, contact forms).

## 5. MySQL schema rules

- Every table: `id` (BIGINT UNSIGNED AUTO_INCREMENT or UUID), `created_at`, `updated_at`; `deleted_at` for soft delete where records must be recoverable.
- Foreign keys with explicit `ON DELETE` behavior. Index every FK and every column used in WHERE/ORDER BY of list queries; composite indexes for common filters.
- Money as integer minor units (`amount_kobo`) plus `currency` char(3). Never FLOAT.
- Status columns as enums or lookup tables; define allowed transitions in code.
- Unique constraints for natural keys (email, slug, SKU). Slugs for SEO URLs.
- Migrations are numbered, forward-only SQL files; keep a `schema_migrations` table.
- Add `audit_logs` (who, what, entity, before/after, ip, time) for admin systems.

## 6. File uploads

Validate extension AND real MIME (`finfo`), enforce size limits, generate random filenames, never trust client names, store outside executable paths, resize/compress images on upload (WebP), serve via direct URL or controlled download for private files, scan or restrict documents (PDF, images only unless required).

## 7. Frontend architecture

- Server state: TanStack Query (cache, retry, invalidation, optimistic updates). Client state: local state or Zustand sparingly.
- One typed API client (`fetch` wrapper): base URL from env, auth handling, error normalization, abort signals.
- Forms: React Hook Form + Zod; share schemas with API types.
- Routing: lazy-loaded routes, route guards by role, 404 and error boundary pages.
- UI states for every query: loading skeleton, empty, error with retry, stale indicator.
- Environment config via `import.meta.env`; no secrets in frontend.

## 8. Shared hosting / cPanel deployment (common case)

- Build frontend (`npm run build`), upload `dist/` to `public_html`; API in `/api` or subdomain.
- SPA routing `.htaccess`:
```
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_URI} !^/api
RewriteRule . /index.html [L]
```
- Enable HTTPS redirect, gzip/brotli, long cache headers for hashed assets, `no-cache` for `index.html`.
- Deny access to `.env`, `/migrations`, `/vendor` via `.htaccess`.
- Document deploy steps in `DEPLOY.md`: build, upload, run migrations, set env, clear cache.
- Set up daily database backup (cron + mysqldump) and keep off-server copies.

## 9. When to choose Next.js instead

SEO-critical content sites, e-commerce with many indexable product pages, or heavy server rendering needs. Use App Router, server components for data, route handlers or the PHP API for backend, ISR for catalog pages.

## 10. Observability

Structured logs, error tracking (Sentry), uptime monitor, slow-query log, admin-visible audit trail.

## 11. Checklist

- [ ] Entities, schema, endpoints, roles documented before code
- [ ] Prepared statements everywhere; validation on every write
- [ ] Consistent envelope, status codes, pagination
- [ ] Types/schemas shared; all UI states handled
- [ ] Seed data, migrations, `.env.example`, `DEPLOY.md`, README
- [ ] Backups and error logging in place
