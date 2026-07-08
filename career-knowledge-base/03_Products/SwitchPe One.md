# SwitchPe One

## Business Context
SwitchPe One is a B2B supply chain financing solution — effectively a Buy Now, Pay Later (BNPL) product for merchants — built by Aye Finance (NBFC) and operated under the SwitchPe brand. It addresses the working capital gap between distributors/sellers, who want immediate payment for goods sold, and retailers/buyers, who need short-term credit to purchase inventory without straining cash flow.

Joined Aye Finance specifically to launch this product. Owned it from the first signed product note (V1, 13 Jan 2023) through platform maturity (V3, 1 Jun 2025).

**Evolution across versions:**
- **V1 (Jan 2023):** Single vertical — Distributor to Retailer only. Business types: Kirana, General Store, Confectionary. Retailer credit limit up to ₹1 Lakh. Subvention rate 0.75%–1.06% + GST.
- **V2 (Jan 2024):** Expanded business types (added Cosmetics, Pharmacy). Introduced Type A/Type B retailer segmentation (credit limits ₹2L / ₹10L). Added flexible repayment options (Billed Due / Till Date Due / Total Outstanding / Other Amount). Refined billing edge cases (5 billing scenarios vs. 4 in V1).
- **V3 (Jun 2025):** Platform-level expansion to 3 verticals:
  - **Distributor (DB) → Retailer** — last-mile financing, urban general trade
  - **Super Stockist (SS) → Sub-Distributor (SDB)** — last-mile financing, rural
  - **Partnership** — modern trade financing for buyers purchasing from e-commerce platforms or cash & carry stores
  
  Buyer segmentation matured to Type A (non-documented income, up to ₹2L) and Type B (documented income, up to ₹25L). Differentiated interest-free periods by buyer type and supply chain (Retailers Type A: 14 days, Type A/B up to 90 days, Sub-Distributors up to 30 days).

## Problem Statement
Distributors/sellers in traditional supply chains extend informal credit to retailers, which ties up their working capital and creates collection risk. Retailers, in turn, often can't get formal credit because they lack documented income or collateral. SwitchPe One needed to solve both sides simultaneously: give sellers same-day liquidity (T+1 payment, without recourse) while giving buyers a revolving credit line they could actually qualify for — without either side bearing the credit risk directly.

## Users
- **Sellers:** Distributors, Super Stockists, and modern trade/e-commerce partners who supply goods and want immediate payment instead of extending informal credit
- **Buyers:** Retailers (urban general trade), Sub-Distributors (rural), and buyers purchasing through partner/e-commerce channels — segmented into Type A (non-documented income) and Type B (documented income)

## Business Objective
Build a scalable, industry-agnostic supply chain financing rail that could plug into multiple distribution models (general trade, rural sub-distribution, modern trade/anchor partnerships) without needing bespoke product logic for each — while protecting portfolio yield and managing credit risk (target terminal credit loss ~4%).

## Workflow
1. Seller provides goods to buyer (Day 0)
2. Aye Finance funds the seller, without recourse, on behalf of the buyer (T+1), less the agreed subvention
3. Buyer repays Aye Finance per the product's payment terms (interest-free period → billing cycle → NACH auto-debit if unpaid); credit limit is reinstated on repayment

**Billing cycle:** 26th (T-1) to 25th (T), bill generated 25th EOD, due 5th of following month. Unpaid bills trigger NACH presentation on the 6th. Escalating billing scenarios handle partial payments, bounces, and rollover across multiple billing cycles, with late payment charges, bounce charges, and other fees layered in per a defined fee schedule.

**Onboarding:** Field sales team onboards sellers (Distributors/Super Stockists) via an internal employee app (Saarthi); buyers are onboarded via the SwitchPe app, KYC'd, credit-assessed by a central credit team, and e-sign their agreement via Aadhaar before transacting.

