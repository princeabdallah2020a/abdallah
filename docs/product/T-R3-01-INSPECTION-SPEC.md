# T-R3-01 — Paid pre-purchase inspection module v1 (Wotoyi, Senegal, Dakar)

Author: product-manager · Date: 2026-12-17 · Rev 2 (security-auditor + legal-compliance fixes applied) · Status: DRAFT for CEO validation, then 👤 owner · Feeds: T-R3-02 (ADR), T-R3-03 (code), T-R3-04 (screens), T-R3-05 (ops), T-R3-06 (translations), T-P3-01 (prices), T-P3-02 (legal limits text).
Legend: ✅ verified · ⚠ assumption · ⏸ unknown / not tested · 👤 owner decision. Currency FCFA (integers, no decimals). Brand: Wotoyi only. FR UI wording: "auto / voiture", never "car". Requirements marked **[SEC-x]** are binding inputs for the ADR (T-R3-02) and the T-R3-07 test list.

## 0. Build trigger and dependencies (honest status)

- DECISIONS.md 2026-11-16 (option B, lines 50 and 94) said: sell inspection "by hand" (WhatsApp, manual payment, PDF made outside the platform) and **code the module only if that test is positive**. The owner then rejected option B and chose a full launch (D1, D5), module in **R3 (production 2027-02-16, go/no-go 2027-02-12)**.
- Consequence: **there is no demand evidence for paid inspection** (assumption (c) in DECISIONS is untested; K4 "≥ 5 paid inspections" is a goal, not a measurement). The module is built on the owner's decision, not on a positive concierge test.
- Mitigation: (1) v1 is the smallest thing that sells an inspection and delivers a report; (2) the module ships **disabled by default** (`inspection_enabled`); (3) concierge selling may start before R3 using this spec's statuses, under the same legal gate as the module (below).
- **Module gate (all required before `inspection_enabled` can be set, concierge included):** D7 closed (collecting entity, liability) 👤 · CDP filing receipt 👤 · cross-border transfers filing if any provider is outside Senegal ⏸ 👤 · a new row **P9 "Inspection orders"** added to the legal draft's processing register (this spec only mentions it; legal-compliance edits the draft) · D11 closed (partner inspectors, prices from ≥ 2 garages) 👤 · T-P3-02 limits text reviewed · ≥ 1 partner inspector under a written contract · all retention settings in §10 filled (the switch is **blocked** while any is unset) · D9 Wolof reviewer for critical texts.
- A concierge spreadsheet/WhatsApp log of orders **is personal data** (buyer, seller, VIN, payer reference): same gate, restricted access (named staff only), time-boxed, no payment ids stored in it, deleted/migrated at module launch.
- Language scope: FR default, EN, Wolof. No Arabic, no RTL (owner decision 2026-12-04). T-R3-04/05/06 rows still mention AR/RTL: re-scope ⏸.

## 1. Goals and measures

| Goal | Measure | Target |
|---|---|---|
| Buyer can request an inspection from a listing in few steps | steps counted in QA | ≤ 3 request steps (T-R3-04), payment proof afterward |
| Report has only the 4 statement kinds | automatic test on report model (T-R3-07) | 0 forbidden guarantee wording |
| Money is traceable | each Paid order has verifier, time, method, reference, amount | 100 % |
| K4 (paid proof) | orders reaching Paid with verified payment | ≥ 5 (⚠ owner-set goal) |
| Margin visible to the right people | staff/admin see price, cost, margin | 100 % of orders |

## 2. Actors and permissions

| Role | Who | Can | Cannot |
|---|---|---|---|
| **Buyer** | Registered buyer (account required, §5b) | Create request, see own orders, submit payment reference/proof, request cancellation, read/download own report while allowed (§4) | See other buyers' orders, inspector fee, margin, internal notes |
| **Inspector** | Partner inspector (role `wotoyi_inspector`, created by admin only) | Own assigned orders only, **only while status is assigned/scheduled/inspected**: accept/decline, schedule, fill report, upload photos | See price paid, cost/fee shown to others, margin, payment data, other inspectors' orders; contacts before accepting; edit delivered report |
| **Platform team** | Staff with granular capabilities (below) | Verify/reject proof, assign, reschedule, review report, cancel, propose refund, message buyer | Edit prices; refund an order whose payment they verified (§4 refund rules) |
| **Admin** | Owner / administrator | Everything + formulas, prices, fees, switches, retention, roles, refund approval | — |

