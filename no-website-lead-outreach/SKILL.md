# Ghana & Kenya No-Website Lead Outreach — Workflow (saved 3 Dec 2026)

## What changed
- OLD RULE (Dec 2, 2026): do NOT pitch no-website leads — assumed no budget.
- NEW RULE (Dec 3, 2026, user instruction): go back to Ghana and Kenya and pitch businesses WITH NO WEBSITE. This is a second route, alongside the UK workflow — UK continues in parallel, it does not stop.
- The pitch is different: not a rebuild/fix. It is "you have no website, you are invisible on Google, I will build you one" — a Launch website, quoted later in the client's currency (GHS in Ghana, KES in Kenya), never in the first email.

## Why this can work — and the budget filter
No-website does NOT always mean no money. It often means: the business is busy offline, gets work by referral/word of mouth, or never had anyone offer them a site. But many no-website listings ARE tiny one-person outfits with no budget, so filter hard:
- KEEP only if at least 2 of these money signals are true: 20+ Google reviews, 4.0+ rating, photos of a real office/shop/site, 3+ years on Maps, a Facebook page with recent posts, a WhatsApp Business number, multiple branches/locations, or a listing in a paid directory.
- SKIP: no reviews, no photos, no phone, closed/dissolved, a personal name with no business name, a market stall / single-room outfit with nothing to show.
- Ghana niches that pay: real estate, construction, engineering, logistics, hotels/guesthouses, schools, clinics, law firms, accounting firms, car dealerships, furniture/interior, event venues.
- Kenya niches that pay: construction, engineering, logistics, hotels/lodges, schools, clinics, law firms, SACCOs, car dealerships, agribusiness, manufacturers.
- NO Nigeria outreach — user rule stands.

## Step 1 — Find them on Google Maps (Instant Data Scraper)
1. Google Maps search, one search term at a time, e.g. "construction companies in Accra", "real estate agents in Kumasi", "hotels in Nairobi", "engineering firms in Mombasa".
2. Scroll the results list to the BOTTOM first, so all results load.
3. Scrape with Instant Data Scraper (Chrome), export CSV: name, rating, reviews count, category, address, phone, website, Maps URL.
4. Scrape ALL pages/leads first, before downloading any CSV.
5. Batch = 100 leads, in 10 groups of 10, each group a different city/search term. Never repeat a business already pitched (check against all earlier Ghana/Kenya pitch files first).

## Step 2 — Split website / no-website
- Website field empty OR website = a Facebook/Instagram link only OR website = a dead/parked domain = NO WEBSITE.
- Website leads go to the normal website-audit workflow (do NOT mix them into this file).
- No-website leads go to Step 3. Record counts: total scraped / website / no-website / kept after filter.

## Step 3 — Find their email (the "Gmail account" step)
Google Maps has NO email field, so enrich each kept lead in this order. Stop at the first verified email — do NOT guess:
1. Google search: `"<exact business name>" email` and `"<exact business name>" "@gmail.com"` and `"<exact business name>" contact`.
2. Facebook page (if linked from Maps): About section — email is often listed there. Also check the page's posts for a flyer with an email.
3. Instagram bio / link (if linked from Maps).
4. Business directories: Google Business Profile "Contact" (via search, not Maps), Yelp/Tripadvisor equivalent, local directories (e.g. Ghana Yello, Kenya Business Directory, BusinessList).
5. WhatsApp Business profile: tap the number on wa.me — the business profile sometimes shows an email. Link-open only, NO WhatsApp Web login, NO messages sent during checks. Do NOT WhatsApp a landline.
6. Enrichment tools if available: LocalProspects / Scrap.io, using name + phone + address.
- VERIFIED email only: the email must appear on a page/profile that names the same business (name + phone/address match). A Gmail address is fine — many Ghana/Kenya SMEs use Gmail as their business email.
- NEVER guess info@ / contact@ / admin@ on a domain they do not own, and never invent an email. No verified email = HOLD (do not send, do not pitch by WhatsApp — WhatsApp outreach is suspended, email only).
- Record source of each email (Facebook / Google search / directory / tool).

## Step 4 — Pitch file (no-website style)
- File per 100 batch: `workspace/user/files/Ghana_Kenya_No_Website_Pitch_100.txt` (then _Batch2, _Batch3…)
- Subject: CAPS, problem + fix, NO company name in subject. E.g. "YOUR BUSINESS DOES NOT EXIST ON GOOGLE — I CAN FIX THAT" / "NO WEBSITE, NO ENQUIRIES — I BUILD WEBSITES FOR BUSINESSES LIKE YOURS".
- Body style (hooky/friendly, same as UK):
  - "Hi [Full Company Name] team, good afternoon."
  - One line: "My name is Obi Chinonso, I run Nosyra Digital, a digital studio."
  - Problem in one line: you have no website, so when someone searches for [their service] in [city], they find your competitors and not you.
  - What it costs them: enquiries going to firms with a site.
  - An inch of the solution: "The fix is simple: I would build you a clean, fast website with your services, photos and a WhatsApp enquiry button, so people searching in [city] can find you and reach you. That is the first thing I would do for you."
  - Only: "Want me to send you a preview in your brand colours?"
  - Sign-off: "Obi Chinonso / Nosyra Digital"
- NO price, NO call invitation, NO Lagos/location, NO package name, NO "Have a look".
- Previews on hold — offer to build a preview, do NOT claim one is built (only KENTALL preview exists).
- Quote AFTER the preview, in client currency: Ghana Launch GHS 4,500 / Growth GHS 7,000; Kenya Launch KES 65,000 / Growth KES 95,000. Never in the first email.

## Step 5 — Sending (same rules as UK)
- Email only. WhatsApp account suspended Dec 3, 2026 — email only until user says WhatsApp is back.
- Outreach accounts ONLY: nosyradigital@gmail.com (0fdb7de8b7b5437284da870a4c95a64d), nosyradigital90@gmail.com (9d6ac6c1db844643951666c60d8b5531), info.nosyradigital@gmail.com (aec316db56014649b1074cca202a757b). 100/day each. africanwealthclub@gmail.com is NOT for outreach.
- Preapproval rule (PERMANENT): preapprove ALL recipients in a batch AT ONCE in the SAME turn as sending (permissions.preapprove, connector gmail, method users.messages.send, binding {"recipients": ["<each email>"]}, max 8 actions per call) — never one card per email, never preapprove in one turn and send in a later turn.
- Send with: /opt/hatch/bin/hatch_gws_cli gmail +send --account <id> --to <email> --subject '<subject>' --body '<body>'
- Verify after: gmail +triage --account <id> --query 'in:sent after:2026/12/03' --max 100 --format json, count subjects.
- Bounces / replies: add bounced addresses to the do-not-send list, never re-pitch a "No, thanks" (Homewise Engineering rule). Morning reply check runs daily 08:00 WAT.

## Step 6 — Track it
- Keep a log per batch: scraped / no-website / kept after budget filter / email found / sent / bounced / replied.
- If a niche returns <10% email-found, drop it and move to the next niche — do not burn days on leads with no reachable email.
- If replies say "we can't afford a website" twice in one batch, that niche is a budget problem — report it to the user and move on, do not keep pitching it.