## My Role
Product owner for SwitchPe One end-to-end — product strategy, requirements, cross-functional execution, and org-building around the product. Owned the product note evolution (V1→V3) and led a 5-workstream expansion program to support an anchor-led (corporate partnership) go-to-market motion. Hired and built the team needed to run the product at scale (see Team Building below).

## Stakeholders
- Business Development team (distributor/seller onboarding, subvention negotiation)
- Credit/Risk team (assessment criteria, credit policy, terminal loss management)
- Legal & Compliance (KYC/AML, agreements)
- Central Credit team (buyer approval decisions)
- Customer Service & Support (initially set up by PM, later handed to dedicated CS manager)
- Marketing (MoEngage setup, later handed to Marketing manager)
- Engineering (TMS portal, Saarthi app, SwitchPe app)
- MD/CEO (final approval authority on product notes, pricing thresholds, fee waivers)

## Decisions
See [Decision Log](../07_Decision%20Log/Decision%20Log.md) for the 5 major initiatives run under the anchor-led expansion (all created May–Jun 2026, currently in build, not yet reflected in the Jun 2025 V3 product note):
1. Industry-agnostic cashback structure (14 May 2026)
2. Staggered interest rate model (18 May 2026) — built on a shipped precursor, the SubDB/SS Variable IFP Model (Oct 2025)
3. Company-to-DB billing model (18 May 2026)
4. Partner-triggered transactions (18 May 2026)
5. Anchor configuration architecture (23 Jun 2026) — the capstone project, formalizing what had previously been manual anchor onboarding

**Real anchor partners onboarded (pre-dating the formal Anchor Configuration architecture):**
- **Mars** — first Mars distributor manually onboarded and passed to LOS (~mid-2025)
- **Jumbotail** — onboarded under the Partnership model with its own cash settlement API, ledger-based transaction billing logic, and dedicated web onboarding journey (2024)

**Other notable parallel initiative:** Co-Applicant Module (in build, Asana) — introduces mandatory/optional co-applicant support for Type B buyers wherever GST is present, integrated into loan agreement, SOA, limit enhancement, and NOC flows. Also raised buyer credit-limit capping for Type B General Trade retailers to 100% (from 40% for Type A) per distributor — a further underwriting-side lever in the same period as the 5 anchor-led initiatives.

## Trade-offs
- **Recourse structure:** Chose no-recourse funding to sellers (Aye Finance absorbs buyer default risk directly) rather than seller-recourse, simplifying seller onboarding/adoption at the cost of concentrating credit risk on Aye Finance — offset by pursuing sellers for "soft collection push" on buyer default.
- **Tiered principal billing → 100% NACH clearing:** V1/V2 billed only 50% of due principal per cycle (slower capital recycling, gentler buyer cash flow ask). The Company-to-DB proposal traded this for accelerated 100% principal clearing at credit-period expiry to speed up capital recycling for institutional-grade partners — at the cost of tighter cash flow pressure on buyers, mitigated by an upfront processing fee and clearer transaction-level tracking.
- **Buffer/staggered interest vs. flat rate:** A flat jump from 0% to full interest after the interest-free period was simple but punished buyers with minor cash flow slippage, risking churn of high-volume accounts. Introducing a mid-tier "lower interest" buffer added product/billing complexity in exchange for retention of premium buyers and more accurate risk segmentation.
- **Partner-triggered transactions vs. buyer mPIN confirmation:** mPIN-per-transaction was more secure but created checkout friction that capped GMV for large partners. Shifting to partner-initiated bulk transactions traded some transaction-level buyer confirmation for automated risk/credit validation checks instead — accepting a different risk control point in exchange for volume.

