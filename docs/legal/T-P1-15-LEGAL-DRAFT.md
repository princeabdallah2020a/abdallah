# T-P1-15 — Wotoyi legal draft (Senegal launch)

> **DRAFT v0 — not legal advice — must be reviewed by a qualified lawyer in Senegal before any use 👤**
>
> Author: `legal-compliance` agent (an AI agent, **not a lawyer**). Date: 2026-12-15. Task T-P1-15, coach directive D-20261212-3. Scope: Wotoyi only (marketplace + dealer SaaS, Senegal / West Africa).
> Legend: ✅ verified with source · ⚠ assumption / not verified · 👤 human validation required (lawyer, owner, native speaker).
> All sources were accessed on **2026-12-15**. Source IDs [S1]…[S13] are listed in §7.

---

## 0. Summary for the owner (read this first)

1. ✅ Senegal's personal-data law is still **law n° 2008-12 of 25 January 2008**; a reform is being discussed but **no new law was adopted** as of the latest press found (27/03/2026) [S1][S5]. ⚠ Re-check before filing: if a new law passes, formalities may change.
2. ✅ Default rule: every processing must be **declared** to the CDP (art. 18), unless exempted (art. 17) or subject to **prior authorization** (art. 20) [S1].
3. ✅ Art. 20 requires **prior authorization** for processing that involves "un numéro national d'identification ou tout autre identifiant de portée générale" (item 4) and "des données biométriques" (item 5) [S1]. ✅ The Senegalese ECOWAS ID card carries a **NIN** and is a chip card containing biometric data (10 fingerprints taken) [S8]. → ⚠ **Our reading: storing scans of ID cards (SN-15) very likely falls under the authorization regime, not a simple declaration.** 👤 Lawyer to confirm.
4. **Highest risk today:** versions 2.3/2.4 already let dealers upload customer ID documents (SN-15) while **no CDP formality has been filed** (R6 in DECISIONS.md: "Aucune formalité engagée"). ⚠ Risk-reduction option for the owner (not legal advice): keep SN-15 disabled on production sites until the CDP route for it is confirmed and filed.
5. ✅ Transfers outside Senegal (foreign hosting, Anthropic API, Meta/WhatsApp, speech-to-text, analytics) require informing / referring to the CDP **before the first transfer** (law art. 49; decree 2008-721 art. 42) [S1][S3].
6. D7 (which entity operates and collects payments) is still open and blocks the filings: the CDP declaration names the controller (art. 22) [S1]. Options in §3.3.

---

## 1. Risk list for launching in Senegal

| # | Risk | Level | Why | Mitigation (draft) | Status |
|---|---|---|---|---|---|
| L-01 | ID documents (CNI, passport, driving licence) stored by SN-15 without CDP authorization | **High** | Art. 20 items 4–5 (NIN, biometrics) [S1]; CNI has NIN + chip biometrics [S8]; sanctions: warning / formal notice (art. 29), fine 1 M–100 M FCFA (art. 30(2)), interruption/ban in urgent cases (art. 31) [S1] | Authorization request before real use; minimize (mask NIN/MRZ where not needed, see §2.4); keep private storage + access log + retention job (SN-15) | ⚠ legal qualification 👤 |
| L-02 | No CDP declaration filed for the marketplace (accounts, leads, contact forms, WhatsApp assistant, analytics) | **High** | Declaration is the default regime (art. 18) [S1]; CDP is actively inspecting and citing "undeclared processing" (Q3 2026 notice) [S7] | File declarations once D7 is decided (§2.2) | ✅ rule · 👤 filing |
| L-03 | Transfers abroad (hosting, Anthropic, Meta WhatsApp Cloud API, STT provider, payment aggregator, analytics) without prior CDP information | **High** | Art. 49 (adequate protection + inform CDP), art. 51 (CDP may authorize with guarantees) [S1]; decree art. 42 (refer to CDP before first transfer) [S3] | Inventory of recipients/countries; one transfer filing per recipient group (decree art. 43 allows a joint declaration) [S3] | ✅ rule · 👤 |
| L-04 | Controller not established in Senegal (if US LLC operates) | **High** | Art. 2: law applies to a controller not established in Senegal that uses processing means located in Senegal; such a controller "doit désigner un représentant établi sur le territoire sénégalais" [S1] | D7 decision; appoint local representative if foreign entity | ✅ rule · 👤 D7 |
| L-05 | Privacy erase/export incomplete (audit item L2: email-only erase; WhatsApp messages, call logs, webhook payloads, phone-only leads not covered) | **High** | Rights of access (art. 62–63), objection (art. 68), rectification/erasure within **one month, free** (art. 69) [S1] | Fix L2 before R1 (already planned as "central"); procedure + register of requests | ✅ rule · tech fix ⏸ |
| L-06 | Direct marketing (WhatsApp/SMS/email campaigns to buyers) without prior consent | **Medium** | Art. 47 prohibits prospection directe without prior consent; art. 68 free right to object [S1]; law 2008-08 summary: opt-in for unsolicited electronic advertising [S13] | Separate unticked opt-in; unsubscribe in each message | ✅ rule |
| L-07 | Cookies/analytics tags placed without information/consent | **Medium** | Art. 61: users must be informed clearly and completely of the purpose and of the means to object to access/storage on their terminal [S1]. No CDP cookie guideline found ⚠ | Keep SN-18 banner: no non-essential tag before choice; "Refuser" as visible as "Accepter" (⚠ good practice, not a verified Senegal rule) | ✅ art. 61 · ⚠ details |
| L-08 | Misleading listings (mileage, condition, accident history) → buyer claims against the platform | **Medium** | Platform role vs dealer liability must be clear; host liability under law 2008-08 ⚠ article numbers not verified [S12][S13] | CGU: intermediary role, mileage "déclaré par le vendeur", notice-and-takedown | ⚠ 👤 |
| L-09 | Inspection module (R3): guarantee wording | **Medium** | Locked project rule: never guarantee real mileage or absence of accident (DECISIONS.md) | 4-state report wording; no sale before D7 + D11 | 👤 |
| L-10 | Payments collected by an unlicensed entity / wrong entity | **Medium** | Only licensed payment partners (Wave, Orange Money, aggregators) may handle e-money ⚠ BCEAO rules not researched in this task | Collect only through licensed providers' merchant accounts; D7 decides the account holder | ⚠ 👤 |
| L-11 | AI assistant (Claude) answers wrongly about a vehicle/price, or processes personal data beyond purpose | **Medium** | Purpose limitation and minimization (art. 35) [S1] | Disclaimer in chat; no ID documents or sensitive data sent to the AI; logs retention | ✅ art. 35 · ⚠ wording |
| L-12 | Dealers (as controllers of their own customer files) do not file their own CDP formalities | **Medium** | Each controller is responsible (art. 4 definition; art. 18/20) [S1] | DPA clause obliging dealer compliance; onboarding checklist | ⚠ 👤 |
| L-13 | Sensitive data volunteered in free text (WhatsApp, notes, ID documents revealing ethnicity/region?) | **Low** | Art. 40 prohibits processing revealing "l'origine raciale, ethnique ou régionale" etc., subject to exceptions [S1] | Instruct users not to send sensitive data; moderation; ⚠ whether an ID scan "reveals" such data: lawyer | ⚠ 👤 |
| L-14 | Security breach with no notification duty in law but reputational/CDP exposure | **Low** | No breach-notification article in law 2008-12 [S1][S4]; art. 71 security measures still mandatory (access control, traceability, backups) [S1] | Keep incident runbook; notify CDP voluntarily ⚠ (lawyer to decide) | ✅ |
| L-15 | Pending reform of law 2008-12 changes the rules after launch | **Low** | Reform "dans le circuit", not voted (03/2026) [S5] | Re-check every quarter | ✅ |
| L-16 | Trademark "Wotoyi" not registered at OAPI | **Low** (outside this task) | Not researched here ⚠ | Separate task: OAPI search 👤 | ⚠ |

