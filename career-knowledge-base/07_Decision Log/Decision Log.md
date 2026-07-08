# Decision Log

Product: SwitchPe One (Aye Finance)

---

## Decision 1: Industry-Agnostic Cashback Structure
- **Date:** Created 14 May 2026 (Asana), due 15 Jun 2026 — in progress, not yet live as of Jul 2026
- **Problem:** Legacy cashback matrix only supported a rigid 14-day interest-free period (IFP) model. As SwitchPe scaled into FMCG, electronics, and apparel networks with varied interest-free and subvention windows, business teams could not configure cashback for non-standard models — capping cross-industry expansion.
- **Options Considered:**
  - Keep the fixed 14-day matrix and manually special-case new industries (fast but doesn't scale, ongoing eng overhead)
  - Build a dynamic, variable-term cashback engine driven by real-time parameters (Annualized Commission %, Commission Days, actual repayment day)
- **Decision:** Per the Asana spec, cashback calculation now runs on three inputs — annualized commission %, commission days, and number of repayment days from disbursement date — decoupling it from any fixed industry or 14-day IFP assumption. Cashback is only payable for the window commission is actually being earned from the seller, and is explicitly capped by an "earned rate" formula: (subvention earned) + (interest earned) − (cashback given), protecting net portfolio yield.
- **Outcome:** In build as of Jul 2026 (not yet shipped) — outcome metrics pending go-live.
- **Lessons:** *(TBD)*

---

## Decision 2: Staggered Interest Rate Model
- **Date:** Created 18 May 2026 (Asana), due 15 Jun 2026 — in progress, not yet live as of Jul 2026
- **Problem:** Flat two-tier structure (interest-free period → immediate flat higher rate) created pricing friction and caused churn among high-volume retail buyers whose repayment cycles didn't align cleanly with a hard cutoff, losing transaction volume from premium segments.
- **Options Considered:**
  - Keep the binary IFP → flat rate structure (simple, but rigid — no buffer for normal business cycle variance)
  - Introduce a three-tier structure: interest-free period → lower-interest buffer period → standard higher interest rate
- **Decision:** Adopted a three-tier staggered model (14%–20% range) applicable to both Distributor-to-Retailer and Partnership models, but scoped specifically to **Type B (documented income) buyers across all industries** — the credit period now comprises an interest-free period followed by a lower-interest buffer before standard rates apply.
- **Precursor:** This built on an earlier, narrower experiment — the **"SubDB/SS Variable IFP Model"** (shipped Oct 2025), which first introduced variable interest-free periods for the Super Stockist → Sub-Distributor supply chain. That shipped project validated the mechanic before it was generalized into the full staggered model.
- **Outcome:** In build as of Jul 2026 (not yet shipped) — outcome metrics pending go-live.
- **Lessons:** *(TBD — worth reflecting on why the SubDB/SS pilot was chosen as the proving ground before the general rollout)*

---

## Decision 3: Company-to-DB Model (Billing & Collections Overhaul)
- **Date:** Created 18 May 2026 (Asana), due 15 Jun 2026 — in progress, not yet live as of Jul 2026
- **Problem:** Existing billing relied on bulk monthly billing (26th cycle) with slow tiered principal clearing (50% → 75% → 100% over multiple months) via NACH on the 5th. This delayed revenue recognition, locked up working capital, and complicated accounting for institutional/annualized credit setups needed for deeper corporate (anchor) partnerships.
- **Options Considered:**
  - Keep aggregated monthly billing with gradual principal recovery (safer for buyer cash flow, but slow capital recycling and poor institutional fit)
  - Move to transaction-level billing with accelerated 100% principal NACH clearing at credit-period expiry, plus an upfront processing fee (up to 3% + GST)
- **Decision:** Per the Asana spec: mandatory transaction-level billing for partner retailers, aligning the partnership module to the Annualized Rate Model; 100% principal amount presented via ACH at the end of each transaction's credit period (with bounce charges applying only where the buyer had given consent during onboarding); plus a new fee structure layered on top.
- **Outcome:** In build as of Jul 2026 (not yet shipped) — outcome metrics pending go-live.
- **Lessons:** *(TBD)*

---

## Decision 4: Partner-Triggered Transactions
- **Date:** Created 18 May 2026 (Asana), due 15 Jun 2026 — in progress, not yet live as of Jul 2026
- **Problem:** Every transaction required real-time buyer mPIN confirmation, creating checkout friction, drop-offs, and dispatch delays for large enterprise partners running hundreds of daily orders — capping GMV growth from high-volume partners.
- **Options Considered:**
  - Keep buyer-confirmed mPIN transactions (most secure, buyer-verified, but doesn't scale for bulk/enterprise partners)
  - Allow authorized distribution partners to bulk-initiate transactions directly via portal upload, with automated risk/credit validation replacing real-time buyer confirmation
- **Decision:** Per the Asana spec: give partners a provision to create transactions in bulk with no buyer consent required, simply by entering details directly from their portal — trading real-time buyer confirmation for partner-side accountability and backend validation.
- **Outcome:** In build as of Jul 2026 (not yet shipped) — outcome metrics pending go-live.
- **Lessons:** *(TBD — worth noting the trade-off made on buyer-side transaction control vs. automated validation)*

---

## Decision 5: Anchor Configuration Architecture
- **Date:** Created 23 Jun 2026 (Asana) — most recent of the 5 initiatives, in progress, no due date set yet
- **Problem:** Anchor (corporate partner) details and distributor leads were captured in TMS with only a handful of fields, no structured onboarding flow, no auto-population, and no standardized process for onboarding an anchor's own distributor network through TMS and the Saarthi app — limiting how well SwitchPe could plug into an anchor's existing distribution structure.
- **Options Considered:**
  - Keep flat, minimal-field anchor capture and handle each anchor onboarding manually/ad hoc
  - Build a structured three-tab anchor configuration flow (Anchor Details, Anchor Onboarding, Distributor Details) with auto-population and controlled selection
- **Decision:** Designed a three-tab TMS configuration structure storing data across Partners, PartnerDistributorDetails, and AnchorDistributorDetails tables; anchor becomes a first-class "Company" entity; anchor's business type, associated company, industry, and commission rate auto-populate downstream wherever applicable. This underpinned the ability to onboard an anchor's next-mile distributors as sellers and end-mile retailers/dealers as buyers within one ecosystem, combining Company-to-DB and general trade benefits.
- **Context:** This is the capstone of the 5-initiative sequence — built last, after Cashback, Staggered Interest, Company-to-DB, and Partner-Triggered Transactions had already established the underlying product mechanics an anchor configuration needed to plug into.
- **Precedent:** Real anchor onboarding had already happened manually before this architecture existed — e.g., the first Mars distributor was manually onboarded and passed to LOS in mid-2025, and Jumbotail was onboarded as an early partnership-model anchor with its own cash settlement API and web onboarding journey. The Anchor Configuration project formalizes and scales what had previously been bespoke, manual onboarding per anchor.
- **Outcome:** In build as of Jul 2026 (not yet shipped) — outcome metrics pending go-live.
- **Lessons:** *(TBD)*

---

## Decision 6: Partnership Model — Configurable Product Engine (Foundational, 2023)
- **Date:** Created 25 Jul 2023 ("Product Construct Changes" + "Changes in backend tables") — earliest strategic decision in the Partnership line
- **Problem:** The original SwitchPe One product (V1) was built around a single, largely fixed configuration (14-day IFP, one interest rate, Distributor→Retailer only). To onboard modern-trade and e-commerce anchor partners (which each negotiate their own commercial terms), the product needed configurable parameters per partner rather than one global config.
- **Options Considered:**
  - Keep a single global product configuration and special-case each new partner in code (fast to start, unsustainable as partner count grows)
  - Rebuild the product core around per-partner configurable fields
- **Decision:** Made 8 parameters partner-configurable: Interest Free Period, Interest Rate, Disbursement Date/Logic, Processing Fee, PF Settlement (flat or %), Billing Logic, Transaction Capping, and Cashback Rate — alongside new backend tables and validations to support it. This is the architectural foundation that every later Partnership-model feature (Jumbotail, Mars, the 2026 anchor-led initiatives) was built on top of.
- **Outcome:** Shipped and became the base of the entire Partnership vertical; directly enabled Jumbotail onboarding (2024) and the Mars anchor relationship (2025) without further core rebuilds.
- **Lessons:** Investing early in configurability (before you have many partners asking for it) is what made rapid anchor onboarding possible two years later — a good example of technical debt avoided by front-loading the right abstraction.

---

## Decision 7: KYC & Verification Modernization
- **Date:** Ongoing, Dec 2024 – Nov 2025 (multiple linked Asana tasks)
- **Problem:** Onboarding relied on aging KYC mechanisms (Voter ID, older Signzy API versions) that created friction, name-mismatch false rejections, and didn't reflect current regulatory/verification best practice.
- **Options Considered:**
  - Maintain existing KYC stack (lower short-term effort, growing compliance/UX debt)
  - Modernize the verification stack in stages: migrate to Signzy V3 APIs, add Face Match and Image Liveliness checks, integrate Aadhaar via Digilocker (including the Nupay Digilocker route), and deprecate Voter ID in favor of PAN + Aadhaar-Digilocker fallback
- **Decision:** Executed a phased modernization: Signzy V3 migration and biometric checks (Dec 2024), ECS Digilocker integration (through Mar 2025), Aadhaar-via-Nupay-Digilocker (through Oct 2025), and Voter ID removal from KYC BRW flows in favor of Digilocker-based name-mismatch resolution (Nov 2025 onward). Also fixed a first-name-only Aadhaar matching bug that had been incorrectly rejecting valid applicants.
- **Outcome:** Reduced dependency on a deprecated ID type; closed a verification gap that had been causing false rejections for legitimate applicants.
- **Lessons:** *(TBD)*

---

## Decision 8: E-Sign Failure Incident (Lessons-Learned Case Study)
- **Date:** Reported 4 Sep 2025, fixed by 14 Sep 2025
- **Problem:** After 3 failed Aadhaar attempts during agreement e-signing, the system showed an error screen and blocked the user from correcting their Aadhaar entry — even in cases where the 3rd attempt was actually correct. Root cause: the backend wasn't correctly reading Signzy's API response across all 3 attempts, misidentifying UI/UX redirection. Real-world impact: at least 2 identified retailers ended up with duplicate signed agreements after manual correction.
- **Response:** Diagnosed via specific affected retailer IDs, fixed the backend logic to correctly read the Signzy response across all 3 attempts, and manually corrected the affected accounts.
- **Outcome:** Resolved within 10 days of report; prevented recurrence of duplicate-agreement records.
- **Lessons:** A strong incident-response story for interviews — shows debugging methodology (isolating specific affected user IDs), cross-system root-causing (backend logic vs. third-party API response handling), and closing the loop with both a code fix and manual data correction for already-affected users.

---

## Decision 9: Partnership API Suite — Lead to Repayment/Return
- **Date:** Foundational build Jul–Dec 2023, continuously extended through 2026 (Add Lead API, Apply Loan API Dec 2024, Repayment API V2 Apr 2025)
- **Problem:** Enterprise/anchor partners needed to integrate SwitchPe financing directly into their own commerce platforms (not just the SwitchPe app) — covering the full transaction lifecycle from lead creation through repayment and returns, with each partner having different technical capabilities and integration depth.
- **Options Considered:**
  - Force every partner onto the SwitchPe app/web journey (fast to build, but poor fit for partners wanting embedded/API-native integration)
  - Build a documented, versioned API suite partners' own engineering teams could integrate against directly
- **Decision:** Built and iterated a full API suite covering: **Add Lead API** (with per-partner configurable mandatory fields) → **Apply Loan API** (seller details, buyer credit check) → **Check Credit Line API + Webhook** (async status: NS/ED/IP/AP/CP/RE/CA) → **Delivery Confirmation API** (with tracking ID validation logic) → **Disbursement Webhook** → **Repayment API** (V1 → V2, adding cash/UPI payment modes, adjustment flags, receipt IDs) → **Repayment Status Webhook** → **Ledger API** (partner-side nightly reconciliation) → **Application Status Webhook** → **Charges Waiver API** → **Cash Settlement API** (bulk 500–1,000 ID reconciliation). Maintained versioned API documentation throughout.
- **Outcome:** Enabled distinct integration depths for different partners — LOTS and Jumbotail integrated deeply (custom dashboards, ledger APIs, reports); Oppo, Trazoo, Mars, and Madhvik used lighter-touch web onboarding journeys layered on the same API foundation.
- **Lessons:** Building the API suite generically (rather than per-partner) meant each new partner mostly needed configuration, not new endpoints — a second example (after the 2023 Partnership Product Construct) of investing in reusable infrastructure ahead of specific deals.

---

## Decision 10: Payment Gateway & Banking Rail Integration
- **Date:** Cashfree UPI collection (Sep 2023) → HDFC Open Banking API for distributor payout/cashback (Jan 2023 groundwork) → IDFC Disbursement API for distributor settlements (Jul–Dec 2025) → Cashfree Drop Checkout → Web Checkout migration (Apr–May 2026)
- **Problem:** SwitchPe needed reliable rails for both directions of money movement: collecting repayments from retailers (UPI/cash) and disbursing funds to distributors/sellers (NEFT/IMPS) — each with different banking partners, formats, and failure modes.
- **Decision:** Integrated Cashfree as the primary payment gateway for retailer-side UPI collection (payment links for cash collection), and built settlement rails through HDFC and IDFC Open Banking APIs for distributor-side disbursement, with transaction-type logic auto-selecting IMPS (≤₹5L) vs. NEFT (>₹5L). In 2026, migrated Cashfree's checkout from the deprecated Drop Checkout SDK to the hosted Web Checkout flow for better stability, using a gradual traffic-shift migration approach rather than a hard cutover.
- **Notable production fixes:** Resolved an IDFC NEFT enquiry API date-format mismatch (DDMMYYYY vs. YYYYMMDD) that was stalling transactions in "Acknowledged" status; fixed transaction reference lookups to use transaction ID instead of an unreliable correlation ID.
- **Outcome:** Reliable two-way settlement infrastructure; Cashfree migration executed without a hard cutover, reducing regression risk.
- **Lessons:** *(TBD)*

---

## Decision 11: Distributor & Partner Web Dashboards
- **Date:** First built Oct 2023 ("Partner/Distributor Dashboard," explicitly scoped to extend to distributors), formalized as Distributor Dashboard Feb–Apr 2024, continuously extended through 2026
- **Problem:** Distributors and partners needed a way to create transactions, track status, download reports, and manage settlements without depending on SwitchPe's internal team or the retailer-facing app — especially high-volume partners like LOTS running dozens of daily transactions per store.
- **Decision:** Built a two-tier (Employee/Admin) web dashboard: Employee access for daily transaction creation and same-day status search by membership ID; Admin access adding employee credential management, daily sales reports with settlement values, and monthly invoice downloads. Extended this same architecture from partner-specific dashboards (starting with LOTS) into a general Distributor Dashboard with login/signup via OTP, transaction creation, transaction status tracking (including 7-day expiry windows), daily transaction views with date-range filtering, retailer detail lookups, and monthly invoice downloads — plus later additions like seller-initiated model-mapping requests (with OTP confirmation) and settlement detail views with UTR tracking.
- **Outcome:** Gave distributors/partners self-service operational control, reducing dependency on SwitchPe's internal ops team for routine transaction and reporting tasks.
- **Lessons:** *(TBD)*

---

## Decision 12: TMS Portal — Internal Operations Platform
- **Date:** Ongoing since Feb 2023, with a major Product Support restructuring in Feb–Mar 2026
- **Problem:** Internal teams (Product Support, Customer Service, Business Development, Credit) needed a single operational console to manage service requests, approvals/rejections, virtual accounts, field team hierarchy, distributor settlements, and incentive payouts — without engineering involvement for routine operational changes.
- **Decision:** Built out the TMS Portal into a full internal operations platform, including: a Service Request Module (structured categories with per-category validation, document requirements, and authentication); a restructured Product Support tab (10 sub-sections: Service Request, Case Decisioning, Virtual Account, Field Team Management, Account Closure, Support Queries, Repayment Update, Portfolio Mapping, Distributor Settlement, Reports); a full field-team role hierarchy (BDM → BDE/SE, BDR → SR, plus Collection Officer) with Partnership vs. General Trade bifurcation; a configurable, multi-component incentive calculation engine (agreement-signing incentives, spend-based slabs, active-rate incentives, non-OD collection efficiency, bucket docking/top-ups) recalculated monthly per portfolio/cluster; and milestone-based distributor commission slabs. Ran recurring VAPT security remediation across the portal (SQL/JSON injection fixes, account enumeration, SSL configuration) from 2023 through 2026.
- **Outcome:** Gave non-engineering teams self-service operational control over most day-to-day servicing decisions; the incentive engine in particular replaced what would otherwise be a manual, error-prone monthly calculation process across multiple field roles.
- **Lessons:** *(TBD)*
