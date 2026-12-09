---
name: auth-rbac-security
description: Use when building login, registration, password reset, user roles and permissions, admin areas, multi-tenant data, APIs, payments webhooks, or file uploads. Covers authentication, sessions/JWT, RBAC schema and enforcement, OWASP-aligned hardening, audit logging, and a security checklist for PHP/MySQL and React apps.
---

# Auth, RBAC, and Security

Security is enforced on the server. Hiding a button is UX, not protection.

## 1. Authentication

- Passwords: `password_hash($pw, PASSWORD_ARGON2ID)` (or `PASSWORD_DEFAULT`), `password_verify`, rehash when needed. Minimum 8 chars, check against common passwords, no composition tyranny.
- Sessions (preferred for same-site apps): server session or opaque token in cookie with `HttpOnly; Secure; SameSite=Lax`, regenerate ID on login, absolute and idle timeouts, logout destroys session.
- JWT only when needed (mobile/third-party): short-lived access token (10 to 15 min) + rotating refresh token stored hashed in DB; never put JWTs in localStorage if cookies are possible.
- Login: generic error ("Email or password incorrect"), rate limit per IP and per account, incremental lockout, log failures.
- Password reset: random 32-byte token, store hash, single use, 30 to 60 min expiry, invalidate sessions after reset, same response whether email exists or not.
- Email verification for public sign-ups. Optional TOTP 2FA for admins/owners.
- CSRF: SameSite cookies plus CSRF token (double-submit or header) on state-changing requests.

## 2. RBAC data model

```
users(id, email, password_hash, status, ...)
roles(id, name)                       -- owner, admin, manager, staff, customer
permissions(id, key)                  -- products.create, orders.refund, users.manage
role_permissions(role_id, permission_id)
user_roles(user_id, role_id)          -- or roles.id on users for single-role systems
```

- Permission keys: `resource.action`. Check permissions, not role names, in code.
- Middleware: `authenticate` then `authorize('orders.refund')`. Deny by default.
- Frontend: fetch `/me` with role and permissions; use for nav and button visibility only; server re-checks every request.
- Super-admin actions (role changes, deletes, exports) require extra confirmation and audit entries.

## 3. Object-level authorization (stops IDOR)

Every query for user-owned data includes the owner/tenant scope: `WHERE id = ? AND tenant_id = ?`. Return 404 (not 403) for other tenants' records. Test by requesting another user's ID.

Multi-tenant: `tenant_id` on every tenant table, enforced in repositories, indexed, included in unique keys.

## 4. Input and output

- SQL injection: prepared statements only, never string-concatenate SQL, whitelist sort columns.
- XSS: escape output (React does by default; never use `dangerouslySetInnerHTML` with user content without sanitizing, e.g. DOMPurify). PHP: `htmlspecialchars` when rendering HTML.
- Validate type, length, format, enum on the server for every field. Trim and normalize emails and phones.
- Mass assignment: whitelist writable fields; never bind raw request body to models.
- SSRF/Open redirect: validate URLs and redirect targets against allowlist.

## 5. File uploads

Allowlist types, verify MIME with `finfo`, size limit, random filename, store outside web root or in non-executable directory, no `.php` execution in upload folders (`php_flag engine off` / deny handler), re-encode images.

## 6. Payment webhooks

- Paystack: verify `x-paystack-signature` = HMAC SHA512 of the raw request body with the secret key (`hash_equals`).
- Flutterwave: compare `verif-hash` header to the secret hash you set.
- Always verify the transaction server-side with the provider API (amount, currency, reference, status) before fulfilling. Make handlers idempotent (store processed event/reference).
- Never trust amounts or prices from the client.

## 7. Transport and headers

HTTPS everywhere, HSTS, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` or CSP `frame-ancestors`, `Referrer-Policy`, a Content-Security-Policy tuned to the app, strict CORS allowlist, no wildcard with credentials.

## 8. Secrets and operations

- Secrets in `.env`/host config, never in git or frontend bundles. Rotate keys after exposure.
- Separate dev/staging/prod credentials. Least-privilege DB user (no DROP/GRANT).
- Keep dependencies updated (`npm audit`, `composer audit`). Disable directory listing and debug output in production.
- Backups encrypted and tested for restore.

## 9. Audit logging

Log who, what, entity, before/after, IP, timestamp for logins, role changes, deletes, refunds, exports, settings changes. Show an Activity page in admin. Never log passwords, tokens, or full card data.

## 10. Privacy

Collect only necessary data, privacy policy and terms pages, consent for marketing, ability to delete/export user data, mask sensitive fields in UI and logs. Comply with Nigeria Data Protection Act and Ghana Data Protection Act expectations for client sites collecting personal data.

## 11. Security test pass (run before delivery)

- [ ] Access every admin route and API endpoint logged out, then as lowest role
- [ ] Swap IDs to access another user's record
- [ ] Inject `' OR 1=1` and `<script>` into every input
- [ ] Brute-force login (rate limit triggers)
- [ ] Upload a `.php` file renamed `.jpg`
- [ ] Replay and tamper a webhook; change cart price client-side
- [ ] Confirm `.env`, `/vendor`, `/migrations` are not downloadable
- [ ] Cookies flagged, headers present, no secrets in bundle
