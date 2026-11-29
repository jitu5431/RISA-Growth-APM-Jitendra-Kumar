# CloseLoop — sponsorship growth control room
**RISA Labs Growth APM | Jitendra Kumar | IIT (BHU), Varanasi | Challenge B | Mumbai**

## 1. Reviewer start here
Extract the archive. Open `CloseLoop.html` in Chrome or Edge. It is a self-contained application, with the source records embedded; no internet, account, installation or API key is needed. If the browser restricts file URLs, run `python -m http.server 8000` in the extracted folder and open `http://localhost:8000/CloseLoop.html`. Use the same browser and origin to retain local state. Export workspace to a JSON backup before moving devices; Restore accepts that JSON. Public hosting is not supplied; any static host can serve the HTML unchanged.

**Demo workflow:** (1) Open Cash plan: simulated cash ₹5.35L, signed face value ₹11.70L, 10 signed slots. (2) Open Historical evidence; choose 11 Apr 2025, compare SC01/SC02; select 15 Jan to check cutoff. (3) In Analyst copilot, ask “Compare SC01 and SC02 historically”, then “What about 2025-03-01?”, then “Can you prove sponsor ROI?” (4) Ask “Create task for campaign A”; confirm the draft, then see the task in Execution desk. (5) In Cash plan record ₹50,000 for A with a unique reference and date 2027-02-19; cash rises to ₹5.85L. (6) Change A collection % to 50; forecast drops. Set inventory slots to 10 and see cap constrain future deals. Reload or export/restore; do not mistake fictional receipts for bank payments.

Files: `Growth_Strategy.pdf` (exactly three slides), `CloseLoop.html` (working demo), `Sponsor_Dataset.xlsx` (unaltered original), `source.json` (extracted source), `README.md`, `test_demo.py`, `test_results.txt`, `Dashboard_Preview.png`.

## 2. Problem definition and research
North star is cleared sponsorship cash before the event, net of cancellations/refunds if recorded. The source is fictional CampusFest 2025. Mumbai is chosen for concentration of corporate and financial institutions, as documented in MMRDA/JICA's 2018 report on the Mumbai metropolitan region: https://www.mmrda.maharashtra.gov.in/sites/default/files/2021-09/JICA%20Final%20Report%20%28Main%2910.12.2018.pdf . Supplementary context: Municipal Corporation of Greater Mumbai, Mumbai Climate Action Plan, 2022: https://portal.mcgm.gov.in/irj/go/km/docs/documents/Environment/Climate/Mumbai%20Climate%20Action%20Plan.pdf . Neither source proves actual sponsor demand, procurement speed, deal prices, or a venue booking. Those are hypotheses to validate. Use historical source as an analogue, not a Mumbai market census.

### Historical baseline (end of 11 April 2025, IST)
| Channel | Contacted brands | Responding brands | Cash confirmed deals | Confirmed cash-type value |
|---|---:|---:|---:|---:|
| Brand Discovery Email | 91 | 34 | 0 | 0 |
| Warm Partner Introductions | 8 | 8 | 6 | ₹6,40,000 |
| Brand Leader LinkedIn | 37 | 30 | 0 | 0 |
| Partner Interest Form | 17 | 17 | 6 | ₹6,35,000 |
| Creator Network Referrals | 19 | 19 | 8 | ₹7,25,000 |
| Past Conversation Revival | 20 | 10 | 0 | 0 |
| Overall, distinct brands | 180 | 109 | 20 | ₹20,00,000 |

60 brands are latest-state qualified, 42 cash opportunities ever reached proposal/negotiation/confirmation, 24 opportunities confirmed across all support types. Mean confirmed cash-type face value = ₹1L. A brand may have multiple contacts/opportunities and campaigns; column totals are not necessarily additive. This comparison is observational and selection-biased: warm channels may attract higher-intent brands. The source has no bank receipts, invoice due dates, selling costs, or attributable sponsor ROI. No conversion from confirmed value to actual historical cash is defensible. The new plan is compared to face value only for context, not a claimed historical cash growth rate.

