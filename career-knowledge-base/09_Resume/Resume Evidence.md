# Resume Evidence

Product: SwitchPe One (Aye Finance)

---

## Entry 1: Product Ownership & Platform Scale-Up

**Resume Bullet (draft):**
Owned SwitchPe One, a B2B supply chain financing (BNPL) product, end-to-end — scaling it from a single-vertical, single-industry launch to a 3-vertical platform (Distributor–Retailer, Super Stockist–Sub-Distributor, Partnership) across 5+ industries, driving ₹200+ Cr in disbursements.

**Business Context:** Aye Finance needed a new digital lending rail to serve distributors/retailers with immediate, no-recourse working capital financing — hired specifically to build and lead this product.

**Project:** SwitchPe One (product notes V1 → V3, Jan 2023 – Jun 2025)

**Contribution:** Sole product owner across the full lifecycle — product notes, credit policy inputs, pricing/subvention matrices, billing logic, and platform expansion into new verticals and buyer segments.

**Metrics:** ₹200+ Cr disbursements; 5+ industries; 3 supply chain verticals; expected terminal credit loss held at ~4% target through scale-up. *(Additional metrics — GMV, buyer/seller counts, growth rate — TBD)*

**Evidence:** Signed Product Notes V1/V2/V3; SwitchPe Process Document; switchpe.com

**Interview Story:** *(TBD — draft a STAR-format narrative once outcome metrics are filled in)*

---

## Entry 2: Anchor-Led Expansion Program

**Resume Bullet (draft):**
Led a 5-workstream product initiative to enable an anchor-led (corporate partnership) go-to-market model — including a dynamic cashback engine, staggered interest rates, an overhauled billing/collections model, and bulk partner-triggered transactions — reducing checkout friction and unlocking institutional-grade partnerships.

**Business Context:** As SwitchPe moved from general-trade distributor relationships toward deeper corporate/anchor partnerships (e.g., Mars, Jumbotail), the existing product logic (fixed cashback, flat interest, slow tiered billing, buyer-confirmed transactions) couldn't support institutional-scale, high-volume partners. Anchor onboarding had until now been manual and bespoke per partner.

**Project:** Anchor Configuration + 4 supporting workstreams (Cashback Structure, Staggered Interest Rate, Company-to-DB Model, Partner-Triggered Transactions) — all initiated May–Jun 2026, currently in build

**Contribution:** Authored all 5 project proposals used to align Business, Credit, Legal, and Compliance teams; wrote the Anchor Configuration PRD defining the TMS data model (Partners, PartnerDistributorDetails, AnchorDistributorDetails, Companies tables) and onboarding flow. Sequenced Anchor Configuration as the capstone project, built only after the other 4 workstreams established the underlying product mechanics it needed. Grounded the initiative in real precedent — manually onboarded anchors Mars and Jumbotail — to design a structure that would scale that motion.

**Metrics:** *(TBD — not yet launched as of Jul 2026; once live, target GMV lift, partner onboarding time reduction vs. manual Mars/Jumbotail onboarding, cashback redemption shift, retention impact)*

**Evidence:** 4 Project Proposal docs; Anchor Configurations PRD V1; Asana project history (created 14 May – 23 Jun 2026); Figma designs

**Interview Story:** *(TBD)*

---

## Entry 3: Org & Function Building

**Resume Bullet (draft):**
Built the operational backbone for a new product line from scratch — hiring and standing up a 2-person Product team, a 2-person Operations team, and a 4-person Support & Training function, while personally running initial Compliance audits, Customer Service, and MoEngage marketing automation setup before handing off to dedicated functional leads.

**Business Context:** As the first/founding PM on SwitchPe, needed to build out the supporting functions before the product could operate at scale, ahead of hiring dedicated functional leaders.

**Project:** SwitchPe org build-out (parallel to product development)

**Contribution:** Hired 2 Product Managers; set up Operations team (2); set up Product Support & Training team (4: 1 manager + 3 officers); ran self-driven product audit & compliance handling; initial Customer Service setup; initial MoEngage setup.

**Metrics:** *(TBD — team size at handoff, time-to-hire, support SLAs achieved)*

**Evidence:** *(TBD — org chart, hiring records, Asana)*

**Interview Story:** *(TBD — this is a strong "beyond the product" leadership story worth developing for PM/Senior PM interviews)*

