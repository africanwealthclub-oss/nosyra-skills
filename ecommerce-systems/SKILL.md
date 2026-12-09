---
name: ecommerce-systems
description: Use when building online stores, order management, inventory, checkout, payments (Paystack, Flutterwave, bank transfer with proof), delivery zones, coupons, customer accounts, or e-commerce admin dashboards, especially for Nigeria and Ghana. Covers data model, order state machine, payment flow, inventory integrity, notifications, and storefront and admin UX.
---

# E-commerce Systems

Revenue-critical. Correctness of money and stock beats visual flourish.

## 1. Data model

```
products(id, name, slug, description, status, category_id, seo fields)
product_variants(id, product_id, sku, option values, price_minor, compare_at_minor, stock_qty, weight)
product_images(id, product_id, url, alt, position)
categories(id, parent_id, name, slug)
customers(id, name, email, phone, ...)
addresses(id, customer_id, line1, city, state, country, phone)
carts / cart_items            (guest via token cookie, merge on login)
orders(id, number, customer_id, status, payment_status, fulfilment_status,
       subtotal_minor, shipping_minor, discount_minor, total_minor, currency,
       delivery_zone_id, shipping_address_json, notes, created_at)
order_items(id, order_id, variant_id, name_snapshot, price_minor_snapshot, qty)
payments(id, order_id, provider, reference, amount_minor, currency, status, raw_json)
coupons(id, code, type, value, min_subtotal, starts_at, ends_at, usage_limit, used_count)
delivery_zones(id, name, states, fee_minor, eta_text)
stock_movements(id, variant_id, delta, reason, order_id, user_id, created_at)
```

- Snapshot product name and price on `order_items`; later edits must not change past orders.
- All money in integer minor units (kobo/pesewas). Round once, at defined points.
- Orders get human-readable numbers (e.g. `NSY-100245`).

## 2. State machines (enforce transitions in code)

- **Order**: `pending` → `confirmed` → `processing` → `shipped` → `delivered`; `cancelled`, `refunded` as terminal branches.
- **Payment**: `unpaid` → `pending` → `paid` | `failed` | `refunded` | `awaiting_verification` (bank transfer).
- Each transition: validate allowed, write audit log, fire notification, adjust stock when required.

## 3. Inventory integrity

- Decrement stock in a DB transaction at order confirmation (or reserve at checkout with expiry). Use `UPDATE ... SET stock_qty = stock_qty - ? WHERE id = ? AND stock_qty >= ?` and check affected rows to prevent oversell.
- Restock on cancel/refund. Record every change in `stock_movements`.
- Low-stock alerts in admin; out-of-stock badges and disabled add-to-cart on storefront.

## 4. Checkout and payment flow

1. Cart totals are recalculated on the server from DB prices; never trust client prices.
2. Create order (`pending`) and a unique payment `reference`.
3. Initialize payment server-side (Paystack `transaction/initialize` or Flutterwave payments endpoint) with amount in minor units and the order reference; redirect or open inline popup.
4. On return, verify with the provider API server-side (status, amount, currency, reference).
5. Also handle the webhook (verify signature, idempotent) because users close tabs.
6. On success: mark paid, deduct stock, send confirmation email and WhatsApp/SMS link, show order page.
7. On failure: keep cart, show clear retry path and alternative methods.

Supported methods to offer: card, bank transfer, USSD, mobile money (MoMo), pay on delivery (where the client wants), manual bank transfer with proof upload.

**Manual transfer with proof**: show bank details and order reference; customer uploads receipt image/PDF; order becomes `awaiting_verification`; admin approves/rejects with note; customer notified either way.

## 5. Storefront UX

- Catalog: fast filters (category, price, size, availability), sort, search with suggestions, consistent image ratio, quick view/add.
- Product page: gallery with zoom and swipe, variant selectors that update price/stock/images, clear delivery info, returns policy, trust badges, reviews, related products, sticky add-to-cart on mobile, WhatsApp "ask about this product" with prefilled message.
- Cart: drawer, qty edit, coupon field, delivery fee estimate, progress to free delivery.
- Checkout: guest option, minimal fields, phone normalization (`0803...` to `+234803...`), state/city selectors, address saved for returning users, total always visible, payment trust cues.
- Confirmation: order summary, next steps, tracking link, support contact.
- Transactional emails: order received, payment confirmed, shipped (with tracking), delivered, refund.

## 6. Admin dashboard (use `dashboard-admin-ui`)

- Overview: revenue, orders, average order value, conversion, low stock, pending payments/proofs, with comparison to previous period.
- Orders table: filters by status/payment/date, bulk status updates, print invoice/packing slip, order timeline, internal notes, refund action.
- Products: bulk edit, variants, image reorder, duplicate, CSV import/export, draft/published.
- Customers: order history, lifetime value, notes.
- Marketing: coupons, banners, abandoned-cart list.
- Settings: delivery zones, payment keys, tax, email templates, store info.
- Reports: sales by period/product/category/state, export CSV.

## 7. Growth features (add when asked or clearly valuable)

Abandoned cart recovery (email/WhatsApp), wishlist, reviews with moderation, back-in-stock notify, bundles, upsell on cart, referral codes, loyalty points, Meta Pixel and GA4 e-commerce events (view_item, add_to_cart, begin_checkout, purchase), product feed for Facebook/Instagram shops.

## 8. SEO for stores

Unique titles/meta per product and category, clean slugs, `Product` + `Offer` + `BreadcrumbList` structured data, canonical URLs for filter pages, XML sitemap, fast image delivery, descriptive alt text, server-render or pre-render catalog pages.

## 9. Checklist

- [ ] Money in minor units; prices recalculated server-side
- [ ] Order and payment state machines enforced; audit logs written
- [ ] Oversell impossible (atomic stock update); stock movements recorded
- [ ] Payment verified server-side and via idempotent webhook
- [ ] Failed, abandoned, and manual-transfer paths tested
- [ ] Delivery zones, fees, ETAs configured; emails send
- [ ] Admin can run the store day to day without a developer