### Data handling
Original workbook tabs: Event, Targets, Brands, Sponsor contacts, Sponsor campaigns, Sponsor interactions, Brand qualification, Partner opportunities, Opportunity history, Sponsor activations, Read me and Field guide. Embedded JSON retains all nonblank source rows. Dates are interpreted as calendar dates in IST, with selected day inclusive. Deduplicate interactions/history by stable IDs, not names. Select latest full-state qualification per brand and opportunity per opportunity ID, only from records dated on/before cutoff. Filter opportunities by originating campaign and cash support; filter qualification by latest state's campaign. Distinct responding brands have replied, attended a meeting, arrived inbound or received an introduction; this is a broad engagement proxy, not a positive reply, actual conversation, or confirmed deal. Contacted means any eligible interaction; outbound attempts count distinct attempt IDs for outreach_sent. Cash proposal count is ever reached proposal or later by cutoff, not current stage. A comparison across campaigns cannot be summed as a unique brand count. Activation links do not establish causality. Historical snapshot target switches according to latest eligible target version. No training/fine-tuning is claimed: the copilot queries the embedded source at runtime.

## 3. Financial model (all future numbers are assumptions)
Illustrative event 12–13 April 2027; sales begins 18 January (12 weeks), cleared-cash cutoff 9 April. Four sellers × 12 weeks × 6 touches = 288 touch capacity; 240 unique accounts, 48 touches available for repeat pitches, with additional follow-ups folded into seller meeting/admin time. Reassess workload weekly. No sponsor is represented as committed. Mumbai prospect lists must be sourced and verified in week one.

| Cohort/offer | Prospects | Conversations | Proposals | Signed | Price | Paid fraction | Base cash | Stretch signed | Stretch paid | Stretch cash |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A Fintech anchors | 40 | 24 | 16 | 8 | 150,000 | 90% | 1,080,000 | 10 | 95% | 1,425,000 |
| B Alumni-led employers | 50 | 25 | 15 | 7 | 110,000 | 85% | 654,500 | 9 | 90% | 891,000 |
| C FMCG sampling | 60 | 24 | 14 | 6 | 90,000 | 85% | 459,000 | 7 | 90% | 567,000 |
| D Agencies | 50 | 18 | 10 | 4 | 100,000 | 80% | 320,000 | 5 | 90% | 450,000 |
| E Local SMBs | 40 | 8 | 4 | 1 | 80,000 | 70% | 56,000 | 1 | 80% | 64,000 |
| TOTAL | 240 | 99 | 59 | 26 | | | 2,569,500 | 32 | | 3,397,000 |

Base face value ₹29.90L, weighted average ₹1.15L, stretch face ₹37.00L. Base stage conversion 99/240=41.25%, 59/99=59.60%, 26/59=44.07%. Historical cash deal average ₹1L supports direction of assumed prices; uplift requires differentiated rights and validation, not assumed market evidence. Stretch 120 conversations and 72 proposals (cohort stretch conversations 28/30/30/22/10; proposals 20/18/17/12/5) and 32 signed. Hard cap: 32 total activation packages, 10 anchors maximum, no double-sale of category rights. Each signed package gets 50% cleared deposit within 7 days; remaining balance must clear by D−3, no speculative delivery. Agreements later than D−14 must have accelerated upfront payment. Finance reconciles amounts against bank entries; source does not include these, so demo receipts are simulated. Prices exclude GST and in-kind benefits; model gross collected sponsorship excluding tax, not profit. Budget is seller acquisition spend, not all festival/activation costs. Break-even cannot be established without fulfillment costs.

Downside sensitivities: if all cohort collection fractions fall by 10 percentage points at base signed values, expected cash falls ₹2.99L to ₹22.705L. If 5 fewer deals close at ₹1.15L average and 85% paid, cash falls approximately ₹4.89L to ₹20.81L. If only 20 slots available, base plan cannot fit 26; cut lower expected cash/slot first, then recalculate. Base cash less acquisition spend ₹1.55L is ₹24.145L before delivery costs; not a profit estimate.

### Prioritization and execution
Confidence-weighted cash / planned sales budget: A 0.75×1,080,000/45,000=18.0x; B .80×654,500/40,000=13.09x; C .70×459,000/35,000=9.18x; D .55×320,000/25,000=7.04x; E .40×56,000/10,000=2.24x. These confidence values are qualitative judgments, not calibrated probabilities. Committed budget ₹155k, reserve ₹25k, cap ₹180k. No double counting: parent-company identifier + buyer ledger; agency lists reconciled against direct lists before outreach; one accountable owner, one primary acquisition cohort. Assign resources A lead, B seller 2, C seller 3 + activation team, D/E seller 4 staggered. Allocate new reserve only after clear deposit evidence and available rights. Decline long-credit, in-kind-only and ambiguous-buyer deals; collect cash before granting activation rights.