**[SEC-M3] Capabilities.** New granular capabilities, none implied by the existing `amc_manage_platform` (class-permissions.php:22): `inspection_verify_payment`, `inspection_assign`, `inspection_refund`, `inspection_configure`, `inspection_review_report`. Wp-admin lockout (class-permissions.php:51-58 covers dealer-only accounts) is extended to **buyer and inspector** roles. Public registration can create buyers only; the inspector role is granted by admin only, never by form, query parameter or role field. Every action is checked server-side with capability + nonce, never by hidden buttons.
**[SEC-L4]** Who sees inspector fee/cost: admin and `inspection_configure` only; staff verifying payments see price, not fee/margin 👤 (confirm).

## 3. Journey (mobile-first)

1. **Entry** — "Faire inspecter cette auto" on a listing; or enter a vehicle manually (make, model, year, VIN or plate optional, place, seller phone). No entry point renders while `inspection_enabled` is off or no formula is active.
2. **Choose formula** — name, checks, price in FCFA read from admin settings (never in code or translation files).
3. **Details** — place in the Dakar area, 2 preferred time windows, buyer phone, seller name/phone/address (needed for the appointment), **two separate acknowledgments**: (a) "I have read the limits of the inspection" (T-P3-02 text), (b) privacy information shown (D7/CDP text), not bundled with (a).
4. **Pay manually** — instructions per method (see §5c); buyer enters payer reference; **proof upload is optional** (a reference alone is accepted; the screen says: "never upload an identity document"). Status stays **New**.
5. **Team verifies** payment → **Paid**. 6. **Team assigns** inspector → **Assigned**; inspector accepts (contacts become visible) or declines. 7. **Appointment** → **Scheduled** (seller-notice step below). 8. **Inspector fills the report** → **Inspected**. 9. **Team review**, then **Report delivered** (buyer area + e-mail notice **link-only**, §9 M8). 10. Exits: **Cancelled**, **Refunded**.
- **Seller notice 👤:** before the inspector contacts or visits the seller, the seller is informed (who, why, what data is kept, how to object). Wording and channel (by buyer or by team) decided with legal ⏸.

## 4. Statuses, canonical transition table, invariants

States: `new`, `paid`, `assigned`, `scheduled`, `inspected`, `report_delivered`, `cancelled`, `refunded`. Proof sub-state inside `new`: `no_proof`, `proof_submitted`, `proof_rejected`, `partial` (amount received < snapshot, admin-recorded and audited; stays `new`, never yields `paid`; the remainder is paid or the partial amount is refunded under the refund rules).

**[SEC-H1] Single writer.** One state-machine service is the **only** code allowed to write order status. No direct SQL, REST field, form field or mass-assignment may set status; status/payment fields are not accepted from any request body. `paid` is reachable only through `verify()` on a payment record that has a proof or buyer-declared reference, an amount equal to the order snapshot (§5a), and a verifier with capability + nonce. **There is no "create as verified" path**: the existing patterns must not be reused as is (`Payments::create` accepts `status='verified'`, class-payments.php:56-76; staff free-text path class-platform-admin.php:126-135 ✅ read in 1.x, 2.4 ⏸).
**[SEC-H2] Atomic transitions.** The ADR must not copy the existing guard (class-payments.php:141-153 checks `pending` in PHP, then updates without a status condition: racy ✅ read in 1.x). Every transition is `UPDATE … WHERE id = ? AND status = <from>`; rows-affected 0 → E-CONFLICT, nothing else happens. The audit row is written **in the same transaction**; if the audit insert fails, the transition rolls back.

