# T-P1-07 — Contact measurement spec (Wotoyi, Senegal edition, Dakar)

**Author**: [PM] `product-manager` · **Date**: 2026-12-17 (task stalled since 2026-11-16, resumed by the coach) · **Status**: draft for CEO review. Gates run 2026-12-17: security-auditor PASS WITH FIXES (F1–F10 applied), legal-compliance PASS WITH FIXES on section 6 (fixes 1–10 applied; lawyer points 👤 open), qa-engineer PASS WITH FIXES (fixed by coach) · **Feeds**: north-star NS and K3 in `DECISIONS.md` (2026-11-16 entries, section 5 and section 8 KPI table); build task T-P1-14.
Legend: ✅ verified · ⏸ not verified · ⚠ assumption · 👤 owner/human decision.
**Code caveat**: every statement about current code was **read in 1.x (plugin `automotive-marketplace-core` 0.4.0, `AMC_DB_VERSION` 5, main file line 18-19), 2.4 unverified ⏸**. Production is Wotoyi 2.4.0-sn (zips only, not in this repo). The build task must first diff 2.4 against the file:line references below.
Paths below are relative to `central/plugins/automotive-marketplace-core/` unless stated.

## 1. Goal and what exists today

NS = qualified buyer contacts per week, target >= 30 by 2027-02-28 ⚠ (hypothesis, recalibrate 4 weeks after R1; `DECISIONS.md` KPI table). Until this spec is built, NS and K3 stay "not measured" and no estimate is published (`DECISIONS.md`, 2026-11-16, section 5 rule).

Reuse map (read in 1.x, 2.4 unverified ⏸):

| Need | What exists | Where | Reuse decision |
|---|---|---|---|
| WhatsApp link | `https://wa.me/<digits>?text=...` built by `amc_whatsapp_url()` | `includes/template-functions.php:155-163` | Keep link and href unchanged; add tracking attribute only |
| WhatsApp button on listing page | Anchor, opens new tab, `nofollow` | `templates/vehicle.php:31-37` (URL build), `:142` (button) | Instrument |
| Phone button on listing page | `tel:` link of `$dealer->phone` | `templates/vehicle.php:144-146` | Instrument |
| Dealer page buttons | Same two links | `templates/dealer.php:21-24`, `:63`, `:66` | Instrument (listing = none) |
| Buttons shown only if dealer exists and listing available | `$dealer && $available` | `templates/vehicle.php:139` | Event fires only where the button is shown |
| Contact form ("Message the dealer") | Nonce, honeypot `website`, min 3 s (`amc_ts`, **client-controlled**, `:53`), rate limit 6/h, consent required, stored then sent to dealer CRM by signed webhook or by email | `includes/class-marketplace-leads.php:45-78` (handler), `:85-124` (`create`), `templates/parts/lead-form.php:30,34` | Record event inside/after `create()`; reuse its bot checks |
| Lead storage | Table `amc_marketplace_leads` (buyer name, phone, email, message), **180-day purge** | `includes/class-database.php:500-514`; `includes/class-marketplace-leads.php:20,27,187-192` | Event stores `lead_id` only, never a copy |
| Rate limiter | Fixed window, transient (read then write, **not atomic**), keyed on `REMOTE_ADDR` only | `includes/class-rate-limiter.php:23-31,38-41` | Reuse `allow()` only after proxy topology check and an atomic counter (section 5) |
| IP hashing | `hash_hmac('sha256', REMOTE_ADDR, wp_salt('auth'))`; forwarded headers not trusted; filter `amc_client_ip` | `includes/class-rate-limiter.php:38-46` | Pattern reused with **new dedicated keys**; `wp_salt('auth')` must not be reused (section 5) |
| Site contact form (not a buyer contact) | `amc_inquiries`, stores `ip_hash`, purged after 1 year | `includes/class-inquiries.php:60,108`; `includes/class-privacy.php:108-114`; `docs/02-database.md:47-48` | **Excluded** from NS (it is a message to Wotoyi, type `contact`/`dealer_interest`) |
| Daily cron | `Subscriptions::CRON` (`amc_daily`) | `includes/class-subscriptions.php:19` | Hook purge + weekly rollup |
| Privacy export/erase | By e-mail on inquiries and leads (`Privacy::erase`) | `includes/class-privacy.php:44-50,91,96-97` | Extend `erase` and the leads `purge()` (`class-marketplace-leads.php:187`) to delete the linked events; add tests |
| Dealer identity in portal | `Memberships::current_dealer()` | `includes/class-memberships.php:55` | Only source of `dealer_id` for dealer views |
| Migrations | Numbered, never edit a shipped one | `includes/class-database.php:6,35-37`; last = `migration_5` at `:522` | New `migration_6` (T-P1-14) |
| Name collision | Platform report column `whatsapp` counts **inbound WhatsApp assistant messages** | `includes/class-reports.php:17,36` | Do not reuse the word; name ours `whatsapp_clicks` |
| Click/visit tracking | **None found** (no event table, no JS tracking; `assets/js/` = assistant, catalog, gallery, portal only) | grep 2026-12-17, 1.x | Everything is new |

