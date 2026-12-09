---
name: web-qa-launch
description: Use before delivering or launching any website or web app, or when asked to audit, test, optimize, or fix performance, SEO, accessibility, responsiveness, or bugs. Provides test matrix, performance budgets, accessibility and SEO audits, end-to-end test flows, launch checklist, and post-launch monitoring.
---

# QA and Launch

Nothing ships on assumption. Run the site, test the flows, fix, retest.

## 1. Test matrix

- Widths: 360, 390, 768, 1024, 1280, 1440+. No horizontal scroll, no overlaps, readable text.
- Browsers: latest Chrome, Safari (iOS), Firefox, Samsung Internet; Edge if B2B.
- Devices: mid-range Android on throttled "Slow 4G", plus desktop.
- Themes: light and dark if supported. Zoom to 200% and text-size increase.
- Inputs: touch, mouse, keyboard only, screen reader spot-check (VoiceOver/TalkBack).

## 2. Functional QA

Click every nav item, button, link, form, filter, and modal. Check:
- Forms: required fields, invalid input, long input, special characters, double submit, success and failure states, emails actually arrive.
- Auth: register, login, wrong password, reset, logout, session expiry, role restrictions.
- CRUD: create, edit, delete, validation, concurrent edit, pagination, search, empty list.
- E-commerce: add/remove/update cart, coupon, shipping zones, payment success/fail/abandon, stock limits, order emails.
- 404 page, 500 handling, offline/slow network behavior, back/forward buttons, deep links and refresh on every route (SPA rewrite works).
- Console free of errors and warnings; network tab free of failed requests.

## 3. Automated tests (critical paths only)

- Playwright end-to-end for: signup/login, primary conversion flow (checkout / enquiry / booking), one admin CRUD cycle.
- Unit tests for money calculations, state transitions, validators, permission checks.
- axe-core scan on key pages (integrate in Playwright).
- Run in CI on each push when a repo exists.

## 4. Performance budgets

- Core Web Vitals (mobile, p75): LCP < 2.5s, INP < 200ms, CLS < 0.1.
- Lighthouse mobile: Performance 90+, Accessibility 95+, Best Practices 95+, SEO 95+.
- Initial JS < 200KB gzipped for marketing pages; route-split dashboards.
- Hero image < 150KB, others < 100KB; modern formats, `srcset`, explicit dimensions, lazy-load below the fold.
- Fonts: max 2 families, subset, `font-display: swap`, preload the key weight.
- Caching: immutable long cache for hashed assets, short/no cache for HTML; gzip/brotli on; CDN (Cloudflare) when possible.
- Audit bundle (`vite-bundle-visualizer`), remove unused dependencies, dynamic import heavy libs (charts, editors, maps).
- Database: no N+1 queries, indexes on filtered columns, paginate everything, cache expensive aggregates.

## 5. Accessibility audit (WCAG 2.2 AA)

Contrast 4.5:1/3:1; visible focus; keyboard operability; semantic landmarks and one `h1`; labels tied to inputs; alt text; no color-only meaning; target size 44px; modals trap/return focus; announcements for toasts/errors (`aria-live`); reduced motion; zoom/reflow works; captions for video.

## 6. SEO and sharing audit

- Unique title (50 to 60 chars) and meta description (140 to 160) per page; one `h1`; clean slugs; canonical tags.
- Open Graph + Twitter cards with real images (1200x630).
- `sitemap.xml`, `robots.txt`, favicon set, 404 status codes correct, redirects (301) from old URLs.
- Structured data: Organization/LocalBusiness, Product/Offer, BreadcrumbList, FAQ, Article as relevant.
- Local SEO for local businesses: NAP consistent, Google Business Profile link, embedded map, city/region keywords in natural copy.
- Pre-render or server-render public pages that must rank; verify with "view source".
- Submit to Google Search Console and Bing Webmaster Tools after launch.

## 7. Content and brand QA

No lorem ipsum, placeholder names, broken images, or inconsistent spelling. Consistent currency, phone formats, dates. Real contact details, working WhatsApp link, legal pages (privacy, terms, returns).

## 8. Security pass

Run the security test pass from `auth-rbac-security`. Confirm HTTPS, secure headers, no exposed `.env`/`.git`, debug off.

## 9. Launch checklist

- [ ] Domain, DNS, SSL, www/non-www redirect set
- [ ] Production env vars and payment keys switched from test to live; live payment tested with a small real transaction and refunded
- [ ] Email deliverability: SPF, DKIM, DMARC set; forms send to correct inbox
- [ ] Analytics (GA4), Meta Pixel, conversion events verified in real time
- [ ] Backups scheduled and one restore tested
- [ ] Error tracking and uptime monitoring active
- [ ] 301 redirects, sitemap, robots, Search Console submitted
- [ ] Favicon, OG image, social links, cookie/consent notice where required
- [ ] Client handoff: admin credentials (securely), `README.md`, `DEPLOY.md`, short video or guide for the admin, support/maintenance terms

## 10. Post-launch (first 14 days)

Monitor errors and uptime daily, watch Core Web Vitals field data, review form/checkout drop-off, fix top issues, collect client feedback list, schedule monthly maintenance (updates, backups check, security, performance).

## 11. Bug report format when issues are found

`Page/flow` / `Steps` / `Expected` / `Actual` / `Device+browser` / `Severity` / `Fix applied`. Fix, retest, and note in the delivery summary.