| # | From | To | Who | Condition |
|---|---|---|---|---|
| T1 | (none) | new | buyer; staff on behalf (concierge) | formula active, snapshot taken (§5a), both acknowledgments |
| T2 | new | paid | `inspection_verify_payment` | verified payment = snapshot amount, method, reference, proof id (if any), verifier id/time stored on the order |
| T3 | new | cancelled | buyer, staff; **system** after stale delay (M5) | no verified payment |
| T4 | paid | assigned | `inspection_assign` | inspector active, in service area ⚠ |
| T5 | assigned | paid | inspector (decline, reason), staff | inspector access revoked immediately |
| T6 | assigned | scheduled | inspector, staff | future date + place |
| T7 | inspected | scheduled | `inspection_review_report` | sent back with note |
| T8 | scheduled | inspected | assigned inspector | all required checks have a kind |
| T9 | inspected | report_delivered | `inspection_review_report` | wording check passed (§6), **payment verified and order not refunded** |
| T10 | paid / assigned / scheduled / inspected | cancelled | staff, admin (buyer: **request only** after `paid`, handled by staff) | reason mandatory |
| T11 | cancelled **with verified payment** | refunded | `inspection_refund` + approval rules | see refund rules |
| T12 | report_delivered | refunded | admin only, exceptional | reason + audit; report access per refund rule |
| — | assigned/scheduled reassign, reschedule | same state | staff / inspector | audited, counter |

Buyer cancel: allowed directly only from `new`; from `paid` it is a request; from `scheduled` on, no button. A `cancelled` order **without** a verified payment can never become `refunded` (this removes the earlier contradiction).
**Refund rules [SEC-M4]:** amount ≤ paid − prior refunds; method/reference recorded; the person who verified the payment **cannot** be the refunder (flagged; blocked unless a second admin approves); a second approval is required above a threshold 👤 (amount not invented). **Report access after refund:** buyer download and view are blocked on `refunded` (report is withheld; legal may require otherwise 👤). Refund policy itself 👤 D7.
**Invariants (each tested, T-R3-07):** (I1) report delivery **and every download/view** require a verified payment and a non-refunded status; (I2) `paid` never exists without a verified payment record; (I3) `refunded` is terminal; `cancelled` is terminal except T11 (cancelled with a verified payment → refunded); (I4) payment proof is immutable once verified.

**Forbidden transitions** (rejected server-side, E-STATE, each tested): any state → `new`; any skip (new→assigned/scheduled/inspected/report_delivered, paid→scheduled/inspected, assigned→inspected, scheduled→report_delivered); `paid` set by buyer/inspector or without verified payment; backward moves other than T5 and T7 (e.g. report_delivered→inspected, inspected→assigned, scheduled→paid); `report_delivered` edited (changes only via redaction/new version, §10); `refunded` → anything; `cancelled` → anything other than `refunded` via T11; `refunded` without verified payment or by anyone but the approved refund path; buyer cancel from `scheduled`; `inspected` by anyone but the assigned inspector; assignment to an inactive/non-inspector user; any transition while the order's own prior status differs (E-CONFLICT).

## 5. Formulas, prices, margin, payment

**5a. Snapshot [SEC-H3].** At **order creation** (T1) the price, inspector fee and other cost of the chosen formula are copied onto the order. The expected payment amount is the **snapshot**, never a value from the request. Later admin price edits never change existing orders (this replaces the earlier "snapshot when paid" wording, which conflicted with US-1). A buyer-declared amount different from the snapshot: blocked, or recorded as an explicit `partial` payment that does **not** yield `paid` (admin decision, audited). A duplicate `(method, payer_reference)` among verified payments is a **hard block**; only an admin override with reason, audited, may pass. Verifier id, verification time and proof id are stored on the order. Margin = price − fee − other costs, from snapshot, visible per §2/L4.
- **Formula** (admin screen): name/description FR/EN/Wolof, ordered checklist, price (FCFA integer), inspector fee, other cost, active flag, order. No price in this document: numbers come from D11 (≥ 2 garage quotes 👤) and T-P3-01. With no active formula the buyer flow is blocked, never a placeholder price. Taxes/invoice form ⏸ 👤 D7. Discount codes out of v1.
**5b. Account and orders [SEC-M5].** Buyer account required. Login by **magic link: single-use, short-lived, rate-limited** (durations ⏸ ADR, not invented). Rate limits on order creation, proof and photo uploads; a cap on open unpaid orders per account; unpaid `new` orders auto-cancel after a stale delay (admin setting ⏸); cap on proof resubmissions per order; proof immutable after verification.
**5c. Payment instructions.** Shown accounts must be those of the **entity decided in D7**, via a **licensed provider** (BCEAO/e-money rules ⏸ 👤 legal); the screen states "manual payment only, verified by the team". Never show personal numbers of staff.
**5d. Inspector payout [SEC-L2].** Payout to the inspector is a separate record (amount from fee snapshot, status, approver, time), approved by admin and audited; the module does not move money.