## 2. Definitions

- **Contact event**: one buyer action on a Wotoyi page: `whatsapp_click`, `phone_click`, or `form_submit` (only when the lead was stored, i.e. `create()` returned an id).
- **Intent, not outcome**: a click opens WhatsApp or the dialer; we cannot know the message was sent or the call answered (wa.me and `tel:` are outside our page). Reports label the metric "contact attempts (clicks) + forms", never "conversations" ✅ by construction.
- **Visitor key**: a keyed hash (section 6), not a person. Same person on two devices/networks counts twice ⚠ accepted.
- **Qualified contact** = a contact event that passes ALL rules:
  1. Listing page event: listing status is `active` or `reserved` at event time (same rule as the form handler, `class-marketplace-leads.php:57`); dealer page event (no listing): dealer is Active.
  2. Not classified bot (section 4).
  3. Not classified team (section 5).
  4. Event is accepted by the endpoint (valid token bound to listing + dealer + client label, within rate limit and within the caps of section 5); events over a cap are stored `suspect`, never qualified.
  5. **Not a duplicate**: no earlier *qualified* event exists for the same visitor key + same listing within the previous 24 h (rolling window opened by the last qualified event; duplicates do not extend it). The window is across event types: a WhatsApp click then a phone click then a form within 24 h = 1 qualified contact (matches `DECISIONS.md` NS definition: "deduplicated per visitor and per listing over 24 h").
  6. For `form_submit`: the lead passed the existing checks (nonce, honeypot, consent, name + phone or e-mail, rate limit) **and** a signed, server-verified render timestamp (replaces the client-set `amc_ts`), plus the same caps as clicks.
- Dealer-page events (no listing, `vehicle_id = 0`): deduplicated per visitor + dealer; counted in the dealer total and NS, **not** in the per-listing table or K3.
- Non-qualified events are **kept with a reason** (`bot`, `team`, `duplicate`, `suspect`; token-invalid requests are not rows, see AC-11) so the numbers reconcile: raw = qualified + excluded.
- **Week**: Monday 00:00 to Sunday 23:59:59 UTC. Dakar is UTC+0 with no daylight saving ⚠ (verify), so UTC = local time and no conversion is needed.
- **K3 (liquidity)**: listings with >= 1 qualified contact in the last 14 days / active listings. Computed from raw events (needs 14 days, so weekly rows alone are not enough).

## 3. User stories

| ID | Story | Maps to |
|---|---|---|
| US-1 | As a **buyer**, I want WhatsApp, call and message buttons to keep working exactly as today, so that measurement never slows or blocks my contact. | NS |
| US-2 | As a **platform manager**, I want each qualified contact counted once per buyer and listing per 24 h, excluding robots and our team, so that NS is a number I can trust. | NS, K3 |
| US-3 | As a **platform manager**, I want a weekly table per dealer and per listing, with raw, excluded and qualified counts, so that I can show the dealers and the CEO real results. | NS, K3, K1 |
| US-4 | As a **dealer owner**, I want to see only my own weekly contacts per listing, so that I know which listings generate interest. | K2, K3 |
| US-5 | As a **team member** (Wotoyi staff, dealer staff), I want my test clicks excluded without special effort, so that I cannot inflate NS by accident. | NS |
| US-6 | As an **admin/owner**, I want the system to store the minimum personal data and delete it fast, so that we can defend it to `legal-compliance` and the data-protection authority. | R6, Q4 gate |
| US-7 | As the **CEO**, I want an export of the weekly table (CSV) so that the Monday review (`DECISIONS.md` cadence) uses one source. | NS review |

## 4. Acceptance criteria (Given / When / Then)