---

## 2. Senegal personal-data law — formalities

### 2.1 Legal framework (✅ unless marked)

| Item | Content | Source |
|---|---|---|
| Law | Loi n° 2008-12 du 25 janvier 2008 portant sur la protection des données à caractère personnel; adopted by the Assemblée nationale on 30/11/2007 and the Sénat on 15/01/2008 | [S1][S2] |
| Implementing decree | Décret n° 2008-721 du 30 juin 2008 portant application de la loi n° 2008-12 | [S3] (secondary reproduction on osiris.sn; ⚠ JO original not fetched) |
| International | Senegal acceded to Council of Europe Convention 108 and its Additional Protocol (transborder flows) on 25/08/2016; in force for Senegal 01/12/2016 | [S11] |
| Reform | Draft law reportedly "dans le circuit", not yet voted (APS, 27/03/2026) | [S5] ⚠ status after 03/2026 not verified |
| Authority | Commission de Protection des Données Personnelles (CDP). Q3 2026 activity: 214 files (139 declarations, 75 authorization requests), 135 receipts, 75 authorizations, 4 refusals, 5 inspections | [S6][S7] |
| CDP website | cdp.sn — ⚠ **the page could not be fetched in this session (access blocked)**; forms, online filing, address, email and phone **not verified** | — 👤 |

### 2.2 Which regime applies — the three regimes

- ✅ **Exemption (art. 17):** personal/domestic use, public registers, non-profit bodies for their members — **does not apply to Wotoyi** [S1].
- ✅ **Declaration (art. 18):** everything not exempted and not under art. 20/21. The CDP issues a **receipt within one month**, extendable once [S1]. Decree art. 24: once the receipt is issued the formalities are complete and processing may start under the declarant's responsibility [S3].
- ✅ **Simplified norms (law art. 19; decree art. 23, 26):** the CDP may publish norms for common processing (decree art. 23 lists HR, access control, schedules, catering, phones) — ⚠ no norm found covering marketplace customers or ID documents [S1][S3].
- ✅ **Authorization (art. 20):** genetic/health research; offences; interconnection of files (art. 54); **national ID number or any other general identifier (item 4)**; **biometric data (item 5)**; public-interest statistics/research. The CDP decides within **two months, extendable once; silence = deemed favorable** (art. 23) [S1].
- ✅ **Content of every filing (art. 22):** includes the identity and address of the controller (or its duly mandated representative), purposes, data, recipients, **retention period** (art. 22(5)), security measures, and planned **transfers to a third country "sous réserve de réciprocité"** [S1].
- ✅ **Filing method (decree art. 27–28):** by the controller or its authorized representative, by registered mail, electronically with acknowledgment, or by hand against a receipt; forms are free unless stated otherwise (art. 26) [S3]. ⚠ Whether the CDP currently runs an online portal and any fee: **not verified** (cdp.sn blocked) 👤.
- ✅ **After filing (decree art. 31):** report changes to the art. 22 information within **15 working days**; report the end of a processing within **one month** [S3].