## 6. Report (hard rules)

A structured form, not free text. **Every statement is exactly one of 4 kinds:**

| Kind | FR label (draft) | Meaning |
|---|---|---|
| verified | Vérifié | What the inspector checked and observed that day, with method |
| anomaly detected | Anomalie détectée | Defect/inconsistency observed (note, optional photo, location on auto) |
| data unavailable | Donnée indisponible | Could not be checked/read (reason) |
| limits | Limites de l'inspection | Fixed T-P3-02 text + inspector's specific limits |

- **Never** guarantee mileage, absence of accident or future condition; never claim a tool reads mileage on all makes. Mileage = "displayed: X km, how checked" or "data unavailable". No overall "good to buy" verdict or score in v1 ⚠ (ask T-P3-02).
- The limits block is non-removable, on every report page and PDF footer; **wording is T-P3-02, not written here**. Wolof critical text needs N2 review (D9), else FR prevails marked "indicative translation".
- Content: auto identification (make/model/year, VIN or plate as entered), date, place, inspector name, formula, checklist results, photos, inspector comment shown under its kind. Report written once in the buyer's order language ⚠; fixed labels and limits translated; free text not machine-translated.
- **Report content, photos and VIN/plate are never sent to an AI service** (no summarizing, translating or drafting by AI) ⚠ 👤 legal; if ever wanted, a separate decision + processing-register entry.
- Automatic test (T-R3-07): a statement without a kind is refused; a blocklist of forbidden guarantee phrases FR/EN/Wolof (list from T-P3-02) blocks delivery (E-REPORT-WORDING).
- **[SEC-M6] Files and PDF.** Photos are **re-encoded server-side** (strips EXIF/GPS: a requirement, not optional); `finfo` MIME check mandatory (no fallback to client type); uploads accepted only in the states where the role may upload; per-order caps on count/size ⏸ ADR; server upload time recorded **[SEC-L3]**. PDF: inspector text is escaped, **no remote resources** loaded, generated without an external service, **SHA-256 stored** with the report version.

## 7. User stories and acceptance criteria

Common: mobile first (360 px, no horizontal scroll, touch targets ≥ 44 px ⚠); FR default/EN/Wolof, remembered, FR fallback; dark mode is a design-system target but **absent from 1.x code** ⏸ (T-R3-04); empty/loading/error/success states everywhere. **[SEC-L1]** `inspection_enabled` is checked in **every** POST and REST handler, not only in the UI.