**Capture**
- AC-1 *(US-1)* Given a visitor on a listing page with an available listing, When they tap the WhatsApp button, Then WhatsApp opens exactly as before (same `href`, new tab) and one `whatsapp_click` is sent to Wotoyi in the background; if the call fails or is blocked, nothing is shown to the buyer.
- AC-2 *(US-1)* Given the same page, When they tap the call button, Then the dialer opens (`tel:`) and one `phone_click` is sent. Given JavaScript is disabled, Then both links still work and no event is recorded (accepted undercount ⚠, measure the share later ⏸).
- AC-3 *(US-1)* Given a buyer submits "Message the dealer" and `create()` returns a lead id, When the lead is stored, Then one `form_submit` event is recorded with `lead_id`; Given the honeypot is filled or `elapsed < 3 s` (`class-marketplace-leads.php:53-56`), Then **no lead and no event** exist. Given the signed timestamp is missing, forged or < 3 s old, Then no event is qualified (the existing `amc_ts` check at `:53` can be forged by any script, flagged for `wp-plugin-engineer`).
- AC-4 Given a buyer opens a dealer page (no listing), When they tap WhatsApp or call, Then the event has `vehicle_id = 0` and follows the same rules.
- AC-5 Given a hidden or sold listing page, When any button is not rendered (`vehicle.php:139`), Then no event can be created for it; a forged request for it is rejected and never qualified.
- AC-6 Given a click event arrives, When the server answers, Then the response is empty (204) and never says whether the event was qualified, duplicate or bot.

**Deduplication (24 h)**
- AC-7 Given visitor V qualified on listing L at 10:00, When V clicks phone at 18:00 the same day, Then the second event is stored with reason `duplicate` and qualified = 0.
- AC-8 Given the same V and L, When V clicks at 10:00 + 24 h + 1 min, Then it is qualified again.
- AC-9 Given V qualified on listing L1, When V clicks on listing L2 of the same dealer within 24 h, Then L2 is qualified (dedup is per listing).
- AC-10 Given two different visitors on L, Then both are qualified. Given two people share one IP and same browser family, Then they merge into one (known limit ⚠, mobile carrier address sharing in Senegal ⏸ unmeasured).

**Bot and team exclusion**
- AC-11 Given a request whose user-agent matches the bot list (setting, editable without code), or with no user-agent, or sent < 2 s after page render ⚠ (threshold to calibrate), When it arrives, Then it is stored as `bot`, never qualified. Given an invalid, expired, mismatched or over-used token (compare with `hash_equals`), Then **no row** is written: only a capped aggregate counter increases (AC-26).
- AC-12 Given a visitor key exceeds the endpoint limit (proposal 30 events/hour ⚠), When more events arrive, Then they return 204 and are not stored. Given one token is used more than N times ⚠, Then further hits are not stored. Given one listing exceeds X, or one dealer exceeds Y, qualified events in an hour ⚠ (values from first real traffic), Then the surplus is stored `suspect`, and an admin alert fires on any spike.
- AC-13 Given the visitor is logged in with a Wotoyi staff role, dealer owner or dealer team role, When they click, Then the event is stored with reason `team`.
- AC-14 Given a logged-in staff or dealer-staff user, When they open any listing or dealer page, Then a signed HttpOnly "team" cookie is set (strictly operational, no tracking, no other use; expires with the key version, max 30 days), and later clicks with that cookie are `team`. No IP-based team list (a shared carrier address would exclude real buyers). If product later insists on a hash list: max 30 days, tied to key version, with a warning about carrier-IP collisions, and no personal names in labels.
- AC-15 Given exclusions change later (new bot pattern), Then past weeks are **not** silently rewritten; a recompute is an explicit admin action, logged in `amc_audit_log` (`docs/02-database.md:51`). Also audited: bot-pattern edits, team-list/cookie rule changes, retention settings, CSV exports, dealer-view access. Never put `visitor_hash` in an audit context. Admin actions need a capability check and nonce, and are capped.