### 2.3 Wotoyi processing map → proposed formality (⚠ proposal, 👤 lawyer to confirm)

| # | Processing | Controller (see §3) | Proposed regime | Notes |
|---|---|---|---|---|
| P1 | Marketplace accounts (buyers, dealer staff), listings, favorites | Platform operator | Declaration (art. 18) | — |
| P2 | Contact forms / leads sent to dealers, contact measurement | Platform operator (collection) + dealer (once received) | Declaration | Leads transmitted to dealers = recipients to name in filing |
| P3 | WhatsApp & voice AI assistant (Meta Cloud API, Claude, speech-to-text), conversation logs, call logs | Platform operator (public assistant); dealer for its own team/CRM use ⚠ | Declaration + **transfer filing** | Voice recordings: ⚠ is a voice "biometric"? Only if used for identification — Wotoyi does not → lawyer to confirm |
| P4 | Cookies / analytics tags (SN-18 banner) | Platform operator | Covered in P1 declaration ⚠ + art. 61 information | Name analytics providers + countries |
| P5 | Dealer sign-up, KYB documents, subscription billing (manual/mobile money) | Platform operator | Declaration | Payment provider = recipient; ⚠ manager ID copy at dealer sign-up would bring art. 20 back in |
| P6 | **Customer ID documents uploaded by dealers on rentals/sales (SN-15)** | **Dealer** (controller); platform = processor | **Authorization (art. 20 items 4–5)** ⚠ | Filed by each dealer? or a model file prepared by the platform? 👤 key question |
| P7 | Dealer CRM (customers, rentals, sales) on dealer sites | Dealer; platform = processor | Declaration (by dealer) | — |
| P8 | Transfers outside Senegal (all of the above) | Each controller | Art. 49 information + decree art. 42 referral before first transfer; art. 51 authorization if destination lacks adequate protection | Decree art. 44: CDP publishes a list of adequate states — ⚠ list not found |

### 2.4 ID documents (SN-15) — specific points

- ✅ Facts: the CNI CEDEAO shows a NIN on the back; 10 fingerprints are captured; parents' names are stored on the chip (décret n° 2016-1536, JO, via [S8]); loi n° 2016-09 creates a card "réalisée à partir de données biométriques" [S9]; PRADO lists biographic data and face photo [S10].
- ⚠ Our reading: a **scan** stores the printed NIN (→ art. 20 item 4) but not the chip's fingerprints. Whether a scanned face photo is "biometric data" under art. 20 item 5 is **unclear** 👤.
- ⚠ Passports and driving licences: their numbers may be "identifiant de portée générale" — not verified 👤.
- Proposed controls to describe in the authorization request (✅ existing in SN-15 per task board; ⏸ not re-tested by this agent): private storage outside the web root, access log per view/download, automatic retention job.
- ⚠ Additional minimization to consider: (a) let the dealer record only document type + number + expiry when a scan is not needed; (b) mask the NIN on the stored image where the business purpose allows; (c) never send ID images to the AI assistant or WhatsApp; (d) retention = end of contract + a short period justified by the dealer's legal/claims needs (art. 35, 72 — no fixed duration in the law) [S1] 👤.

### 2.5 Transfers abroad

- ✅ Art. 49: transfer only if the destination state ensures a sufficient level of protection; controller informs the CDP beforehand [S1]. ✅ Art. 50: exceptions (occasional, non-massive with express consent; contract; legal claims; vital interest) [S1]. ✅ Art. 51: CDP may authorize transfers to a non-adequate state if sufficient guarantees are given [S1]. ✅ DLA Piper also notes that, in any case, the controller must inform the CDP before transferring [S4].
- ⚠ Our reading: Wotoyi's transfers (hosting, Anthropic API, Meta, STT, analytics, payment aggregator) are **systematic**, so the art. 50 "occasional" exception does not fit; plan for the art. 49/51 route with contractual guarantees (provider DPAs). 👤
- Recipient inventory to complete (👤 owner): hosting provider + country; Anthropic (Claude API); Meta (WhatsApp Cloud API); speech-to-text provider; email/SMS provider; analytics provider; payment aggregator (Wave / Orange Money / PayDunya / CinetPay / PayTech — whichever is chosen); backup storage.

### 2.6 Exact CDP steps (draft checklist)