---

## Entry 4: Systems Integration & Compliance Ownership

**Resume Bullet (draft):**
Owned end-to-end integration between SwitchPe's onboarding/servicing stack and Aye Finance's core Loan Origination System (LOS) — including KYC/BRW (business rule workflow) logic, Aadhaar/Digilocker verification, NACH mandate handling, and industry/payload mapping — while also driving recurring VAPT (security audit) remediation and buyer credit underwriting changes (e.g., GST-based co-applicant requirements, Type A/B credit-limit capping).

**Business Context:** SwitchPe's product decisions (buyer segmentation, billing, credit periods) all had to reconcile with Aye Finance's core lending infrastructure (LOS) and regulatory/security requirements — this integration layer was foundational but largely invisible in the product notes.

**Project:** Ongoing LOS integration workstream (evident across ~9 Asana projects: Backend, LOS, Portal, SwitchPe-Retailer/Distributor/BDE/iOS, Partnership, Bugs) alongside the Co-Applicant Module and recurring VAPT remediation cycles (most recently Jun 2026).

**Contribution:** Defined LOS payloads for distributor/retailer onboarding, KYC flags, and BRW logic; drove GST-based authentication and co-applicant requirements for Type B buyers; ran quarterly VAPT pointer remediation across the Distributor Portal, Saarthi App, and Partner Portal.

**Metrics:** *(TBD)*

**Evidence:** Asana (Backend, LOS, Portal, Bugs projects)

**Interview Story:** *(TBD — this is a good "product + technical fluency" story to have ready, since it shows you operating comfortably at the systems/compliance layer, not just the customer-facing product layer)*

---

## Entry 5: Partnership Platform — Configurable Product Engine (Foundational)

**Resume Bullet (draft):**
Designed and shipped the configurable product engine underlying SwitchPe's Partnership vertical in 2023 — making 8 core product parameters (interest-free period, interest rate, disbursement logic, fees, billing logic, transaction capping, cashback rate) configurable per partner — which became the foundation every subsequent anchor partnership (Jumbotail, Mars) was built on without further core rebuilds.

**Business Context:** Modern-trade and e-commerce anchor partners each negotiate distinct commercial terms; a single global product configuration couldn't support that without constant code changes per partner.

**Project:** Partnership Model — Product Construct Changes (Jul 2023)

**Contribution:** Defined which parameters needed to be configurable, designed the backend table structure and validations, and sequenced this ahead of any specific partner signing — a bet on configurability that paid off when Jumbotail (2024) and Mars (2025) onboarded onto the same architecture.

**Metrics:** *(TBD — e.g., time-to-onboard reduction for Jumbotail/Mars vs. what a bespoke build would have taken)*

**Evidence:** Asana (Partnership project, created 25 Jul 2023)

**Interview Story:** A strong "technical foresight" story — investing in configurability before demand existed for it, which then quietly enabled two major partner launches and, eventually, the entire 2026 anchor-led expansion.

---

## Entry 6: Incident Response — E-Sign Duplicate Agreement Bug

**Resume Bullet (draft):**
Diagnosed and resolved a production e-sign defect causing incorrectly blocked Aadhaar verification attempts and duplicate signed agreements for affected retailers, by root-causing a backend misread of a third-party API's response sequence — closing the loop with both a permanent fix and manual correction of affected accounts.

**Business Context:** Retailers who entered correct Aadhaar details on their 3rd (final) verification attempt were still being blocked and shown an error, due to the backend misreading Signzy's API response across the 3-attempt sequence — resulting in some retailers ending up with 2 signed agreements after manual workaround.

**Project:** E-sign wrong status identification bug (reported 4 Sep 2025, fixed 14 Sep 2025)

**Contribution:** Identified the specific affected retailer IDs, root-caused the issue to backend response-handling logic (not the third-party vendor), specified the fix, and ensured affected accounts were manually corrected.

**Metrics:** Fixed within 10 days of report; 2 identified affected accounts corrected (likely more prevented going forward — exact count TBD)

**Evidence:** Asana (Bugs project)

**Interview Story:** Good "how do you handle a production incident" story — shows structured debugging (isolating specific user IDs rather than guessing), correctly attributing root cause between internal code and third-party API behavior, and remembering to fix affected data, not just the code path.