**Weekly table**
- AC-16 *(US-3)* Given a closed week, When a platform manager opens Contacts, Then each row shows per dealer and per listing: `whatsapp_clicks`, `phone_clicks`, `form_submits`, `qualified_total`, `excluded_bot`, `excluded_team`, `excluded_duplicate`, `excluded_suspect`, and the check `raw = qualified + excluded` holds for every row.
- AC-17 *(US-3)* Given the current week, Then it is labeled "in progress" and recomputed at most hourly ⚠.
- AC-18 *(US-4)* Given a dealer owner is logged in, Then `dealer_id` comes from the session (`Memberships::current_dealer()`, `class-memberships.php:55`), never from a request parameter; a test proves dealer A cannot read dealer B (any id in URL, POST or export returns 403).
- AC-19 Given no contact in a week, Then listings with 0 are still listed (needed for K3), not missing.
- AC-20 *(US-7)* Given a manager exports, Then the CSV contains the same aggregates and **no visitor hash and no lead content**, with cells starting `=`, `+`, `-`, `@` neutralized (CSV formula injection).
- AC-21 *(UI)* Given a phone screen (narrow width), Then the table scrolls inside its container or collapses to cards, with no horizontal page scroll; given a language switch, Then labels render in FR (default), EN and Wolof (Wolof at level N1 until native review 👤, `DECISIONS.md` 2026-11-16, section 5). FR labels: "Contacts qualifiés", "Clics WhatsApp", "Clics téléphone", "Formulaires", "Annonces sans contact". No Arabic, no RTL (owner decision 2026-12-04). Dark mode follows the design tokens when R2 ships ⏸.

**Privacy**
- AC-22 *(US-6)* Given any event row, Then it contains no raw IP, no buyer phone number, no buyer name or e-mail, no message text, no full user-agent string.
- AC-23 Given an event is older than 48 h, Then its `visitor_hash` is NULL (purge job runs **hourly**; queries ignore any hash older than 24 h even if not yet purged), and given it is older than the retention period, Then the row is deleted. Given the oldest non-NULL hash is > 72 h, or a purge job fails, Then an admin alert fires.
- AC-24 Given a buyer asks to erase a lead (`class-privacy.php:96-97`), Then the linked events are deleted (extended `Privacy::erase`, `class-privacy.php:91`), and the leads `purge()` (`:187`) deletes events first, so `lead_id` is never left dangling; both are tested.
- AC-25 Given the feature uses no third-party script and its only cookie is the staff team cookie (never set for buyers), Then no consent banner is created by this feature; `legal-compliance` confirms ⏸ 👤.
- AC-26 Given token-invalid requests or per-day row cap reached (hard cap ⚠), Then only an aggregate counter (per day, capped) increases, no rows grow, and an alert fires.
- AC-27 Given `visitor_hash` collection is behind a feature flag, When the flag is off (default), Then the system runs in **no-hash mode** (dedup per listing only, section 6) and stores no visitor-derived value. The flag is turned on only after D7 is closed and the CDP declaration is filed and receipted 👤. No-hash mode may ship earlier.
- AC-27b Given no-hash mode (flag off), When a valid-token click or form event arrives, Then it is qualified only while the listing (or dealer page) is under its per-listing cap of qualified events per rolling 24 h (admin setting, initial value 👤 CEO, ⚠ not calibrated) and under the hourly caps of AC-11/AC-12; above the cap it is stored as `suspect`. Without a visitor key two buyers cannot be told apart, so this count is an approximation ⚠. AC-7..AC-10 (per-visitor dedup) apply only when the flag is on; AC-11..AC-15 apply in both modes. Weekly reports in no-hash mode carry the label "dédup. par annonce", and weeks from the two modes are never compared without that note.
- AC-28 Given a buyer sees the buttons, Then a short notice near the buttons or in the footer (FR, EN, Wolof; Wolof text at N2 before publication 👤) says what is measured, why, for how long, and how to object. Required content of the notice (art. 58) ⏸ legal. Rights note: after the hash is purged the system cannot re-identify the person, so access/erasure requests on the hash cannot be honored; objection route (art. 68) 👤.

## 5. Capture design (for T-P1-14, not code)