Tests use small cohorts (10 A, 15 B, 15 C, 10 D, 20 E); where feasible match by industry/size/intent and randomly assign package or message vs business-as-usual. Report denominators, absolute differences and payment outcomes; avoid claiming significance from small cohorts. The slide 3 gate table defines cohort-specific dates and scale/change/stop triggers. The app's campaign-level generic decision flags are a separate operational heuristic (not automatic implementation of the exact pilot gates): stop if overspend or >=20 prospects with <20% engagement; change if signed and received <45% of face; scale candidate if >=5 proposals, >=35% close, >=45% received; otherwise test. Confirm package inventory before scaling. Each Monday review actuals against plan, check buyer owner and payment delays, and record next actions. Finance is responsible for receipt evidence; marketing does not mark cash based on verbal commitments.

## 4. Product calculations and limitations
Cash = sum of unique positive receipt references dated on/before both as-of date and cutoff; prevent duplicate references and totals above signed value. Signed face = entered contracted amount. Forecast by campaign = cash + (unpaid signed face + max(target deals − signed deals,0) × assumed average price) × assumed collection fraction. This is a conditional plan projection, not a statistically calibrated pipeline prediction. Top-level forecast prioritizes remaining slots by expected collected cash per future deal, and includes outstanding signed amounts; if signed count already exceeds capacity it warns, but does not erase obligations. Budget planned and actual are shown, and overages flagged; it does not optimize cash vs incremental marginal spend or prohibit editing into an overbudget scenario. Individual campaign forecasts are uncapped and may exceed aggregate. No actual payments exist in the source; all simulation receipt records are fictional. No refund entry, bank integration, authentication, multi-user syncing, or per-deal live invoice tracker; local workspace stores aggregate simulated campaigns and a dated receipt ledger. Forecast does not automatically fall to zero at deadline: it remains conditional on plan assumptions, so at deadline use actual cash as the final result. Export/restore is local; avoid including real confidential data.

Copilot: deterministic natural-language intent routing with live calculations and historical snapshot queries, campaign and brand lookup, scoped follow-ups, comparative ranking, missing-data responses and draft-to-confirm tasks. It is not a general-purpose LLM, and uncommon phrasings or complex ad hoc questions may not be parsed. It does not use hardcoded historical answer values: calculations read data and state dynamically. Test with changed receipt amount, collection fraction, capacity and cutoff. No external inference/API is claimed. It does not invent unavailable receipts, ROI, or causal attribution. Historical raw JSON and original workbook are retained for evaluator testing.

## 5. Implementation, tools, validation and ownership
Standalone HTML/CSS/JavaScript, no frontend library or API dependency; Python used to extract workbook rows and ReportLab to generate the slides. Chromium/Playwright automated browser checks (see test_results.txt). Open HTML directly or use static HTTP. To reproduce tests: install Python package `playwright` and Chromium (`playwright install chromium`, or use installed system Chromium). Run `python test_demo.py`. In the restricted authoring environment, file/localhost navigation was blocked by browser policy; tests inject actual HTML into Chromium and use an emulated localStorage object to test serialized state roundtrips, not native browser reload persistence. Native persistence should be checked on the recipient's browser. Public hosting, live bank reconciliation and general-purpose generative AI are not verified. Review the code and ensure you can explain the financial assumptions before presenting; this is an AI-assisted draft, not proof of independently performed candidate work.

### Manager review (self-assessment, not evaluator score)
| Criterion | Weight | Initial review | Revised |
|---|---:|---:|---:|
| Ambition / quantitative reasoning | 20 | 16 | 19 |
| Ideas and prioritization | 20 | 17 | 19 |
| Experimentation | 15 | 12 | 14 |
| Dashboard / management | 20 | 15 | 18 |
| Copilot utility | 20 | 13 | 16 |
| Ownership / communication | 5 | 3 | 5 |
| Total | 100 | 76 | 91 |

Revisions: checked and corrected signed face values and weighted price; distinguish receipts and confirmed values; date-safe source replay; disjoint cohorts and explicit reserve; concrete test gates; added receipt reference validation, slot-constrained forecasting, source citations, task confirmation, storage roundtrip tests and limitations. A score above 95 is not supportable without broader free-form AI testing, native persistence/deployment verification and stronger experimental/market validation. No score is guaranteed.

## Repository and demo
Repository: https://github.com/jitu5431/RISA-Growth-APM-Jitendra-Kumar

The standalone dashboard is available as `CloseLoop.html` in this repository. Download it and open locally. GitHub Pages has not yet been enabled or verified. The complete submission ZIP contains the strategy PDF, original workbook, extracted data and browser test script; the repository currently hosts the dashboard, documentation and test report.