---

## Entry 7: Partnership API Suite (Lead-to-Repayment Integration Platform)

**Resume Bullet (draft):**
Designed and scaled a documented Partnership API suite — spanning lead creation, credit checks, delivery confirmation, disbursement, repayment, and returns — that let external partners integrate SwitchPe's financing directly into their own commerce platforms, supporting integration depths from lightweight web-onboarding for smaller partners to deep, dashboard-and-ledger-API integrations for high-volume partners like LOTS and Jumbotail.

**Business Context:** Enterprise and anchor partners needed to embed SwitchPe financing into their own checkout/ordering flows rather than redirecting users to the SwitchPe app — and each partner had different technical sophistication and integration appetite.

**Project:** Partnership API Suite (built 2023, continuously extended through 2026)

**Contribution:** Specified each API in the suite (Add Lead, Apply Loan, Check Credit Line + webhook, Delivery Confirmation, Disbursement Webhook, Repayment V1→V2, Ledger API, Charges Waiver, Cash Settlement), maintained versioned API documentation, and designed the suite generically enough that most new partner onboarding required configuration rather than new endpoints.

**Metrics:** *(TBD — number of partners integrated, API uptime/reliability, integration time reduction from generic suite vs. bespoke builds)*

**Evidence:** Asana (Partnership, Backend, Portal projects — full task history reviewed)

**Interview Story:** A strong "platform thinking" story — designing infrastructure generically up front so that partner #5 (Mars) onboarded faster than partner #1 (LOTS) had to.

---

## Entry 8: Payment Gateway & Banking Rail Integration

**Resume Bullet (draft):**
Owned end-to-end payment infrastructure for SwitchPe — integrating Cashfree for retailer-side UPI collection and HDFC/IDFC Open Banking APIs for distributor-side disbursement (with automatic IMPS/NEFT routing by amount) — and led a zero-downtime migration of Cashfree's checkout SDK using a gradual traffic-shift rollout.

**Business Context:** SwitchPe needed reliable two-way money movement: collecting from retailers and disbursing to distributors, across multiple banking partners with different formats and failure modes.

**Project:** Payment Gateway & Banking Rails (Cashfree 2023; HDFC/IDFC 2023–2025; Cashfree Web Checkout migration 2026)

**Contribution:** Specified the IMPS/NEFT routing logic by disbursement amount, diagnosed and fixed a live production issue where NEFT transactions were stuck due to a date-format mismatch with a banking partner's API, and planned the Cashfree SDK migration as a gradual traffic shift rather than a hard cutover to de-risk it.

**Metrics:** *(TBD — settlement success rate, time-to-resolution on the NEFT date-format incident, % traffic migrated to Web Checkout)*

**Evidence:** Asana (Backend project)

**Interview Story:** Good technical-debugging story — a live money-movement bug (transactions stuck in "Acknowledged" status) traced to a date format mismatch between two systems, fixed without customer-facing downtime.

---

## Entry 9: Distributor/Partner Dashboards & Internal Operations Platform (TMS)

**Resume Bullet (draft):**
Built the TMS Portal into a full internal operations platform — a 10-section Product Support console, a configurable multi-component field-incentive engine (agreement signing, spend slabs, collection efficiency, bucket top-ups), and self-service Distributor/Partner web dashboards — reducing dependency on engineering for routine servicing, reporting, and payout calculations.

**Business Context:** Internal teams (Product Support, Customer Service, BD, Credit) and external distributors/partners both needed self-service tooling instead of routing every operational task through engineering.

**Project:** TMS Portal + Distributor/Partner Dashboards (ongoing since Feb 2023)

**Contribution:** Designed the Product Support tab's 10-section structure, specified the multi-component incentive calculation logic (8+ distinct incentive types with configurable brackets, recalculated monthly per portfolio/cluster), and extended a partner-specific dashboard (LOTS) into a reusable general-purpose Distributor Dashboard architecture.

**Metrics:** *(TBD — reduction in engineering tickets for routine ops tasks, time saved on manual incentive calculation, distributor dashboard adoption rate)*

**Evidence:** Asana (Portal project — 100+ tasks reviewed)

**Interview Story:** Good "internal platform" story — most PM narratives focus on customer-facing product, but this shows you also owning the operational tooling that made the customer-facing product actually serviceable at scale.