**US-1 Buyer requests.** Given a listing and an active formula, when I tap "Faire inspecter cette auto", then I reach formula choice with listing data prefilled; submitting creates `new` with a random reference (M1), a snapshot (§5a) and payment instructions. Given module off/no formula → E-DISABLED/E-NO-FORMULA, no price shown. Given acknowledgment (a) or (b) missing → field-level refusal.
**US-2 Buyer pays.** Given `new`, when I enter payer reference (proof optional), then `proof_submitted` and I see "En attente de vérification". Wrong type/size → E-FILE, nothing stored. Rejected proof → reason shown, resubmit up to the cap. Same reference on two orders → staff duplicate block (§5a).
**US-3 Team verifies.** Given a pending proof/reference and amount = snapshot, when I verify (capability + nonce), then `paid`, verifier/time stored, buyer notified, audit in the same transaction. Amount ≠ snapshot → blocked or `partial` (admin, audited). Second concurrent verify → E-CONFLICT.
**US-4 Assign.** Given `paid`, when I pick an active inspector, then `assigned`; the inspector sees it, **without buyer/seller contacts until acceptance**. Decline → `paid`, access revoked. None available → "Aucun inspecteur disponible", no promised date.
**US-5 Inspector schedules.** Given `assigned` and accepted, when I set a future date and place, then `scheduled`. Past date → E-DATE. Another inspector's order → uniform not-found (M1), audited. Draft per field kept on weak connection; retries never duplicate ⚠.
**US-6 Inspector writes report.** Given `scheduled`, I save drafts; Submit is disabled until every required check has a kind; anomaly needs a note. A failed photo upload never loses the form. Submit → `inspected`, locked.
**US-7 Team delivers.** Given `inspected`, delivery runs the wording check and the I1 invariant; failure → E-REPORT-WORDING lists statements. Send-back → `scheduled` with note. Delivered → PDF stored privately with SHA-256, e-mail notice link-only.
**US-8 Buyer reads.** Given `report_delivered` and non-refunded, I open the report and PDF after login only. Another buyer's id → not-found (same response as a missing id). Every view/download is logged (§9 M7).
**US-9 Buyer cancels.** Given `new`, when I tap Annuler, then `cancelled` (T3) at once. Given `paid` or `assigned`, when I tap Annuler, then a cancellation request reaches staff and the status does not change until staff act (T10). Given `scheduled` or later, then no button is shown, only "Contacter le support". Refund per policy 👤.
**US-10 Admin refunds.** Given T11/T12 and approvals met, I record method, reference, amount ≤ paid − prior refunds → `refunded`, audited, buyer notified. Larger amount → E-REFUND-AMOUNT; self-verified payment → E-APPROVAL.
**US-11 Admin configures.** Given an order exists, when I change a formula price, then only new orders use it (snapshot); deactivating a formula leaves open orders running; switching the module off hides entry points and blocks every handler (L1) while staff can still close open orders. Switch-on refused while a gate item or retention setting is unset (§0, §10).
**US-12 Inspector management.** Given an admin, when I create an inspector, then the account gets role `wotoyi_inspector` (never via self-registration). Given an active inspector with orders, when I suspend them, then their next request is refused, their open orders are flagged for reassignment and their file access is revoked (audited).
**US-13 Erasure/rectification.** Given a buyer or seller request for access, rectification or erasure, when staff log it, then it enters a queue with a deadline timer (§10, art. 69 one month ⚠👤); a delivered report is never edited in place, only redacted as a new version with a "corrigé le" trail.
**US-14 Language and mobile.** Given a 360 px screen ⚠, when I go through request → pay → read report, then no horizontal scroll, touch targets ≥ 44 px ⚠, and every step works in FR, EN and Wolof; given a string without an N2 Wolof review on a critical text (limits, payment, consent), then the FR text shows with the Wolof marked "traduction indicative" and FR prevails (DECISIONS.md language process).

## 8. Error cases (user language, no technical leak)

E-DISABLED · E-NO-FORMULA · E-VALIDATION · E-CONSENT · E-STATE (forbidden transition) · E-CONFLICT (0 rows affected) · E-FORBIDDEN-as-not-found (uniform response, no existence leak) · E-FILE · E-DUP-REF · E-AMOUNT · E-DATE · E-NO-INSPECTOR · E-REPORT-WORDING · E-REFUND-AMOUNT · E-APPROVAL · E-EXPIRED-LINK (magic or signed link) · E-RATE · E-CAP (open unpaid orders / resubmissions) · E-NOTIFY (mail failed: status kept, staff sees "not sent" and can resend).

## 9. Security requirements (summary table for the ADR and QA)

| Id | Requirement |
|---|---|
| M1 | **Per-document authorization** with `order_id` + `owner_user_id` on every report, photo, proof. The existing `Documents::serve` knows only dealer/staff (class-documents.php:172-174): do not reuse as is. Inspector reaches an order only while assigned/scheduled/inspected; revoked on decline, reassign, suspend. Unauthorized and nonexistent ids return the **same** not-found. Order reference is **random, non-sequential** (`reference_for` is predictable, class-payments.php:47-48). Test matrix: role × order owner × status × document type. |
| M2 | Inspector queries are scoped `WHERE inspector_id = current user`. Buyer/seller contacts appear only after accept. Cost, price, margin never in any inspector screen, API response or e-mail. |
| M7 | Audit **buyer and inspector actions**, report views/downloads, proof views, config edits, status transitions (ids and from→to only). **No personal data in audit context** (class-audit.php:20 comment). Access log shows who viewed what and when, including buyers. |
| M8 | Notification e-mails contain a link only, login required, **no PDF attached**, no VIN/names in subject. Privacy export/erase/purge (class-privacy.php:54, :91, :108) extended to orders, proofs, photos, reports. |
| H1-H3, L1-L4, M3-M6 | As stated in §2, §4, §5, §6, §7 above. |