- Client: a small script marks the two button types with `data-amc-contact="whatsapp|phone"` plus listing and dealer ids; on click it sends a POST by `navigator.sendBeacon` (survives navigation and new tab) to a first-party endpoint. Ad blockers or no-JS lose events ⏸ (undercount, measured by comparing with forms).
- Token: the page render embeds an HMAC token over `(dealer_id, vehicle_id, issued_at, coarse client label)`; expiry 6 h ⚠, compared with `hash_equals`. A per-token server-side hit cap and the per-listing / per-dealer hourly qualified caps (AC-12) limit replay; surplus is `suspect`. Reconcile clicks against form leads weekly and **before the go/no-go**; admin spike alert. Token stops casual scripts, not a determined human.
- Keys: two separate secrets (visitor hash, page token), defined as `wp-config.php` constants or environment variables, never in `wp_options`, tables or audit context, never logged. **Do not reuse `wp_salt('auth')`** (as `Rate_Limiter::ip_hash` does, `class-rate-limiter.php:44-46`). Rotation keeps one previous version valid (grace); key version is stored with the team cookie.
- Form: recorded server side next to `create()` (`class-marketplace-leads.php:85-124`), no JS needed, but with the signed server timestamp and the caps above (the current client-set `amc_ts` is bypassable).
- Rate limiting: `Rate_Limiter` trusts `REMOTE_ADDR` only (`:38-41`); behind a proxy/CDN every buyer may look like one address, so verify the production topology ⏸ and test. Its transient read-then-write is not atomic (`:25-29`), so use an object-cache atomic increment or a counter table. Cheap checks (token, body size) run before the limiter and before any database write.
- Server resolves user, bot, team, rate limit, dedup; the client sends only type + ids + token.
- Dedup lookup is by (`visitor_hash`, `vehicle_id` or dealer, last 24 h, qualified = 1), indexed.
- Security review items for T-P1-14: no injection (prepared statements), ids validated against real listings, no CORS, endpoint cannot be used to enumerate listings, POST body size cap, no reflection of input, nonce not needed (public) but token + rate limit required, tests for AC-7 to AC-15 and AC-26, replay and cap tests.

## 6. Data collected (for `legal-compliance` validation 👤)

New table `amc_contact_events` (`migration_6`, prefix per `docs/02-database.md:3`):

| Field | Content | Why | Retention | Personal data? |
|---|---|---|---|---|
| `id` | Auto id | Row key | With row | No |
| `occurred_at` | UTC datetime | Week assignment, 24 h dedup, 14-day K3 | With row | No on its own |
| `event_type` | whatsapp_click / phone_click / form_submit | NS split by channel | With row | No |
| `dealer_id` | Dealer being contacted | Weekly table per dealer | With row | No (business) |
| `vehicle_id` | Listing, 0 on dealer page | Weekly table per listing, K3 | With row | No |
| `page_lang` | fr / en / wo | Which language converts (K8 context) | With row | No |
| `visitor_hash` | HMAC-SHA256 of (IP + browser-family label), keyed with a **dedicated secret**, truncated to 16 bytes ⚠ | Only for 24 h dedup and bot rate limit | **48 h** ⚠👤 then set to NULL (hourly purge). Rationale: the dedup window is 24 h, 48 h only adds margin for purge delay; engineering suggests 26 h, legal decides | **Yes, pseudonymized** (derived from IP; re-identifiable only by whoever holds the key, so still personal data while present). Key outside the table, rotated every 90 days ⚠ |
| `exclusion` | none / bot / team / duplicate / suspect (token-invalid requests are never rows, AC-11/AC-26) | Reconcile raw vs qualified, audit | With row | No |
| `qualified` | 0 / 1 | Weekly sums | With row | No |
| `lead_id` | Id of the stored form lead, else NULL | Link to the form record without copying it | Row deleted **before or with** its lead (erase or 180-day purge, `class-marketplace-leads.php:20`) | **Yes for `form_submit` rows**: the id points to a buyer record, so these rows are personal data until deleted |
| `ua_class` | Coarse class only (mobile/desktop/bot-name-matched/none), not the string | Bot rule debugging | With row | No (coarse) |
| Rejected-request counters (token-invalid, over cap) | Per-day aggregate counter of rejected requests (no row per request) | Detect abuse without growing the table | 30 days ⚠ | No |
| Rate-limit counter | Same keyed hash as `visitor_hash` (new key, not `wp_salt('auth')`), as a transient/object-cache key | Throttle abuse | TTL = window (<= 1 h), purpose = bot filtering | Yes, pseudonymized, short-lived |
| Team cookie | Signed value + key version, HttpOnly, set only for logged-in staff and dealer staff | Exclude our own tests from NS | <= 30 days, ⚠👤 purpose: operational exclusion; legal basis to be set by legal | Yes (staff device identifier) |
| Team-device list (only if product keeps it) | Hash + label (no personal names) + expiry | Same | <= 30 days, tied to key version ⚠👤 | Yes |
| Server/hosting logs | Web server access logs (raw IP, user-agent, URL) written by the host, outside this feature | Operations, security | ⏸👤 retention to obtain from the host | Yes (raw IP) |