| Step | Action | Basis | Status |
|---|---|---|---|
| 1 | Owner decides D7 (which entity is controller); if foreign entity, appoint a representative established in Senegal | Art. 2, art. 22 [S1] | 👤 |
| 2 | Build the processing register (P1–P8 above) with purposes, data, recipients, retention, security, transfers | Art. 22 [S1] | ⚠ draft above |
| 3 | Obtain the CDP's current forms and filing channel (online or paper), confirm fees (decree: free unless stated) | Decree art. 26–28 [S3] | ⚠ cdp.sn not fetched 👤 |
| 4 | File **declarations** for P1–P5 (receipt within 1 month, +1 extension) | Art. 18 [S1]; decree art. 24 [S3] | 👤 |
| 5 | File **authorization request** for P6 (ID documents) — model file for dealers or per dealer (👤 decide) | Art. 20, 23 [S1] | 👤 |
| 6 | File the **transfer referral** before the first transfer; request art. 51 authorization where needed | Art. 49–51 [S1]; decree art. 42–43 [S3] | 👤 |
| 7 | Publish privacy notice + consent texts (§4) before going live | Art. 58, 61 [S1] | draft §4 |
| 8 | Keep CDP updated: changes within 15 working days; end of processing within 1 month | Decree art. 31 [S3] | — |
| 9 | Staff confidentiality undertakings in writing; processor contracts in writing | Art. 70, 39 [S1] | draft §4.4 |

---

## 3. Roles: controller vs processor, and D7

### 3.1 Definitions (✅ [S1])
- Responsable du traitement: the person/body that, **alone or jointly**, decides to collect and process data and determines its purposes (art. 4).
- Sous-traitant: processes data **on behalf of** the controller (art. 4).
- Art. 39: controller must choose a processor with sufficient guarantees; a **written contract** binds the processor to act only on instructions; art. 70: the contract sets security and confidentiality duties; art. 52: persons acting under them process only on instruction.

### 3.2 Proposed role split (⚠ 👤)

| Data | Platform operator | Dealer |
|---|---|---|
| Marketplace accounts, public catalog, contact forms collected on wotoyi site, public AI assistant, analytics | **Controller** | — |
| Lead once delivered to the dealer | Controller of the transmission | **Separate controller** for its follow-up |
| Dealer site CRM, rentals, sales, **customer ID documents (SN-15)** | **Processor** (hosts and operates the SaaS on the dealer's instructions) | **Controller** |
| Dealer team using the AI assistant on its CRM via WhatsApp | Processor ⚠ | Controller |
| Hosting, Anthropic, Meta, STT, email/SMS | They are **sub-processors** of the platform (for dealer data) or processors (for platform data) | — |
| Dealer subscription billing | Controller | — |

⚠ If the platform uses dealer CRM data for its own purposes (cross-dealer statistics, product improvement, marketing), it becomes a controller for that use — avoid or declare.

### 3.3 D7 — which entity operates and collects payments (options, not advice 👤)

| Option | Pros | Cons / open points |
|---|---|---|
| A. Existing **US LLC** operates and collects | Already exists; no new set-up cost; foreign payment processors may be easier | Art. 2: must appoint a **representative established in Senegal** [S1]; local mobile-money merchant accounts may require a local entity ⚠; tax on Senegal-sourced revenue / permanent establishment ⚠; enforcement of CGU against Senegalese users; CDP files in the name of a foreign entity |
| B. **Senegalese company** (e.g. SARL/SAS ⚠) operates and collects | Local controller and contracting party; local merchant accounts; simpler CDP relationship; trust with dealers | Set-up time and cost ⚠ not researched; local tax/accounting obligations; who owns IP (licence from LLC?) |
| C. Hybrid: Senegalese entity operates + collects; US LLC owns software/brand and licenses it | Separates IP from local operations | Inter-company contract + transfer pricing ⚠; two sets of compliance |
| D. US LLC operates now, migrate to B/C at a trigger (e.g. N paying dealers) | Fast start | Two CDP filing rounds (controller change = filing update within 15 working days, decree art. 31 [S3]); contract novation with dealers |

👤 Needed: Senegalese business lawyer + accountant (tax), and the owner's decision.

---

## 4. Draft clauses (French) — for lawyer review

> Placeholders: `[ENTITÉ]`, `[ADRESSE]`, `[RCCM/NINEA]`, `[EMAIL_DPO]`, `[TÉLÉPHONE]`, `[REPRÉSENTANT AU SÉNÉGAL]`, `[DURÉE]` — to fill after D7. 👤 All Wolof versions: to be written and validated by a **native speaker** 👤 (not written here). EN version after the French text is validated; Wolof 👤 native speaker.

### 4.1 CGU — plan et clauses clés

**Plan (outline):**
1. Objet et acceptation · 2. Définitions (Plateforme, Utilisateur, Acheteur, Professionnel/Concessionnaire, Annonce, Services SaaS) · 3. Identification de l'éditeur (mentions légales — ⚠ contenu exigé par la loi 2008-08 à vérifier [S12][S13]) · 4. Rôle de Wotoyi (intermédiaire) · 5. Comptes et sécurité · 6. Annonces : contenu et responsabilité · 7. Kilométrage et informations sur les véhicules · 8. Absence de garantie · 9. Contenus interdits et signalement · 10. Assistant IA et WhatsApp · 11. Abonnements professionnels et paiement (renvoi aux conditions SaaS) · 12. Propriété intellectuelle · 13. Données personnelles (renvoi à la politique) · 14. Responsabilité · 15. Suspension et résiliation · 16. Modification des CGU · 17. Droit applicable et litiges (👤 D7) · 18. Contact.

**Art. 4 — Rôle de Wotoyi**
> Wotoyi est une plateforme de mise en relation entre des acheteurs ou locataires et des professionnels de l'automobile (ci-après « les Professionnels »). Wotoyi n'est ni le vendeur, ni le loueur, ni le mandataire des véhicules présentés. Les contrats de vente ou de location sont conclus directement entre l'Utilisateur et le Professionnel, sous la seule responsabilité de ce dernier. Wotoyi n'intervient pas dans la négociation, la conclusion ou l'exécution de ces contrats, sauf mention contraire expresse pour un service identifié (par exemple un service d'inspection, régi par ses propres conditions).