## 10. Personal data, purpose, basis, retention (👤 legal, D7 / CDP)

Every cell marked 👤 is a decision for the owner with legal advice; no period or basis is invented here. All files in **private storage** (pattern `amc-private`, class-documents.php:88-100, never public URLs). Access log (M7) covers every view/download, buyers included.

| Data | Purpose | Legal basis | Recipients | Retention |
|---|---|---|---|---|
| Buyer name, phone, e-mail, account | order, contact, report access | 👤 | team; inspector only what the appointment needs, after accept | 👤 |
| Seller name, phone, address (a third party who did not sign up) | appointment, access to the auto | 👤 | team, assigned inspector | 👤 |
| VIN / plate | identify the auto in the report | 👤 — **whether VIN/plate is personal data is ⚠ 👤 (it can identify an owner)**; treat as personal until legal says otherwise | team, inspector, buyer | 👤 |
| Photos (incl. EXIF/GPS in originals; faces, plates of bystanders) | evidence in report | 👤 | team, inspector, buyer | 👤; originals not kept (re-encode, M6) |
| Report content + PDF + SHA-256 | the service | 👤 | buyer, team; inspector while assigned | 👤 |
| Payer reference, proof contents (receipt may show name/number/balance) | verify payment | 👤 | verifier staff | 👤; proof optional; "never upload an ID document" |
| Payment/refund records | accounting | 👤 (legal obligation to be confirmed) | admin | 👤 |
| Inspector identity, vetting, contract, payout | vet and pay inspectors | 👤 | admin | 👤 |
| E-mail content/notifications | notices | 👤 | mail provider ⏸ | 👤 |
| Audit/access log | security, accountability | 👤 | admin | 👤 |

- **Rectification/erasure of the "immutable" report:** the report cannot be edited in place, but a request is handled by **redaction with a trail** (new version, original sealed or deleted per decision, audit entry). Deadline for answering access/rectification/erasure requests: art. 69 of the Senegalese data protection law, one month ⚠ 👤 (to be confirmed by counsel); US-13 queue shows the timer.
- **Inspector duties 👤 (role under D11):** written contract, confidentiality undertaking, no local copies of photos/reports/contacts, use only the inspector area, return/delete on suspension. Whether the inspector is processor, joint controller or independent is ⏸ 👤 D7.
- Existing privacy texts mention retention for other data (180 days, 1 year, 90 days) ✅ read in 1.x; those numbers are **not** reused for inspection.

## 11. v1 cut — in and out (with reasons)

| In v1 | Why |
|---|---|
| Order, manual payment + verification, 8 statuses, assignment, scheduling, 4-kind report, PDF, buyer area, inspector role, admin formulas/prices/margin, audit, access log, 3 languages | Minimum for DECISIONS R3 ("demande → paiement manuel vérifié → assignation → rapport PDF livré") |

| Out of v1 | Reason |
|---|---|
| Online gateways, automatic reconciliation | Manual providers only until a Senegal API is verified (DECISIONS §7; docs/01 §1.8); licensed-provider/BCEAO question ⏸ |
| Automatic mileage/OBD reading, AI verdict, scores, any AI use on report content | Guarantee and privacy risk |
| Dealer-ordered inspections, packages, discount codes | No demand data (K4 untested); needs D11 prices |
| Inspector self-registration, ratings, auto-dispatch | A few vetted partners; manual assignment |
| Offline PWA | Sync/conflict complexity ⏸ |
| WhatsApp/SMS notifications | R4 depends on Meta verification (D12); v1 = e-mail link + in-app |
| Voice notes, machine translation of free text | Wolof quality unmeasured |
| Seller-facing report area | Privacy/liability; buyer shares by choice |
| Invoice/tax documents | Legal form ⏸ D7 |
| Dark-mode polish beyond tokens | Absent from 1.x ⏸ |