Purposes (all three, nothing else): 24 h deduplication, bot filtering, contact statistics. The legal draft section 4.2 must be updated by `legal-compliance` to match (mention only). Raw event retention: **30-45 days** suggested ⚠ (covers the 14-day K3 window and recomputation; first draft said 90, legal decides 👤). After the hash is purged, `click` rows hold no buyer-derived identifier; `form_submit` rows keep `lead_id` and stay personal data. Hosting country of the events database ⏸ (transfers, legal draft L-03).
Weekly table `amc_contact_weekly`: `week_start, dealer_id, vehicle_id, whatsapp_clicks, phone_clicks, form_submits, qualified_total, excluded_bot, excluded_team, excluded_duplicate, excluded_suspect, computed_at`. Aggregates only, **not personal data** ⏸ (legal to confirm), kept as long as the dealer account (trend, K1-K3 history).

**Deliberately NOT stored**: raw IP; buyer phone number (a click never gives it, and we never read it); the pre-filled WhatsApp text; referrer URL; full user-agent; any buyer cookie, local storage or device fingerprint (the only cookie is the staff team cookie); precise geolocation. Dealer phone/WhatsApp numbers stay in the dealers table (public by design, `docs/02-database.md:14`); for sole traders they may be personal data 👤.
Open for legal 👤: (a) is a 48 h pseudonymous hash derived from IP acceptable without prior consent or declaration, and what notice text is needed in the privacy policy (draft in `docs/legal/`, `class-privacy.php:115`); (b) must the data-protection authority (CDP) be notified (D7); (c) is 30-45 day raw retention acceptable. **Launch gate**: `visitor_hash` collection stays off (AC-27) until D7 is closed and the CDP declaration is filed and receipted 👤. No-hash mode = dedup by listing only with a 24 h per-listing cap (less accurate) ⚠, and may ship earlier.

## 7. MVP cut and priorities

| Ships now (T-P1-14, before R1) | Later |
|---|---|
| 3 event types, qualified rule, 24 h dedup, bot/team/invalid exclusions, raw + weekly tables, per-dealer and per-listing weekly view for platform managers, CSV, purge jobs, tests, security review | Dealer-facing view (US-4) can ship with R1 if time, else R2; click-to-contact funnel (views to clicks) needs listing-view counting (new privacy impact, not in scope); reconcile clicks vs dealer CRM lead status (`adc_leads.source = marketplace`, `docs/02-database.md:85`); alerting when a dealer gets 0 contacts |

## 8. Open questions and decisions

1. 👤 **Legal** (section 6 a, b, c): hashed IP acceptability, notice text, CDP formality, retention 30-45 days, 48 h vs 26 h hash retention.
2. 👤 Owner/CEO: is "click" acceptable as a "qualified contact" for NS (intent, not confirmed conversation)? Alternative adds dealer confirmation ("did you receive this contact?") later.
3. 👤 Dedup across event types (this spec) vs per type: confirm the NS definition reading.
4. ⚠ Thresholds to calibrate with real traffic: 2 s anti-bot delay, 30 events/hour, 6 h token age, hash retention (26 h vs 48 h), key rotation 90 days, per-token and per-listing/dealer hourly caps, daily row cap.
5. ⏸ Does 2.4.0-sn still match the 1.x lines cited (listing templates, `marketplace_leads`, rate limiter)? `wp-plugin-engineer` to diff the 2.4 zip before build.
6. ⏸ Mobile carrier address sharing (shared IPs) in Dakar: dedup may merge distinct buyers; measure after launch.
7. ⏸ Share of visitors with JavaScript blocked: unknown, affects undercount.
8. 👤 Who is "team": confirm dealer staff are excluded (this spec: yes, by login role and marked devices). A dealer's own staff browsing without logging in cannot be excluded (undercount of exclusion accepted).
9. 👤 `DECISIONS.md` (2026-12-04) still asks whether R1 stays at the 2027-01-12 train date; T-P1-14 must be delivered before the R1 go/no-go, because NS cannot be reported without it.

**Next step**: CEO review, then `legal-compliance` on section 6, then `software-architect` ADR (table design) and `wp-plugin-engineer` build (T-P1-14), `security-auditor` and `qa-engineer` gates.