**Art. 6 — Annonces**
> Chaque annonce est rédigée et publiée par le Professionnel, qui garantit l'exactitude, la sincérité et la licéité des informations, photos et prix qu'elle contient, ainsi que son droit de proposer le véhicule à la vente ou à la location. Wotoyi ne vérifie pas systématiquement le contenu des annonces. Wotoyi peut retirer ou suspendre sans préavis toute annonce manifestement illicite, trompeuse ou signalée comme telle, et suspendre le compte du Professionnel concerné.

**Art. 7 — Kilométrage et informations sur les véhicules**
> Le kilométrage affiché est **celui déclaré par le vendeur**. Il n'est ni vérifié ni garanti par Wotoyi, sauf mention expresse dans un rapport d'inspection, qui ne garantit ni le kilométrage réel ni l'absence d'accident ⚠ 👤. Il en va de même pour l'historique, l'état, les équipements, l'absence d'accident et toute autre caractéristique du véhicule. Nous recommandons à l'Utilisateur de faire examiner le véhicule et de vérifier ses documents avant tout engagement.

**Art. 8 — Absence de garantie**
> Wotoyi ne garantit ni la disponibilité des véhicules, ni l'exactitude des annonces, ni la conclusion d'une transaction, ni la solvabilité ou la bonne foi des Utilisateurs et des Professionnels. Le service est fourni « en l'état », dans la limite permise par la loi applicable.

