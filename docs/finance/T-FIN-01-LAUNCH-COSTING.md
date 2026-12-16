# T-FIN-01 — Wotoyi launch costing (input to D3 and D12)

Author: finance-analyst · Date: 2026-12-16 · Currency: EUR and FCFA (XOF). Status: draft, awaiting CEO validation. Not legal or financial advice; a lawyer and an accountant are needed for the items marked 👤.

## 1. Summary (6 lines)

1. Monthly run cost after launch, cheap shared host (Option A), including human services as ⚠ placeholders: **Lean €35.06 / 22,997 FCFA · Base €129.17 / 84,730 FCFA · Growth €320.81 / 210,437 FCFA**.
2. Vendor-only part (domain, hosting, email, APIs; the part that is priced from official pages): Lean €4.57 · Base €68.19 · Growth €229.34 per month. The rest is the Wolof reviewer, which no vendor page can price (FR/EN proofreading is in-house, ⚠ assumed €0 cash).
3. One-time, all scenarios: €990.99 / 650,000 FCFA, ⚠ placeholders (legal opinion 450,000 + initial Wolof review 200,000). No quote exists yet: 👤 owner to get 2 quotes each.
4. Cash due on day 1 for Option A is larger than the accrual suggests: the cheap promo needs a 48-month prepayment (USD 191.52 = €178.09). Vendor cash in quarter 1 (A, includes the full-year .com and .sn fees paid up front): Lean €188 · Base €400 · Growth €1,050 (without those annual fees: €178 · €362 · €1,013).
5. The biggest single swing is the AI model: the code default `claude-opus-5-5` costs 40x more per request than `claude-haiku-5-5` (USD 0.022 vs 0.00055 per request, ⚠ token assumption). ⚠ The default was read in the repo code (1.x, `class-settings.php:35`); the delivered 2.4.0-sn zips are not in the repo (AUT-01), so the live default is ⏸ unverified.
6. The proposed D3 cap of €100 does not cover Option A day-1 cash (€188) nor any human service; see section 7.

## 2. Method and conversions

- XOF per EUR = 655.957 (fixed peg, ✅ fact). FCFA = EUR × 655.957.
- USD to EUR: 1 EUR = 1.0754 USD, ECB reference rate of 2026-12-14 (ECB page, stored copy) — ⚠ it moves daily; every USD figure is converted at this rate. Prices are shown in the vendor currency as found.
- "Accessed 2026-12-16": all pages were read through web fetch on that date. Some pages were served from a stored copy; the retrieval date shown by the tool is given in the Notes column when it differs.
- Quarter = 3 months after launch; annual = 12 months. Hosting is shown on an accrual basis (promo price per month); cash timing is in section 1 line 4 and section 4.
- Computed with Python (`calc.py` in the session scratchpad); sums double-checked by running both the vendor-only and the total versions.

## 3. Line items

Legend: ✅ read on the vendor's official page · ⚠ assumption (reasoning given) · ⏸ unknown, not priced · 👤 owner decision or quotes. Type: 1x = one-time, M = monthly, Y = yearly.

