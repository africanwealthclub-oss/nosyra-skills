# UK300 Engineering Outreach — Workflow (saved 3 Dec 2026)

## Niche (chosen from research)
UK structural / civil / M&E engineering consultancies — smaller regional firms.
- Engineering keep rate ~40% (first 100: 43 keeps / 100 audited, 38 sendable)
- Construction second, insulation worst (3 keeps / 40) — DO NOT use insulation.

## Research — always in batches
- Batch = 100 leads, in 10 groups of 10, each group different cities/search terms.
- Instant Data Scraper workflow: Google Maps search, scroll list to bottom first, scrape, export CSV (name, rating, reviews, category, address, website, Maps URL). Enrich emails via LocalProspects / Scrap.io — Maps has no email field.
- Fresh research from scratch, name/phone/address only. Do NOT use workbook claims.
- Subagents audit text-fetch + curl only (no live browser). Parent live-verifies keeps in the user's Chrome with exact page/section before sending.
- No repeats from any earlier batch. Go beyond the top 10 — smaller regional firms.

## Audit rules (keep / skip / hold)
- KEEP only with a serious, verifiable problem — ideally 3+ problems.
  Serious = site down/parked, placeholder/lorem/fake/hacked content live, no prices/listings where they should be, no way to contact/enquire, broken contact details, conflicting phones/emails/addresses, dead links/404s, stale footer, no named projects/case studies, no enquiry form.
- SKIP if no serious problem — do NOT invent one. 'No blog' alone is NOT serious.
- Projects do NOT need prices.
- Always check the Contact page for emails before marking "no email found".
- Wait 5–10 seconds after load before judging — never judge from the loading state.
- Check detailed project/listing pages, not just homepages. Open EVERY header/nav tab.
- Unverified = "not verified", never guessed. Do NOT pitch "site down" from a failed fetch / bot-block — hold for live-browser check.
- DO NOT pitch no-website leads at all.

## Pitch file
- File: workspace/user/files/UK300_Engineering_Pitch_100.txt (per 100 batch)
- Style: "Hi [Full Company Name] team, good afternoon." + one line "My name is Obi Chinonso, I run Nosyra Digital, a digital studio."
- CAPS subject, NO company name in subject, problem + fix only.
- Hooky/friendly: problem in one line, what it costs them, an inch of the solution ("The fix is simple: I … That is the first thing I would do for you."), then only "Want me to send you a preview in your brand colours?"
- NO price, NO call invitation, NO Lagos/location, NO Launch package, NO "Have a look".
- Sign-off: "Obi Chinonso / Nosyra Digital"
- Email only, no WhatsApp (WhatsApp account suspended 3 Dec 2026).
- Previews on hold — offer to build a preview, do NOT claim one is built (only KENTALL preview exists).
- UK Growth quote £3,160 — quoted AFTER the preview, never in the first email.

## Sending — Gmail, nosyradigital@gmail.com
- Account: nosyradigital@gmail.com (account_id 0fdb7de8b7b5437284da870a4c95a64d). Also linked: africanwealthclub@gmail.com.
- Gmail limit: 500 emails/day. Target: 100 emails/day.
- To send 100/day, audit ~330 leads/day (sendable rate ~30/100 audited).
- **One approval click, not one per email:** before sending a batch, call permissions.preapprove with connector gmail, method users.messages.send, binding {"recipients": ["<each email>"]} — up to 8 actions per call, so 5 calls for 40 emails. Those pre-approvals run without a card. Do NOT run a send script without pre-approving first — each +send otherwise pops an approval card and stalls.
- Send with: /opt/hatch/bin/hatch_gws_cli gmail +send --account <id> --to <email> --subject '<subject>' --body '<body>'
- Verify after: gmail +triage --account <id> --query 'in:sent after:2026/12/03' --max 100 --format json, count subjects.
- Scheduling: add --schedule YYYY-MM-DDTHH:MM and --schedule-title to +send to schedule in Gmail. Spread sends through UK working hours 9am–5pm, not all in a few minutes, to avoid spam flags.
- Drafts created by mistake are duplicates — trash them so nothing is double-sent.

## Results so far (3 Dec 2026)
- Today sent: 151 total — 25 Ghana (morning), 27 UK first-50+100, 38 UK300 first-100, 29 UK300 second-100, 32 UK300 third-100.
- UK300 first 100: 43 keeps, 38 sendable, 4 no email (SAP Structural, GCP Associates, CADMAX, Morgan Associates Dundee), 1 dropped — Barton Civil Engineers, in liquidation Dec 2025.
- UK300 second 100: 44 keeps, 29 sendable, all sent from nosyradigital90@gmail.com.
- UK300 third 100: 45 keeps, 32 sendable, all sent split across 3 Nosyra accounts.
- Batches 1–30 done (300 total). UK500 engineering batches 31–40 done (100 audited, 52 keep, 43 sendable, not yet sent). New niches (10 niches x 10, 20 UK regions): 100 audited, 54 keep, 39 sendable, not yet sent.
- Pitch files: workspace/user/files/UK300_Engineering_Pitch_100.txt (38 sent), workspace/user/files/UK300_Engineering_Pitch_100_Batch2.txt (29 sent), workspace/user/files/UK300_Engineering_Pitch_100_Batch3.txt (32 sent)
- Audit files: workspace/user/files/uk300-engineering-batch01.txt … batch30.txt, uk500-engineering-batch31.txt … batch40.txt, uk500-niche-*.txt
- Missing-email results: workspace/user/files/uk300-missing-emails.txt
- Sending accounts (OUTREACH ONLY): nosyradigital@gmail.com (0fdb7de8b7b5437284da870a4c95a64d), nosyradigital90@gmail.com (9d6ac6c1db844643951666c60d8b5531), info.nosyradigital@gmail.com (aec316db56014649b1074cca202a757b). africanwealthclub@gmail.com is NOT for outreach — never send from it.
- Target: 500-1000 emails/day, 100/day per account, split across all outreach accounts. User goal: close a deal before year end.
- Preapproval rule (PERMANENT, user instruction Dec 3, 2026): preapprove ALL recipients in a batch AT ONCE in the SAME turn as sending (permissions.preapprove, gmail users.messages.send, up to 8 actions per call) — never one card per email, never preapprove in one turn and send in a later turn, or cards pop one by one. Do this automatically for every batch, without asking the user again.
- Audit-check rule (PERMANENT, user instruction Dec 3, 2026): live-browser verification / audit re-checks are also pre-approved in advance — do the live checks automatically for every keep before sending, without asking the user for approval per check.
- NOTE: the system does not allow a truly permanent pre-approval — each pre-approval covers one send to one recipient and expires when the task/turn ends. The permanent part is the WORKFLOW RULE above: Muse must re-issue the full-batch pre-approval automatically, at once, in the same turn as every send, forever.

## User rules (standing)
- User sends outreach manually was the old rule — superseded 3 Dec 2026 for UK batches: Muse may send via nosyradigital@gmail.com when the user authorises it.
- No Nigeria outreach — user says clients rarely pay / haggle for cheap labour. High-paying clients only.
- No price in outreach, quote later in client's currency.
- No call invitations in outreach (a prospect ASKING for a call is different — accept it).