## Metrics
*(Gap — need actual figures; note the 5 anchor-led initiatives are pre-launch as of Jul 2026, so their metrics won't exist yet)*
- ₹200+ Cr disbursements (top-line, from Experience notes)
- Expected/target terminal credit loss: 4%
- [ ] GMV growth after partner-triggered transactions launch (not yet shipped)
- [ ] Cashback redemption / early-repayment rate shift after dynamic cashback launch (not yet shipped)
- [ ] Adoption/volume from anchor-led model vs. general trade model — could pull Mars/Jumbotail onboarding-to-transaction-volume ramp as an early proxy
- [ ] Buyer retention/churn impact of staggered interest rates (not yet shipped) — precursor SubDB/SS Variable IFP Model (shipped Oct 2025) may have early retention data worth pulling

## Results
*(Gap — to fill in with outcomes once available, ideally pulled from Asana/Figma project history or internal reporting)*

## Lessons Learned
*(Gap — worth capturing: what worked, what you'd do differently, biggest surprise from scaling a single-vertical product into a 3-vertical platform)*

## Additional Platform Features & Capabilities
*(Pulled from Asana — 9 projects, ~180 tasks reviewed: Backend, LOS, Portal, SwitchPe-Retailer/Distributor/BDE/iOS, Partnership, Bugs)*

**Partnership Platform Foundations (2023)** — the architectural base the anchor-led model was built on:
- Made 8 product parameters partner-configurable (IFP, interest rate, disbursement logic, processing fee, PF settlement, billing logic, transaction capping, cashback rate) — see Decision Log #6
- Built the transactional billing logic and backend tables that later powered Jumbotail and Mars onboarding

**KYC & Verification Modernization (2024–2025)** — see Decision Log #7:
- Migrated to Signzy V3 APIs; added Face Match and Image Liveliness checks (Dec 2024)
- Digilocker integration for Aadhaar (ECS route, then Nupay Digilocker route) (through Oct 2025)
- Deprecated Voter ID from KYC BRW flows in favor of Digilocker-based resolution (Nov 2025)
- Fixed a first-name-only Aadhaar matching bug causing false rejections

**Servicing & Self-Service Tooling:**
- Retailer/Distributor NOC (No Objection Certificate) auto-generation
- Statement of Account (SOA) generation and later optimization for retailers
- Distributor Dashboard: settlement details, PDF invoice upload, forgot-password, signed-agreement download
- Retailer app: bell-icon notifications, T&C/Privacy Policy fetched via API instead of hardcoded, permanent account suspension flow

**Credit & Underwriting:**
- Co-Applicant Module (in build) — mandatory/optional co-applicant support for Type B buyers wherever GST is present, integrated into loan agreement, SOA, limit enhancement, and NOC
- Type A/B credit-limit capping differentiated (100% for Type B General Trade retailers per distributor vs. 40% for Type A)
- GST-based authentication step validation to prevent PAN mismatches during onboarding
- Invoice sampling logic for distributor transaction verification (random sampling scaled to volume, with a 60-day lookback window)

**Operational Unlocks:**
- Cut the DB–Retailer model-mapping cooling-off period from 90 days to 1 day (2026) — a significant friction reduction for distributor-retailer relationship changes
- Allowed BDEs (field sales) to onboard distributors directly via the Saarthi app
- Automated LOS BRW case-closure workflow (cases auto-expire after a configurable window instead of sitting indefinitely "in review")

**LOS (Loan Origination System) Integration** — ongoing since the product's earliest days:
- Original Retailer LOS API integration for end-to-end UAT (Dec 2022 — one of the very first tasks on the product)
- BRW (business rule workflow) API and logic to push completed cases to LOS
- Distributor payload structure, industry/business/cluster mapping, annualized-rate payload support, 3-year GSTR data integration

**Platform & Compliance:**
- Unified the iOS and Android codebases via React Native package merge (2024) — reduced dual-maintenance overhead
- Recurring VAPT (vulnerability assessment/penetration testing) remediation across the Distributor Portal, Saarthi App, and Partner Portal (most recently Jun 2026)
- iOS SDK upgraded to version 26 ahead of Apple's April 2026 App Store submission deadline

**MarTech:**
- MoEngage integration into the web onboarding journey for event tracking and triggered communications (2023)

**Partnership API Suite (Lead → Transaction → Repayment → Return)** — see Decision Log #9:
- Full documented API suite: Add Lead, Apply Loan, Check Credit Line (+ webhook), Delivery Confirmation, Disbursement Webhook, Repayment (V1→V2), Repayment Status Webhook, Ledger API, Application Status Webhook, Charges Waiver, Cash Settlement API
- Named partner integrations at varying depth: LOTS and Jumbotail (deep — custom dashboards, ledger reconciliation), Oppo/Trazoo/Mars/Madhvik/Showroom B2B (lighter web-onboarding-journey integrations on the same API base)
- Full returns/refund workflow: return details table, same-day return handling, return-request validation, return deduction logic in disbursement calculations

**Payment Gateway & Banking Rails** — see Decision Log #10:
- Cashfree as primary payment gateway for retailer UPI collection; migrated from deprecated Drop Checkout to Web Checkout SDK (2026) via gradual traffic-shift rollout
- HDFC Open Banking API integration for distributor payout and cashback disbursement
- IDFC Disbursement API integration for distributor settlements, with auto-selected IMPS (≤₹5L) vs. NEFT (>₹5L) transaction routing
- NACH (both eNACH and physical) configuration, rejection-handling logic, and a recurring monthly presentation-status scheduler

**Distributor & Partner Web Dashboards** — see Decision Log #11:
- Two-tier (Employee/Admin) dashboard architecture: transaction creation, transaction status tracking, daily transaction views, retailer lookups, monthly invoice downloads, settlement details with UTR tracking
- Extended from the original LOTS-specific dashboard into a general-purpose Distributor Dashboard (2024)
- Seller-initiated model-mapping requests with OTP confirmation (2026)

**TMS Portal — Internal Operations Platform** — see Decision Log #12:
- Service Request Module with structured, per-category validation and document requirements
- Product Support tab restructured into 10 functional sub-sections (Service Request, Case Decisioning, Virtual Account, Field Team Management, Account Closure, Support Queries, Repayment Update, Portfolio Mapping, Distributor Settlement, Reports)
- Field team role hierarchy (BDM→BDE/SE, BDR→SR, Collection Officer) with Partnership/General Trade bifurcation
- Configurable multi-component incentive engine: agreement-signing incentives, spend-based slabs (bucket or linear), active-rate incentives, non-OD collection-efficiency incentives, bucket docking, and multiple top-up structures — recalculated monthly per portfolio/cluster
- Milestone-based distributor commission slabs (2025–2026)
- Recurring VAPT security remediation (SQL/JSON injection fixes, account enumeration, SSL configuration) from 2023 through 2026

**Platform Performance & Reliability:**
- Dedicated load-testing workstream ("Optimization - Load Testing - Test Scenarios")
- Portal-wide and Home-page-specific optimization projects; SOA generation optimized for bulk download (target: 50% reduction in generation/download time)
- AWS RDS implementation and database monitoring/logging for production concurrency and performance metrics
- UAT environment migration to dedicated AWS infrastructure for cost tracking, environment isolation, and stricter access control between UAT and Production
- mPIN encryption migration (from plaintext to hashed storage) for RBI compliance
- Settlement priority logic refactor (moved from `createdAt` timestamp to `interestFreeDate` for correctness)
- SMS provider migration (Gupshup API endpoint migration) for OTP and transactional messaging
- Software Bill of Materials (SBOM) analysis for security/compliance governance
- Data Destruction Protocol (formal data deletion process, aligned with customer deletion requests via MoEngage/backend)
- Partner API documentation temporarily disabled in response to a VAPT (security audit) observation
- NACH presentation status check scheduler and rate-limit increase for NACH webhooks to reduce reliability issues