| # | Item | Vendor / option | Unit price | Source | Date | Status | Type |
|---|---|---|---|---|---|---|---|
| 1 | wotoyi.com domain | Porkbun | USD 11.08/yr, same at renewal (€10.30; 6,758 FCFA) | [porkbun.com/about/domain-cost-calculator](https://porkbun.com/about/domain-cost-calculator) (page retrieved 2026-10-26) | 2026-12-16 | ✅ | Y |
| 2 | .com alternative | Namecheap | USD 11.38 first year (sale, "instead of 15.98"), renewal USD 19.98 | [namecheap.com/domains-pricing-renew](https://www.namecheap.com/domains-pricing-renew/) | 2026-12-16 | ✅ (alt, not in totals) | Y |
| 3 | .sn domain (optional, Base and Growth) | OVHcloud (Senegal page) | 17,700 FCFA year 1 (€26.98), 20,144.26 FCFA renewal, VAT included | [ovhcloud.com/fr-sn/domains/tld/sn](https://www.ovhcloud.com/fr-sn/domains/tld/sn/) | 2026-12-16 | ✅ | Y |
| 4 | Host A: central + staging + dealer sites (Lean, Base) | Hostinger "Unlimited" shared | USD 3.99/mo promo (€3.71), 48-month term, USD 191.52 prepaid (€178.09); renews USD 16.99/mo (€15.80) for 12 months; "unlimited websites" (⚠ not confirmed in the page text I read; the fetch summary stated it, I could not quote it) | [hostinger.com/pricing](https://www.hostinger.com/pricing) (stored copy 2026-12-15) | 2026-12-16 | ✅ price; ⚠ the page shows "$" without naming the currency, I read it as USD | M (prepaid) |
| 5 | Host A for Growth (more resources) | Hostinger "Pro" shared | USD 7.99/mo promo (€7.43), 48 months, USD 383.52 prepaid (€356.63); renews USD 25.99/mo (€24.17) | same page | 2026-12-16 | ✅ price; ⚠ that Pro is enough for 27 sites (not verified) | M (prepaid) |
| 6 | Per-dealer-site marginal cost on Host A | — | USD 0 (⚠ "unlimited websites" not quoted from the page; CPU/RAM/inode and cron limits per site are not on the page) | same page | 2026-12-16 | ⚠ (resource limits ⏸) | M |
| 7 | Host B: VPS central + staging, or all-in-one in Lean | Hetzner Cloud CX33 (4 vCPU, 8 GB, 80 GB) | €8.99/mo net of VAT (5,897 FCFA); CX23 €5.99 | [hetzner.com/cloud/cost-optimized](https://hetzner.com/cloud/cost-optimized) (stored copy 2026-12-15) | 2026-12-16 | ✅ (page marks every plan "currently unavailable"; VAT treatment ⏸) | M |
| 8 | Host B: dealer-site VPS for Growth | Hetzner Cloud CX43 (8 vCPU, 16 GB) | €16.49/mo net (10,817 FCFA) | same page | 2026-12-16 | ✅ | M |
| 9 | Host B backups | Hetzner backups | page shows "from €1.098/mo" excl. VAT and snapshots €0.0143/GB; I use 20% of server price (€1.80 / €3.60 / €5.10) | [hetzner.com/cloud/regular-performance](https://www.hetzner.com/cloud/regular-performance) | 2026-12-16 | ⚠ (20% from memory, not read on a page; floor ✅) | M |
| 10 | Per-dealer-site capacity on Host B | — | ⚠ assumed: 1 CX33 holds central + staging + up to ~10 small dealer sites; 25 dealers need a second CX43. No benchmark exists. | — | 2026-12-16 | ⚠ | M |
| 11 | Staging site | on same host as production (A: extra site; B: extra vhost) | €0 marginal | — | 2026-12-16 | ⚠ (shares resources with production) | M |
| 12 | HTTPS certificate, cron every 2 min, daily backups on Host A | included in plan? | not priced | hosting pages do not state it in the text I read | 2026-12-16 | ⏸ | M |
| 13 | Transactional email | Brevo Free | USD 0: 300 emails/day, transactional included | [help.brevo.com/hc/en-us/articles/208589409](https://help.brevo.com/hc/en-us/articles/208589409) (stored copy 2026-12-15) | 2026-12-16 | ✅ | M |
| 14 | Email fallback if >300/day | Brevo Starter | from USD 9/mo, 5,000 sends (€8.37) | same page | 2026-12-16 | ✅ (not in totals) | M |
| 15 | AI: Claude Opus 5.5 (code default `claude-opus-5-5`) | Anthropic API | USD 4 in / USD 20 out per million tokens | [platform.claude.com/docs/en/about-claude/pricing](https://platform.claude.com/docs/en/about-claude/pricing?m=1) | 2026-12-16 | ✅ | M (usage) |
| 16 | AI: Claude Sonnet 5.5 | Anthropic API | USD 2 in / USD 10 out per MTok | same page | 2026-12-16 | ✅ | M (usage) |
| 17 | AI: Claude Haiku 5.5 | Anthropic API | USD 0.10 in / USD 0.50 out per MTok (prompts up to 100k tokens) | same page | 2026-12-16 | ✅ | M (usage) |
| 18 | AI volume | — | ⚠ 3,000 input + 500 output tokens per request (system prompt, tools, short history); Base 100 requests/day, Growth 300/day; real tool loops may multiply this | — | 2026-12-16 | ⚠ | M |
| 19 | WhatsApp pricing model | Meta WhatsApp Business Platform | Per delivered message since 2025-07-01; user-to-business free; 1,000 free service messages per number per month; service messages charged beyond that from 2026-10-01; Senegal (+221) is in the "Rest of Africa" group | [developers.facebook.com/documentation/business-messaging/whatsapp/pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) | 2026-12-16 | ✅ | M |
| 20 | WhatsApp rate, Rest of Africa | Meta rate card (read via a third-party copy) | USD 0.0046 utility / authentication / service; USD 0.0259 marketing per message | [docs.gallabox.com rate card](https://docs.gallabox.com/pricing-and-billing/whatsapp-pricing/rate-card.md) | 2026-12-16 | ⚠ the official CSV/PDF could not be read; the copy lists Senegal under "Other" (USD 0.0089), which contradicts Meta's mapping. A Salesforce-hosted multiplier table ([PDF read](https://www.salesforce.com/en-us/wp-content/uploads/sites/4/WhatsApp-Business-Messaging-1000-Nov-2026.docx.pdf); also [May 2026 rate card](https://www.salesforce.com/en-us/wp-content/uploads/sites/4/WhatsApp-Business-Messaging-Rate-Card-MM-Lite-May-1-2026.pdf)) lists Senegal with the same multipliers as other African markets (27.78 / 4.94 / 4.94); the ratio 27.78/4.94 = 5.62 matches 0.0259/0.0046 = 5.63, so it is consistent with the lower row (it gives multipliers only, no USD base rate) | M (usage) |
| 21 | WhatsApp volume | — | ⚠ Growth: 6,000 bot replies/month (200/day) minus 1,000 free = 5,000 paid service messages, plus 500 utility templates; 0 marketing (no ads, D13) | — | 2026-12-16 | ⚠ | M |
| 22 | Meta Business number / SIM, verification | Meta + local operator | not priced | no official figure read | 2026-12-16 | ⏸ | 1x |
| 23 | Speech-to-text | Google Cloud Speech-to-Text V2, Chirp (listed under Standard models) | USD 0.016/min (€0.0149; 9.76 FCFA/min) up to 500,000 min; billed per second; dynamic batch USD 0.003/min | [cloud.google.com/speech-to-text/pricing](https://cloud.google.com/speech-to-text/pricing/) (stored copy 2026-10-27) | 2026-12-16 | ✅ | M (usage) |
| 24 | Wolof support | Chirp / Chirp 2, `wo-SN` | listed on the supported-languages page (asia-southeast1 table shown; other regions not read) | [docs.cloud.google.com/speech-to-text/docs/languages](https://docs.cloud.google.com/speech-to-text/docs/languages?hl=en) | 2026-12-16 | ✅ listed; region availability ⚠ | — |
| 25 | Voice volume | — | ⚠ Growth: 1,500 voice notes/month × 0.5 min = 750 min | — | 2026-12-16 | ⚠ | M |
| 26 | Wolof recognition quality | — | not assumed (docs/05 says test on real audio) | — | 2026-12-16 | ⏸ | — |
| 27 | Legal opinion (Senegal lawyer, D7) | 👤 2 quotes | ⚠ placeholder 450,000 FCFA (€686). No price source found; order of magnitude for a scoped opinion. Replace with quotes. | — | 2026-12-16 | ⚠ 👤 | 1x |
| 28 | CDP formalities (filing fees, if any) | CDP | not priced | — | 2026-12-16 | ⏸ 👤 | 1x |
| 29 | Wolof native reviewer, initial pass | 👤 2 quotes | ⚠ 40 h × 5,000 FCFA/h = 200,000 FCFA (€304.90). Hours and rate are placeholders. | — | 2026-12-16 | ⚠ 👤 | 1x |
| 30 | FR/EN proofreading | in-house (owner and agents) | ⚠ assumed €0 cash; no external reviewer. Wotoyi languages are FR/EN/Wolof only (owner decision 12/04). If the owner wants a paid FR/EN proofreader, add a quote. | — | 2026-12-16 | ⚠ 👤 | 1x |
| 31 | Ongoing Wolof review | 👤 | ⚠ 5,000 FCFA/h: Lean 4 h, Base 8 h, Growth 12 h per month (20,000 / 40,000 / 60,000 FCFA = €30.49 / €60.98 / €91.47) | — | 2026-12-16 | ⚠ 👤 | M |
| 32 | XOF per EUR | CFA peg | 655.957 | fixed peg | 2026-12-16 | ✅ | — |
| 33 | USD per EUR | ECB reference | 1.0754 (2026-12-14) | [ecb.europa.eu USD page](https://www.ecb.europa.eu/stats/policy%5Fand%5Fexchange%5Frates/euro%5Freference%5Fexchange%5Frates/html/eurofxref-graph-usd.en.html) | 2026-12-16 | ⚠ moves daily | — |

Count: 33 items = **16 ✅ · 13 ⚠ · 4 ⏸**.

Costs set to zero by decision, not priced: payment gateway fees (manual payments), paid ads (D13), telephony (refused), dealer own domains (not in scope; 👤 the dealer pays).

## 4. Scenarios (Option A = shared host; Option B = Hetzner VPS)

Definitions. Lean: R1 only, 5 dealers, AI and WhatsApp off, .com only, 4 h/month Wolof review. Base: 10 dealers, AI on, 100 requests/day on Opus 5.5 (code default), .com + .sn, 8 h/month. Growth: 25 dealers, AI 300 requests/day, WhatsApp + voice on, .com + .sn, 12 h/month Wolof review, Hostinger Pro.

Monthly lines, EUR (A):

| Line | Lean | Base | Growth |
|---|---|---|---|
| Hosting (accrual) | 3.71 | 3.71 | 7.43 |
| .com (11.08 USD / 12) | 0.86 | 0.86 | 0.86 |
| .sn (17,700 FCFA / 12, year 1) | 0 | 2.25 | 2.25 |
| Email | 0 | 0 | 0 |
| AI (100 or 300 req/day × 30 × USD 0.022) | 0 | 61.37 | 184.12 |
| WhatsApp (5,500 × USD 0.0046) | 0 | 0 | 23.53 |
| Voice (750 min × USD 0.016) | 0 | 0 | 11.16 |
| Wolof reviewer ⚠ | 30.49 | 60.98 | 91.47 |
| **Monthly total, A** | **35.06** | **129.17** | **320.81** |
| **Monthly total, A, FCFA** | **22,997** | **84,730** | **210,437** |
| of which vendor-only, EUR / FCFA | 4.57 / 2,997 | 68.19 / 44,730 | 229.34 / 150,437 |

The vendor-only line is the sum of hosting, domains, email, AI, WhatsApp and voice. Check: Lean 3.71 + 0.86 = 4.57; Base 3.71 + 0.86 + 2.25 + 61.37 = 68.19; Growth 7.43 + 0.86 + 2.25 + 184.12 + 23.53 + 11.16 = 229.34 (exact sum 229.339).

Totals (one-time legal 450,000 + initial Wolof review 200,000 = €990.99 / 650,000 FCFA, added once):

| | Lean A | Base A | Growth A | Lean B | Base B | Growth B |
|---|---|---|---|---|---|---|
| Monthly, EUR | 35.06 | 129.17 | 320.81 | 42.14 | 147.04 | 343.96 |
| Monthly, FCFA | 22,997 | 84,730 | 210,437 | 27,641 | 96,451 | 225,622 |
| Quarter incl. one-time, EUR | 1,096.09 | 1,378.43 | 1,953.34 | 1,117.33 | 1,432.04 | 2,022.80 |
| Quarter incl. one-time, FCFA | 718,991 | 904,189 | 1,281,310 | 732,923 | 939,354 | 1,326,867 |
| Year incl. one-time, EUR | 1,411.62 | 2,540.95 | 4,840.62 | 1,496.58 | 2,755.39 | 5,118.43 |
| Year incl. one-time, FCFA | 925,964 | 1,666,756 | 3,175,241 | 981,692 | 1,807,418 | 3,357,467 |
| Quarter, vendor-only, EUR / FCFA | 13.71 / 8,991 | 204.57 / 134,189 | 688.02 / 451,310 | 34.95 / 22,923 | 258.18 / 169,354 | 757.47 / 496,867 |
| Year, vendor-only, EUR / FCFA | 54.83 / 35,964 | 818.28 / 536,756 | 2,752.07 / 1,805,241 | 139.78 / 91,692 | 1,032.72 / 677,418 | 3,029.87 / 1,987,467 |
| Vendor cash in quarter 1 (A: includes the 48-month prepayment AND the full-year .com and .sn fees paid up front), EUR / FCFA | 188.40 / 123,579 | 399.50 / 262,052 | 1,050.32 / 688,967 | — | — | — |
| Same, without the annual domain fees (hosting prepayment + 3 months of APIs), EUR / FCFA | 178.09 / 116,821 | 362.21 / 237,594 | 1,013.04 / 664,509 | — | — | — |

Option B inputs: Lean 1 × CX33 + backup (8.99 + 1.80); Base 2 × CX33 + backups (17.98 + 3.60); Growth CX33 + CX43 + backups (25.48 + 5.10). Hetzner prices are net; if VAT applies (⏸), add the local rate. All Hetzner plans were shown "currently unavailable" on the page read.

Hosting renewal sensitivity (A, after the 48-month term): Unlimited USD 16.99/mo = €15.80; Pro USD 25.99/mo = €24.17. Not in these totals (month 49 onward).

## 5. What is avoidable

- **AI model choice**: with the same ⚠ volume, Haiku 5.5 costs €1.53/mo (Base) and €4.60/mo (Growth) instead of €61.37 and €184.12 (saving €59.84 and €179.52 per month). Sonnet 5.5 halves Opus. Quality must be measured first (`ai-engineer`).
- **Daily cap worst case**: the code default is 500 requests/day. At that cap, one month costs USD 330 (Opus 5.5), USD 165 (Sonnet 5.5) or USD 8.25 (Haiku 5.5). Set the cap before turning AI on.
- **Voice notes**: €11.16/mo at Growth volume; keep off until Wolof quality is tested on real audio (⏸).
- **.sn domain**: €26.98/yr; not needed for R1.
- **Staging as a second paid host**: avoided by using a site on the same host.
- **Initial Wolof review**: €304.90 (200,000 FCFA, ⚠); avoidable only by shipping Wolof as beta with French as the authoritative text, which carries a quality risk.
- **WhatsApp**: costs are zero until the number is live; all marketing sends are 0.
- **Option A 48-month prepayment**: only needed to get the promo price; a shorter term costs more per month, but shorter-term prices were not on the page read (⏸).

## 6. Assumptions versus verified data

Verified (✅, 16 lines): domain prices (.com, .sn), shared-host and VPS list prices, Brevo free tier, all three Claude model prices, WhatsApp pricing model and free tier, Chirp price per minute, `wo-SN` listed for Chirp/Chirp 2, XOF/EUR peg.

Assumptions (⚠, 13 lines): every volume (tokens per request, requests/day, WhatsApp messages, voice minutes), per-dealer capacity on both hosts, Hetzner backup percentage, the WhatsApp rate (secondary source, mapping conflict; if Senegal billed at the "Other" row, Growth WhatsApp would be USD 48.95 instead of 25.30), the USD→EUR rate, and every human-service figure (legal, Wolof reviewer, ongoing hours, FCFA hourly rate), and in-house FR/EN proofreading at €0.

Unknown (⏸, 4 lines): HTTPS/cron/backups inclusion on the shared plan, Meta number and verification cost, Wolof transcription quality, CDP fees.

Caveats: some pages came from a stored copy (retrieval dates in section 3); Hostinger shows "$" with no currency name; the Hostinger page I read did not list a VPS or a "Business" plan, so the shared option is "Unlimited"; the repository docs mention a different product name in places, which I did not use.

## 7. Owner decisions 👤

**D3, quarter budget cap.** The earlier proposal (€100, domain + shared host + email) is not enough for Option A on a cash basis: day-1 cash is €188 (Lean), because of the 48-month prepayment. On an accrual basis the Lean vendor cost is only €13.71 per quarter.
Recommendation (to be decided by the owner, not a purchase advice): set the vendor cap for the launch quarter at **€250 (163,989 FCFA)**, for domain + hosting + email and no AI, which covers Lean and Option A day-1 cash with margin. Treat legal opinion and the Wolof native reviewer as **separate approved lines** after 2 quotes each; the planning ceiling is €991 (650,000 FCFA, ⚠), and nothing is bought before the quotes arrive. Choose between A (cheap, 48-month commitment, unverified limits for 27 cron-heavy sites) and B (Hetzner, monthly billing, you run the server) after a one-week test on staging.

**D12, spending cap for AI, WhatsApp, voice.** Recommendation: a hard cap of **€50 per month (32,798 FCFA)** across the Anthropic key, Meta and speech-to-text until 4 weeks of real usage exist. With Opus 5.5 the full €50 spent on the AI line alone buys about 80 requests per day (this excludes WhatsApp and voice, which would need their own share of the cap), so `ai_daily_cap` should be set to 80, not the default 500. With Haiku 5.5 the default cap stays far below the budget. Re-decide at €50 reached, or at the review in February 2027. Keep voice off until the Wolof test; start the Meta verification early because its delay is external.

**Not decided here**: purchases, vendor choice, and legal/CDP scope (owner and lawyer). Next agents: `ai-engineer` for model quality versus cost, `legal` for the opinion scope.