**Art. 9 — Signalement**
> Tout Utilisateur peut signaler une annonce ou un contenu qu'il estime illicite ou trompeur au moyen du bouton « Signaler » ou à l'adresse `[EMAIL]`. Wotoyi examine les signalements dans les meilleurs délais et retire promptement les contenus manifestement illicites. ⚠ (régime de responsabilité de l'hébergeur — loi 2008-08 — articles à vérifier 👤)

**Art. 10 — Assistant IA et WhatsApp**
> L'assistant de Wotoyi (site et WhatsApp) est un outil automatisé fondé sur l'intelligence artificielle. Ses réponses sont fournies à titre indicatif et peuvent contenir des erreurs ; seules font foi les informations confirmées par le Professionnel. N'envoyez pas de pièces d'identité, de données de santé ni d'autres données sensibles à l'assistant.

**Art. 14 — Responsabilité**
> La responsabilité de Wotoyi ne peut être engagée qu'en cas de faute prouvée qui lui est directement imputable. Wotoyi n'est pas responsable des dommages résultant des annonces, du comportement des Utilisateurs ou des Professionnels, ou des transactions conclues entre eux. ⚠ Clauses limitatives : validité au regard du droit sénégalais de la consommation à vérifier 👤.

**Art. 17 — Droit applicable**
> Les présentes CGU sont régies par le droit sénégalais. `[Juridiction compétente à définir après D7 👤]`.

### 4.2 Politique de confidentialité (projet)

**1. Qui sommes-nous ?**
> Le responsable du traitement des données collectées sur wotoyi `[domaine]` est `[ENTITÉ]`, `[forme]`, `[ADRESSE]`, `[RCCM/NINEA]`. `[Si entité étrangère : notre représentant au Sénégal est [REPRÉSENTANT AU SÉNÉGAL], conformément à l'article 2 de la loi n° 2008-12.]` Contact : `[EMAIL_DPO]`, `[TÉLÉPHONE]`.
>
> Lorsque vous traitez directement avec un Professionnel (vente, location, dossier client), ce Professionnel est responsable du traitement de vos données ; Wotoyi agit alors comme son prestataire technique (sous-traitant).

**2. Données collectées, finalités, bases légales et durées**

| Données | Finalité | Base légale (loi 2008-12, art. 33) | Durée de conservation ⚠ (à valider 👤) |
|---|---|---|---|
| Compte : nom, téléphone, e-mail, mot de passe (chiffré) | Gérer votre compte | Exécution du contrat (CGU) | Durée du compte + `[12 mois]` |
| Demande de contact / formulaire : nom, téléphone, e-mail, message, véhicule concerné | Transmettre votre demande au Professionnel et suivre la mise en relation | Votre consentement / mesures précontractuelles à votre demande | `[24 mois]` après le dernier échange |
| Messages WhatsApp et conversations avec l'assistant IA (texte, notes vocales transcrites) | Répondre à vos questions, transmettre votre demande | Consentement / mesures précontractuelles | `[12 mois]` ; enregistrements vocaux : `[30 jours]` |
| Données de navigation, cookies, mesure d'audience | Fonctionnement du site ; statistiques (avec votre accord) | Nécessité technique ; consentement pour les cookies non essentiels (art. 61) | `[13 mois]` maximum ⚠ |
| Professionnels : identité du gérant, coordonnées, documents de l'entreprise, facturation | Inscription, vérification, abonnement, facturation | Contrat ; obligations légales comptables | Durée du contrat + `[durée légale comptable ⚠]` |
| Messages promotionnels | Vous informer de nouvelles offres | Consentement préalable (art. 47) | Jusqu'au retrait du consentement |

> Adresse IP : nous ne conservons qu'une empreinte cryptographique (non réversible) de votre adresse IP, à des fins de sécurité. *(source : 04-security.md « salted HMAC » — ⚠ 👤 technical claim to verify against SN-15 / the code before publication (QA/dev))*

**3. Destinataires**
> Vos données sont accessibles à notre personnel habilité, tenu à la confidentialité ; au Professionnel que vous contactez ; à nos prestataires techniques : hébergement (`[nom, pays]`), messagerie WhatsApp (Meta Platforms, `[pays]`), assistant IA (Anthropic, États-Unis ⚠ à confirmer selon contrat), transcription vocale (`[nom, pays]`), envoi d'e-mails/SMS (`[nom, pays]`), mesure d'audience (`[nom, pays]`), paiement (`[prestataire agréé]`). Nous ne vendons pas vos données.

**4. Transferts hors du Sénégal**
> Certains de nos prestataires sont situés hors du Sénégal (`[liste des pays]`). Ces transferts sont effectués conformément aux articles 49 à 51 de la loi n° 2008-12, après information de la Commission de Protection des Données Personnelles (CDP) et sous des garanties contractuelles appropriées. Vous pouvez obtenir des informations sur ces garanties en nous écrivant à `[EMAIL_DPO]`.

**5. Vos droits**
> Conformément à la loi n° 2008-12, vous pouvez : accéder à vos données et en obtenir copie (art. 62 et 63) ; demander leur rectification, leur mise à jour, leur verrouillage ou leur suppression (art. 69) ; vous opposer, pour des motifs légitimes, à leur traitement, et vous opposer gratuitement et sans motif à leur utilisation à des fins de prospection (art. 68) ; retirer votre consentement à tout moment. Écrivez à `[EMAIL_DPO]` ou via `[formulaire]`. Les demandes de rectification, de mise à jour, de verrouillage ou de suppression sont traitées gratuitement dans un délai d'**un mois** (art. 69). Nous répondons aux autres demandes (accès, opposition) dans le même délai d'un mois *(⚠ engagement volontaire de Wotoyi (art. 62–63 ne fixent pas de délai))*. Si votre demande concerne un dossier tenu par un Professionnel (location, vente), nous la lui transmettons et l'aidons à y répondre.
>
> Vous pouvez également saisir la **Commission de Protection des Données Personnelles (CDP)** : `[adresse, site, e-mail — à vérifier sur cdp.sn 👤]`.

**6. Sécurité**
> Nous appliquons des mesures de sécurité adaptées (contrôle des accès, traçabilité des consultations, chiffrement des communications, sauvegardes), conformément aux articles 70 et 71 de la loi n° 2008-12.

**7. Cookies**
> Les cookies strictement nécessaires au fonctionnement du site sont déposés sans votre accord. Les cookies de mesure d'audience ou de marketing ne sont déposés qu'après votre choix dans le bandeau. Vous pouvez modifier ce choix à tout moment via le lien « Gérer les cookies » en bas de page.

**8. Mineurs** — ⚠ âge minimum à définir 👤. **9. Modifications** — date de mise à jour affichée en tête.

### 4.3 Textes de consentement (formulaires)

**(a) Formulaire de contact / bouton WhatsApp** (case non pré-cochée pour la prospection ; information sous le bouton)
> En envoyant ce message, vous acceptez que Wotoyi transmette vos coordonnées et votre demande au professionnel qui propose ce véhicule, afin qu'il vous recontacte. Vos messages peuvent être traités par un assistant automatisé (IA) et par des prestataires situés hors du Sénégal. Ne transmettez pas de pièce d'identité par ce canal. En savoir plus : [Politique de confidentialité].
>
> ☐ J'accepte de recevoir des offres et actualités de Wotoyi par WhatsApp, SMS ou e-mail. Je peux me désinscrire à tout moment.

**(b) Inscription professionnel (concessionnaire)**
> ☐ J'ai lu et j'accepte les [Conditions générales d'utilisation], les [Conditions du service professionnel] et l'[Accord de traitement des données]. *(obligatoire)*
>
> ☐ Je certifie être habilité à engager l'entreprise `[nom]` et que les informations fournies sont exactes. *(obligatoire)*
>
> ☐ En tant que responsable du traitement des données de mes clients, je m'engage à accomplir les formalités requises auprès de la CDP, notamment pour la collecte de pièces d'identité. *(obligatoire — ⚠ 👤 selon la voie retenue en §2.6 étape 5)*
>
> ☐ J'accepte de recevoir des informations commerciales de Wotoyi. *(facultatif)*

**(c) Téléversement d'une pièce d'identité (SN-15) — texte affiché au client par le Professionnel** (information + attestation ; base légale à confirmer 👤 : contrat vs consentement)
> Pour établir votre contrat de `[location/vente]`, `[NOM DU PROFESSIONNEL]` (responsable du traitement) conserve une copie de votre `[carte d'identité / passeport / permis de conduire]`. Cette copie est stockée de manière sécurisée, consultable uniquement par le personnel habilité (chaque consultation est enregistrée), et supprimée automatiquement `[DURÉE]` après la fin du contrat. Elle n'est jamais transmise à un assistant IA ni publiée. *(⚠ 👤 technical claim to verify against SN-15 / the code before publication (QA/dev) — journal des consultations, suppression automatique, non-transmission à l'IA)* Vous pouvez y accéder, la faire rectifier ou supprimer en contactant `[contact du Professionnel]`. Traitement autorisé par la CDP : `[n° d'autorisation — 👤 à obtenir]`.
>
> ☐ J'ai été informé(e) de ces conditions et j'accepte la conservation de la copie de ma pièce d'identité pour la durée indiquée.

> Interface professionnel (avant upload) : « Ne téléversez une pièce d'identité que si elle est nécessaire au contrat. Masquez le numéro national d'identification lorsqu'il n'est pas requis. »

**(d) Bandeau cookies (SN-18) — texte court**
> Wotoyi utilise des cookies nécessaires au fonctionnement du site et, avec votre accord, des cookies de mesure d'audience pour améliorer nos services. [Accepter] [Refuser] [Personnaliser] — [En savoir plus]

### 4.4 Accord de traitement des données (Wotoyi ↔ Professionnel) — plan et clauses

**Plan :** 1. Objet et rôles · 2. Description des traitements (annexe 1 : catégories de personnes, données, finalités, durée) · 3. Instructions documentées · 4. Confidentialité du personnel · 5. Sécurité (annexe 2) · 6. Sous-traitants ultérieurs (annexe 3 : liste et pays) · 7. Transferts hors du Sénégal · 8. Assistance aux droits des personnes · 9. Pièces d'identité (clauses spécifiques) · 10. Incidents de sécurité · 11. Sort des données en fin de contrat · 12. Audit · 13. Obligations du Professionnel (formalités CDP) · 14. Responsabilité · 15. Durée.

**Art. 1 — Rôles**
> Pour les données de ses clients et prospects traitées au moyen des Services SaaS (fichier clients, locations, ventes, pièces d'identité), le Professionnel est responsable du traitement et Wotoyi est son sous-traitant au sens de l'article 4 de la loi n° 2008-12. Wotoyi traite ces données uniquement sur instruction documentée du Professionnel, conformément à l'article 39 de cette loi, et ne les utilise pas pour ses propres finalités.

**Art. 5 — Sécurité et confidentialité**
> Wotoyi met en œuvre les mesures décrites en annexe 2, notamment : contrôle des accès, traçabilité des consultations, stockage privé des documents, sauvegardes, sécurité des transmissions (art. 71). Les personnes autorisées à traiter les données sont soumises à un engagement écrit de confidentialité (art. 70).

**Art. 6 — Sous-traitants ultérieurs**
> Le Professionnel autorise Wotoyi à recourir aux sous-traitants listés en annexe 3. Wotoyi informe le Professionnel de tout ajout ou remplacement au moins `[30]` jours à l'avance ; le Professionnel peut s'y opposer pour un motif légitime et, à défaut d'accord, résilier les Services. Wotoyi impose à chaque sous-traitant ultérieur des obligations de sécurité et de confidentialité au moins équivalentes. *(⚠ valeurs indicatives, non sourcées 👤)*

**Art. 7 — Transferts**
> Les transferts hors du Sénégal sont limités à ceux listés en annexe 3. Wotoyi fournit au Professionnel les informations nécessaires à ses formalités auprès de la CDP (art. 49 à 51 de la loi ; art. 42 du décret n° 2008-721).

**Art. 9 — Pièces d'identité**
> Le Professionnel s'engage à ne collecter une pièce d'identité que lorsque cela est nécessaire au contrat, à informer le client, à obtenir l'autorisation de la CDP requise et à paramétrer une durée de conservation. Wotoyi stocke ces documents dans un espace privé, journalise chaque consultation et les supprime automatiquement à l'échéance paramétrée. Wotoyi n'envoie jamais ces documents à un service d'intelligence artificielle. *(⚠ 👤 technical claim to verify against SN-15 / the code before publication (QA/dev))*

**Art. 11 — Fin du contrat**
> À la fin des Services, Wotoyi met à disposition du Professionnel un export de ses données pendant `[30]` jours, puis les supprime, y compris des sauvegardes dans un délai de `[90]` jours, sauf obligation légale de conservation. *(⚠ valeurs indicatives, non sourcées 👤)*

**Art. 13 — Obligations du Professionnel**
> Le Professionnel accomplit, en tant que responsable du traitement, les formalités prévues par la loi n° 2008-12 (déclaration ou autorisation), informe ses clients et répond à leurs demandes d'exercice de droits avec l'assistance de Wotoyi.

---

## 5. Points for a lawyer 👤

1. Is storing a **scan** of a CNI / passport / driving licence a processing "portant sur un numéro national d'identification ou tout autre identifiant de portée générale" (art. 20-4) and/or of "données biométriques" (art. 20-5)? Does masking the NIN change the regime?
2. For SN-15: must **each dealer** file its own authorization, or can the platform file a model/joint request? Can the platform (processor) file on dealers' behalf as "représentant dûment mandaté" (art. 22)?
3. Should dealers stop using SN-15 in production until the authorization is granted? What exposure exists for uploads already made by 2.3/2.4 users?
4. D7: US LLC vs Senegalese entity vs hybrid — data-protection (art. 2 representative), tax, payments, contract enforcement. Who signs CDP filings?
5. Transfers: is the art. 51 authorization route required for the USA (Anthropic, Meta) and the hosting country? Does the CDP publish a list of adequate states (decree art. 44)? Which contractual guarantees does the CDP accept?
6. Current CDP practice: online filing portal, forms, fees, real processing times, CDP contact details (cdp.sn could not be checked).
7. Legal basis for ID copies on rentals: contract necessity vs consent; retention durations for rental/sale files (civil, tax, police/insurance needs).
8. Law 2008-08 (electronic transactions): mandatory legal notices (mentions légales), hosting-provider liability regime, online contract formation rules — exact articles.
9. Consumer-protection law applicable to the marketplace and to limitation-of-liability clauses (Senegal and UEMOA/ECOWAS texts) — not researched here.
10. Minimum age for accounts; validity of electronic acceptance (checkboxes) as proof.
11. Voice notes / calls: any specific rule on recording calls and voice transcription; is voice data "biometric" when not used for identification?
12. Breach handling: no notification duty in law 2008-12 — should we notify the CDP voluntarily?
13. Status of the **reform of law 2008-12** at filing time.
14. Payments: which BCEAO/e-money rules apply to collecting dealer subscriptions via Wave/Orange Money/aggregators, and which entity can hold the merchant account.
15. OAPI trademark search and filing for "Wotoyi" (separate task).
16. Wolof (and other language) versions of CGU, privacy policy and consent texts: native-speaker translation + legal check 👤.

---

## 6. Evidence status

- ✅ Verified on primary/official text: law 2008-12 articles cited (WIPO Lex reproduction of the official text) [S1]; décret 2016-1536 (JO printout) [S8]; loi 2016-09 [S9]; Convention 108 accession [S11].
- ✅ Verified on secondary sources: decree 2008-721 articles [S3]; DLA Piper summary [S4]; press on reform and CDP activity [S5][S6][S7]; law 2008-08 summary [S13].
- ⚠ Not verified (access blocked in this session): **cdp.sn** (forms, portal, fees, contact) and the full PDF of law 2008-08 on WIPO.
- ⚠ Criminal penalties: DLA Piper reports 1–7 years' imprisonment and fines of 500,000–10,000,000 FCFA [S4]; law 2008-12 art. 75 refers to the Penal Code and cybercrime law [S1] — exact Penal Code articles not verified.
- Not re-tested by this agent: SN-15 / SN-18 behavior (code 2.4.0-sn not in the repo).

## 7. Sources (all accessed 2026-12-15)

- [S1] Loi n° 2008-12 du 25 janvier 2008 (text, WIPO Lex): https://www.wipo.int/wipolex/edocs/lexdocs/laws/fr/sn/sn009fr.pdf
- [S2] Vie-publique.sn, Loi sur la protection des données à caractère personnel: https://www.vie-publique.sn/documents/438/loi-protection-donnees-a-caractere-personnel
- [S3] Décret n° 2008-721 du 30 juin 2008 (OSIRIS reproduction): https://osiris.sn/Decret-no-2008-721-du-30-juin-2008.html
- [S4] DLA Piper, Data Protection in Senegal: https://www.dlapiperdataprotection.com/?c=SN&t=law
- [S5] APS via AllAfrica, 27/03/2026, reform of the law: https://fr.allafrica.com/stories/202603280054.html
- [S6] AllAfrica, 20/11/2026, CDP Q3 2026 activity: https://fr.allafrica.com/stories/202611210111.html
- [S7] OSIRIS, 24/11/2026, CDP quarterly notice n° 03-2026: https://www.osiris.sn/donnees-personnelles-au-pays-la-cdp-resserre-l-etau-sur-la-conformite-des.html
- [S8] Décret n° 2016-1536 du 29 septembre 2016 (JO printout, hosted by ICNL): https://www.icnl.org/wp-content/uploads/Senegal_biometric.pdf
- [S9] Loi n° 2016-09 instituant une carte d'identité biométrique CEDEAO (hosted by WHO): https://extranet.who.int/cpcd/sites/default/files/public_file_repository/SEN_Senegal_Loi-No-2016-09-instituant-une-carte-d_identite_-biometrique-CEDEAO_2016.pdf
- [S10] Council of the EU, PRADO, Senegal ID card SEN-BO-03001: https://www.consilium.europa.eu/prado/FR/SEN-BO-03001/index.html
- [S11] Council of Europe, Senegal accedes to Convention 108: https://www.coe.int/web/portal/news-2016/-/asset_publisher/StEVosr24HJ2/content/senegal-becomes-the-50th-state-to-accede-to-the-data-protection-convention-convention-108-
- [S12] WIPO Lex, Loi n° 2008-08 sur les transactions électroniques (record): https://www.wipo.int/wipolex/en/legislation/details/10283
- [S13] Vie-publique.sn, Loi n° 2008-08 (summary): https://www.vie-publique.sn/documents/7877/loi-n-2008-08-du-25-janvier-2008-sur-les-transactions-electroniques
- Blocked / not verified: https://www.cdp.sn · https://www.wipo.int/wipolex/edocs/lexdocs/laws/fr/sn/sn012fr.pdf
- Internal: /home/claude/wotoyi/DECISIONS.md (R6, D7, Q4), /home/claude/wotoyi/docs/04-security.md, /home/claude/wotoyi/docs/SECURITY-AUDIT-2026-11-16.md (L2), /home/claude/wotoyi/docs/05-external-services.md, /home/claude/wotoyi/docs/07-whatsapp-and-voice.md