## 12. Reuse candidates for the ADR (T-R3-02) — "read in 1.x, 2.4 unverified ⏸"

Grep 2026-12-17: no "inspect" in `central/`, `dealer/`, `shared/` ✅. Paths under `central/plugins/automotive-marketplace-core/includes/`.

| Need | Candidate | Reference | Gap / do-not-copy |
|---|---|---|---|
| Manual payments | `Payment_Provider` + `Manual_Payment_Provider` (wave, orange_money, bank_transfer, cash) | class-payment-provider.php:17-36; class-manual-payment-provider.php:13; class-payments.php:15-23 | `payments` table keyed on dealer/subscription (class-database.php:338-343); `create` accepts `verified` (:56-76); verify/reject racy (:139-158, :141-153) and call `Subscriptions::on_paid` (:156); free-text staff path class-platform-admin.php:126-135 |
| Private files | `Documents` | class-documents.php:88-100, :113, :166-188 | owner = dealer only (:172-174): need per-order auth |
| Audit | `Audit::log` | class-audit.php:22; class-database.php:176 | needs same-transaction write (H2) |
| Roles | `Permissions` | class-permissions.php:22, :31-38, :51-58 | granular caps; lockout for buyer/inspector |
| Notifications | `Notifications` | class-notifications.php:23, :103, :119 | link-only templates, 3 languages |
| Daily cron | `amc_daily` | class-subscriptions.php:19 | stale auto-cancel, retention purge |
| Privacy tools | `Privacy` | class-privacy.php:54, :91, :108 | extend to inspection data |
| FCFA | `XOF` | class-catalog.php:104 | — |
| "Central CRM" | **not found** in the central plugin; closest `marketplace_leads` (class-database.php:500; class-marketplace-leads.php); dealer CRM is on separate sites (docs/01 §1.1) | — | ADR decides where buyer contact history lives ⏸ |
| i18n | only `fr_FR` in 1.x ✅ | languages/automotive-marketplace-core-fr_FR.l10n.php | EN source + Wolof N1 (T-R3-06) |

The privacy policy text in class-privacy.php says "AutoBuzy" (brand leak) and must be corrected before module launch.

## 13. Open questions and 👤 decisions

1. 👤 **D7**: collecting entity, liability, CDP, transfers filing, receipt/tax form, refund policy, processing-register row P9. Blocks any sale.
2. 👤 **D11**: partner inspectors, inspector status/role, formulas, prices (≥ 2 garage quotes). No price exists in this spec.
3. 👤 Retention periods, legal bases, VIN/plate qualification, art. 69 deadline confirmation (§10).
4. 👤 Refund policy, second-approval threshold, report access after refund.
5. 👤 Seller notice wording/channel; inspector contract and confidentiality terms.
6. 👤 Who sees inspector fees (L4); BCEAO/licensed provider requirement for the paying entity ⏸.
7. 👤 Owner accepts shipping R3 without a concierge demand test, module disabled until the §0 gate is met.
8. Wolof N2 review of limits and buyer messages (D9).
9. ⏸ ADR values: magic-link validity, stale-order delay, caps, file limits, service area, SLA wording (none promised in v1).

## 14. Tasks to add or adjust (proposal for TASKS.md, CEO applies)

- T-R3-04/05/06: drop "RTL/arabe", 3 languages.
- T-R3-02 inputs: §4 (single writer, atomic transitions, invariants), §5 (snapshot at creation), §9, §10, §12 gaps.
- T-P3-02 inputs: §6 (4 kinds, forbidden-phrase blocklist FR/EN/Wolof, non-removable limits block, no AI on report content); legal-compliance: P9 row, consent split, seller notice, inspector duties.
- T-R3-07 tests: every §4 transition (allowed and forbidden), invariants I1-I4, race (two verifies, two transitions), M1 role × owner × status × document matrix, uniform not-found, upload abuse, EXIF stripped, PDF without remote resources, wording test, switch-off blocks every handler, module-switch refused with unset retention.
