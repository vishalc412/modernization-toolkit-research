# Stress-test of the prior report: findings T1-T8, the Challenge and the decision

10 Dec 2026. Claims carry inline links labelled by tag: [P] primary, [V] vendor-claim, [S] secondary, [U] unverified. All were accessed 2026-12-10 and are listed in sources.md. Budget used: 48/60 searches and 23/40 fetches (work/log.md).

## T1. Claim verification

**Finding:** the report's facts mostly hold. Three items changed in ways that matter. Code Architects' tool support **ends 31 Dec 2026**. OpenRewrite's non-JVM languages are **Moderne-licensed, not OSS**. RepoTransBench covers no legacy language.

| # | Claim in prior report | Status | Evidence | Source URL (tag) |
|---|---|---|---|---|
| 1 | AWS Transform custom agents cost $0.035/agent-minute; assessment free | **CONFIRMED**, with one nuance | "$0.035 / agent minute", idle time free. Windows, VMware and mainframe agents are "at no cost". .NET gets "up to 50,000 agent minutes" a month free. The mainframe page says "assessment and transformation, are available at no cost" | https://aws.amazon.com/transform/pricing/ [P]; https://aws.amazon.com/mainframe/ [V] |
| 2 | Q Developer charges $0.003/line | **CONFIRMED** | "$.003 per line of code submitted" beyond an allowance of 1,000 LOC/month (Free) or 4,000 LOC/user/month pooled (Pro). Java upgrades only | https://aws.amazon.com/q/developer/pricing/ [P] |
| 3 | RepoTransBench best method reaches 32.8% | **CONFIRMED (number); scope clarified** | "best-performing method achieves only a 32.8% success rate", scored by execution tests on 1,897 repos across 13 pairs of 7 *modern* languages. Dynamic→static scores below 10%. No VB6, COBOL or ASP. IEEE TSE 2026. Which method/LLM produced 32.8% is [U] | https://arxiv.org/pdf/2412.17744 [P]; https://doi.org/10.1109/tse.2025.3645056 [P] |
| 4 | SiS: 8,350 h total, 3,400 review/refactor, 1,300 testing | **CONFIRMED, with a correction** | "3,650 developer-hours to migrate the code, 3,400 hours for code review and refactoring", plus 1,300 hours of testing and €750k. 8,350 is a derived sum, not a stated figure. The vendor page says 650K lines; InfoQ says 950K. 2009 data | https://www.infoq.com/news/2009/12/Migrating-VB6-to-.NET/ [S→V]; https://www.vbmigration.com/casestudies/sis.aspx [V] |
| 5 | Code Architects retired VB Migration Partner; reason | **CHANGED; reason UNVERIFIABLE** | "VB Migration Partner has come to an end." Support continues "until December 31, 2026". Reason and continuing services: no evidence found | https://www.vbmigration.com/search_gcse/ [P] |
| 6 | Rocket acquired OpenText's app modernization business | **CONFIRMED** | Closed 1 May 2024; "total purchase price of $2.275 billion" | https://www.rocketsoftware.com/en-us/news/rocket-software-closes-2275b-acquisition-opentexts-application-modernization-and-connectivity [P] |
| 7 | Microsoft: VB6 runtime supported for life of supported Windows | **CONFIRMED** | "supported for the lifetime of supported Windows versions"; serious regressions and critical security fixes only; WOW only; IDE unsupported since 8 Apr 2008. Windows 11 and Server 2025 are named only by a secondary source | https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-basic-6/visual-basic-6-support-policy [P]; https://aicoservices.com/insights/vb6-end-of-support/ [S] |
| 8 | Konveyor: rules plus model-assisted remediation | **CHANGED (broader)** | Kantra analyses "Go, .Net, Node.js, and Java". Kai is model-agnostic, at v0.11.1. Its 2024 roadmap said "NOT suitable for production usage", and no evidence of GA was found | https://konveyor.io/ [P]; https://github.com/konveyor/kai/releases/tag/v0.11.1 [P]; https://konveyor.github.io/blog/2024/kai-roadmap-2024/ [P] |
| 9 | OpenRewrite covers substantial transformation work | **CHANGED (licensing)** | "OpenRewrite natively covers Java, Kotlin, and Groovy". The C#, JS and Python parsers are Moderne Source Available; some recipes are proprietary; downloads need authentication. **No OSS path for .NET** | https://moderne.ai/openrewrite [V]; https://github.com/openrewrite/rewrite [P]; https://docs.moderne.io/user-documentation/recipes/lists/latest-versions-of-every-openrewrite-module/ [P] |

## T2. Current demand (2025-26)

**Finding:** in 2025-26, funded demand is large and mostly enterprise or mainframe, and it buys **iterative, multi-step** programs. Lift-and-shift-first is a minority path, and hyperscalers give it away, so it should not be a product phase. No current, sourced evidence of VB6-specific budgets was found.

- **Deal sizes.**
  - Japan Post Bank's system renewal went to NTT Data for "257.4 billion yen" (2 Nov 2026) [S](https://xabcnews.com/reads/cc3bb9ad-a7ba-456f-a373-749fae2a24e2?lang=en).
  - The VA is seeking to replace an IBM COBOL mainframe system (7 Apr 2026; no value given) [P](https://sam.gov/opp/dc92502ec0e542a388bcfc34d1331a96/view).
  - GAO-25-107795 cites an IRS system with a "$549 million initial estimate" [S](https://migrationcost.com/mainframe-modernisation-cost).
  - Toyota NA is moving 40M+ COBOL LOC with AWS Transform [V](https://www.ciodive.com/news/ai-shifts-mainframe-modernization-strategy/825677/).
  - Kyndryl puts the average mainframe modernization cost at $7.2M [V](https://techchannel.com/modernization/kyndryl-2025-modernization-report/).
  - **A solo founder cannot prime any of these.**
- **SI offerings.** The field is crowded.
  - Wipro devNXT [V via S](https://keyholesoftware.com/top-ai-driven-legacy-modernization-services/).
  - Deloitte Ascend and TCS MasterCraft [V via S](https://www.startupbooted.com/leading-application-modernization-companies-for-enterprise-digital-transformation).
  - IBM watsonx Code Assistant for Z [V via S](https://devops.com/a-blog-post-about-cobol-just-cost-ibm-30-billion-heres-what-actually-happened).
  - ISG 2026 evaluated "56 providers" in US mainframe alone [P](https://www.businesswire.com/news/home/20260417107063/en/U.S.-Enterprises-Accelerate-Mainframe-Modernization).
- **Dated triggers.**
  - Windows 10 support ended 14 Oct 2025 [S](https://www.abtosoftware.com/blog/what-is-legacy-system-modernization).
  - .NET 8 and 9 support ended 10 Nov 2026 [S](https://pulsechronicles.com/article/top-10-legacy-application-modernization-services).
  - **VB Migration Partner support ends 31 Dec 2026** [P](https://www.vbmigration.com/search_gcse/).
  - Fujitsu's mainframe support ends in FY2035 [S](https://planetmainframe.com/2026/12/mainframe-modernization-across-four-markets/).
  - VMware exits are slow: 86% of firms are reducing their footprint, but only 4% have finished [V](https://www.channeldive.com/news/broadcom-vmware-migrations-costs-cloudbolt-report/812735/).
  - The VB6 runtime itself has **no** end date [P](https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-basic-6/visual-basic-6-support-policy).
- **Strategy mix.** This tests the lift-and-shift-first hypothesis.
  - Konveyor 2024 (stale): "Just 15% ... plan to go straight to refactoring". 47% plan to replatform then refactor, and 38% to rehost, replatform, then refactor [V](https://konveyor.io/modernization-report/).
  - Red Hat: "85% applications will be modernized using 2 or 3 iterative steps" [V](https://www.redhat.com/en/resources/app-modernization-report).
  - Kyndryl: "wholesale modernization projects are out; agile, iterative projects are in" [V](https://techchannel.com/modernization/kyndryl-2025-modernization-report/).
  - **Staged delivery is confirmed. Rehost-first is confirmed for only about 38%; replatform-first is the most common path.**
  - No neutral percentage split was found. An unsourced 50/25/25 split was not used [U](https://biztechbridge.com/insights/application-modernization-technology).
- **Implication.** Lift-and-shift is free: AWS's Windows and VMware agents cost nothing [P](https://aws.amazon.com/transform/pricing/) and MAP funds the assessment [V](https://aws.amazon.com/marketplace/pp/prodview-t55at3nnoxhso). Value starts at replatform/refactor, which is where the evidence problem sits.

## T3. Pricing reality

**Finding:** the market anchor for assessment is **$0 to the buyer**, because hyperscalers pay partners to do it. A paid $10k standalone assessment from an unknown vendor competes with free or funded ones. The $60k pilot is plausible only when sized by LOC.

| Offer | Price evidence | Source URL (tag) |
|---|---|---|
| AWS MAP Assess | "75%-100% funded by AWS" (partner listing). "For eligible organizations, AWS funds the assessment". Credits are "earned against consumption and milestones" | https://aws.amazon.com/marketplace/pp/prodview-t55at3nnoxhso [V]; https://stratus10.com/aws-migration-assessment-program [V]; https://opsiocloud.com/blogs/aws-migration-acceleration-program/ [S] |
| Microsoft Frontier Accelerate for Azure | "A funded migration and modernization assessment", delivered through specialized partners. **No amount published.** A 2025 partner blog gave "$23,300 to $38,900" for an assessment or POV; funding changed on 1 Jul 2026, so that figure is unconfirmed | https://azure.microsoft.com/en-us/solutions/azure-accelerate [P]; https://www.codify.com/blog/your-azure-project-just-got-a-major-co-investment-from-microsoft/ [S]; https://www.hbs.net/microsoft-funding [S] |
| Google RaMP | "baseline funding is 20% of the projected Annual Recurring Revenue", capped at $2M per workload. "credits to offset up to 30%". A free assessment was offered in 2022 (stale) | https://cloud.google.com/solutions/cloud-migration-program [V]; https://cloud.google.com/consulting/ramp-rapid-migration-and-modernization-program [V]; https://cloud.google.com/blog/products/cloud-migration/accelerate-your-migration-to-google-cloud-with-ramp [V] |
| Specialist vendors | Legacyleap: "$0 Assessment" in 3-5 days. Kainskep lists a free assessment; most marketplace listings show no price | https://www.legacyleap.ai/blog/gen-ai-powered-vb6-to-dot-net-modernization/ [V]; https://marketplace.microsoft.com/en-us/marketplace/consulting-services/kainskepsolutionsprivatelimited1701080983492.application_modernization [V] |
| Conversion tooling | GAPVelocity VBUC licence "$0.15 to $0.12 per line of code" (promo, undated). Q Developer $0.003/LOC | https://www.gapvelocity.ai/press/byteinsight-for-clarion-plus-vb6-promo [P]; https://aws.amazon.com/q/developer/pricing/ [P] |
| Delivery | VB6 at "$2 to $5 per effective line" tool-assisted and $5-13 for a rewrite, so a 150k-LOC app is about $300k-750k. Fixed-price single-app pilots: **no evidence found** | https://codedistrict.com/blog/vb6-migration-guide [S] |

**Revised price recommendation.** This is an experiment, not evidence.
1. **Assessment at $0 to the buyer, capped at 3-5 days.** This matches the Legacyleap and MAP anchors. Recover the cost through partner funding where eligible (needs-vishal #2) or through pilot conversion.
2. **Fixed-price "cutover evidence pilot" for one workflow, at $25k-40k.**
   - That band matches the only Microsoft POV funding figure found [S](https://www.codify.com/blog/your-azure-project-just-got-a-major-co-investment-from-microsoft/), which is stale.
   - At $2-5/LOC [S](https://codedistrict.com/blog/vb6-migration-guide), it equals a 5k-20k LOC slice.
   - Drop the report's $60k unless the slice is 12k-30k LOC.
3. **Price verification per accepted workflow** once two pilots exist, not per LOC. Translation per LOC is trending toward free (T7).

## T4. Startup landscape 2023-26

**Finding:** capital flows to **mainframe/COBOL and defense**, pitched on verification rather than translation. **No company was found claiming multi-cloud, agent-agnostic or interview-led intake.** That suggests buyer indifference more than an open opportunity (T5).

| Company | What / to whom | Money / status | Signal | Source URL (tag) |
|---|---|---|---|---|
| Hypercubic | COBOL modernization "with layered verification"; enterprises and government | $5.3M seed, Aug 2026 | Verification-led | https://www.hypercubic.ai/insights/hypercubic-raises-usd5-3m-to-build-the-future-of-mainframe-modernization [P] |
| Kodesage | On-prem COBOL/Oracle Forms understanding; banks and insurers | $6.6M seed, Jun 2026 | Data sovereignty | https://thenextweb.com/news/kodesage-6-6m-seed-legacy-software-modernisation [S] |
| Mechanical Orchard | Services plus the Imogen platform; "proving equivalence at every step" | $50M Series B, 2024 (stale) | Services-heavy | https://www.mechanical-orchard.com/insights/mechanical-orchard-secures-50-million-to-safely-transition-large-organizations-off-risky-legacy-software [P]; https://www.mechanical-orchard.com/platform [V] |
| Code Metal | Translation for defense/embedded | $125M Series B, Feb 2026 | High-assurance vertical | https://www.techbuzz.ai/articles/code-metal-raises-125m-series-b-for-ai-powered-defense-code-overhaul [S] |
| Moderne | OpenRewrite platform | $30M Series B, Feb 2025 | Monetizes by closing licences (T1 #9) | https://fintech.global/2025/02/12/moderne-raises-30m-series-b-to-accelerate-ai-powered-code-transformation/ [S] |
| Grit | Migration agent | Acquired by Honeycomb Apr 2025 and repurposed | A horizontal migration agent did not stand alone | https://www.prnewswire.com/news-releases/honeycomb-acquires-grit-and-expands-leadership-team-to-accelerate-customer-value-and-enterprise-growth-302425700.html [P] |
| Legacyleap | VB6→.NET and rehost; $0 assessment | Funding: no evidence found | Direct competitor in the report's wedge | https://www.legacyleap.ai/ [V] |
| Anthropic | Claude Code COBOL playbook, Feb 2026 | IBM fell about 13% that day | Labs are commoditizing translation | https://claude.com/blog/how-ai-helps-break-cost-barrier-cobol-modernization [P]; https://www.cnbc.com/2026/02/23/ibm-is-the-latest-ai-casualty-shares-are-tanking-on-anthropic-cobol-threat.html [S] |
| Swimm | "Application Understanding Platform" for COBOL/CICS/JCL, built for AI agents and analysts; on-prem option | ~$33.3M raised (round date [U]); Swimm 2.0 released Mar 2026 | Understanding layer, not translation | https://swimm.io/blog/swimm-2-0-the-understanding-platform-for-ai-modernization [V]; https://www.rtinsights.com/the-problem-with-mainframes-cobol-and-why-ai-can-help-modernization/ [S] |
| Phase Change Software | Deterministic extraction of COBOL business logic | Funding: no evidence found | Deterministic positioning against LLM "guesswork" | https://www.altexsoft.com/infographics/legacy-modernization-tools-compared/ [S] |
| EvolveWare (Intellisys) | Documentation and rules extraction across 20+ technologies, incl. COBOL, RPG, PowerBuilder and .NET | Funding: no evidence found; listed in Gartner's "AI-augmented code modernization tools" market | Breadth of languages without a cloud or agent claim | https://www.gartner.com/reviews/market/ai-augmented-code-modernization-tools [S] |
| Astadia | Mainframe-to-cloud migration services at fixed cost | Active 2026; services firm, not a startup | Fixed-price services persist | https://www.in-com.com/blog/top-cobol-modernization-vendors-in-2025-2026-from-legacy-to-cloud/ [S] |

Twelve companies are covered. CloudFrame, Heirloom, Tessl, Bloop, Factory and India-based startups returned no evidence within budget. No shutdowns were found, which does not mean there were none.

## T5. Neutral-layer prior art

**Finding:**
- Executor neutrality is a **feature that is already given away**.
- Cloud-neutral blueprints are a **cost center**.
- Independent behavioral-equivalence evidence is the **only candidate moat**, and nobody serves it for desktop or .NET.

- **(a) Executor abstraction is shipping.**
  - GitHub added Claude and Codex as coding agents, "included with your existing Copilot subscription" (preview, 4 Feb 2026) [P](https://blog.github.com/changelog/2026-02-04-claude-and-codex-are-now-available-in-public-preview-on-github/).
  - Google, Cognition and xAI are announced next [P](https://blog.github.com/news-insights/company-news/pick-your-agent-use-claude-and-codex-on-agent-hq/).
  - Konveyor Kai is model-agnostic [P](https://github.com/konveyor/kai/releases/tag/v0.11.1).
  - Buyers already get multi-agent choice at no extra cost.
- **(b) Cloud-neutral blueprints.**
  - Crossplane graduated from CNCF on 6 Nov 2025 [P](https://www.cncf.io/announcements/2025/11/06/cloud-native-computing-foundation-announces-graduation-of-crossplane/). Score and Radius are CNCF Sandbox [S](https://itnext.io/cncf-sandbox-projects-score-radius-a-better-together-story-from-a-workload-spec-to-kubernetes-73a5708728c6). Pulumi, OpenTofu and KubeVela were not checked.
  - No evidence was found of one app spec generating idiomatic AWS, Azure and GCP deployments in production.
  - Buyers standardize on one cloud, so maintaining reviewed modules for several providers is cost with no buyer.
- **(c) Behavioral equivalence.**
  - Google Dual Run checks "functional and nonfunctional performance equivalence" for mainframe only. No named customer was found [P](https://docs.cloud.google.com/mainframe-dual-run/docs/dual-run-overview).
  - Mechanical Orchard bundles equivalence into its own delivery [V](https://www.mechanical-orchard.com/platform). Hypercubic does the same [P](https://www.hypercubic.ai/insights/hypercubic-raises-usd5-3m-to-build-the-future-of-mainframe-modernization).
  - HFS: clients "cannot prove the new system behaves exactly like the one it replaces" [S](https://www.hfsresearch.com/research/hfs-services-as-software-hot-tech-mechanical-orchard/).
  - **For VB6, WinForms or .NET desktop on SQL Server: no evidence found of any equivalence product.**
- **(d) Accuracy on large legacy estates.** No vendor-neutral number was found.
  - RepoTransBench covers modern languages only [P](https://arxiv.org/pdf/2412.17744).
  - TRACTOR (C→Rust) has a published test design but no scores in the abstract [P](https://arxiv.org/abs/2609.25121). Its DARPA evaluation PDF was unreadable [U](https://raw.githubusercontent.com/DARPA-TRACTOR-Program/Reports/refs/heads/main/First_TRACTOR_Evaluation_Report.pdf).
  - COBOLEval tasks are function-sized [S](https://eurokommerz.at/blog/cobol-modernisation-with-a-local-llm/).
  - Swimm's own test of Claude Code on a government COBOL codebase was reported as 69-86% comprehension on small programs but 24-35% on large ones [S/V](https://axonactive.com/blog/how-dedicated-teams-are-changing-cobol-modernization-in-2026/). Accuracy falls with scale.
  - A UCL small-scale study favours a hybrid of rules and LLM [P](https://discovery.ucl.ac.uk/id/eprint/10231229/1/main.pdf).
  - This gap is exactly what an evidence product would fill.

## T6. Scope vs wedge

**Finding:** the evidence supports a wedge, not "every language, cloud, model". The neutral layers are either given away (agents) or unbought (clouds) (T5). Funded entrants converge on verification (T4).

The best wedge is **independent cutover evidence for Microsoft-stack line-of-business apps**: VB6, WinForms or .NET Framework on SQL Server, moving to Azure/.NET 10. It is sold to software vendors and to whoever does the translation (Copilot, AWS Transform, Claude Code or an SI).

Scores run 1-5, where 5 is best for the founder. Competition is scored inversely, so 5 means little competition.

| Wedge | Pain | Competition | Buyer reach | Founder can deliver | Total |
|---|---|---|---|---|---|
| **W1. Cutover evidence for MS-stack LOB apps (verification)** | 4: review and test were 56% of SiS hours ([S→V](https://www.infoq.com/news/2009/12/Migrating-VB6-to-.NET/)); equivalence is the stall ([S](https://www.hfsresearch.com/research/hfs-services-as-software-hot-tech-mechanical-orchard/)) | 4: no desktop/.NET equivalence product found | 3: via partners and vendors; Indian SIs reachable ([P](https://www.businesswire.com/news/home/20260417107063/en/U.S.-Enterprises-Accelerate-Mainframe-Modernization)) | 4: harness, replay, MCP and agent skills | **15** |
| W2. Report's wedge: VB6+SQL Server→C#/Azure delivery | 3: runtime supported ([P](https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-basic-6/visual-basic-6-support-policy)); orphaned VB Migration Partner users from 31 Dec 2026 ([P](https://www.vbmigration.com/search_gcse/)) | 2: Copilot, AWS Transform, VBUC, fecher, Legacyleap, twinBASIC | 3 | 2: needs a VB6 cutover veteran | 10 |
| W3. .NET Framework/WinForms→.NET 10 delivery | 3: .NET 8/9 end of support ([S](https://pulsechronicles.com/article/top-10-legacy-application-modernization-services)) | 1: Microsoft tooling plus partners ([P](https://learn.microsoft.com/en-us/partner-center/membership/specializations)) | 4 | 4 | 12 |
| COBOL/mainframe | 5 | 1: IBM, AWS, Google, Rocket, MO, Hypercubic, Kodesage | 1 | 1 | 8 |
| "Every language, cloud, model" | n/a | 1 | 1 | 1 | n/a |

**Runners-up:** W3 (reachable but undifferentiated) and W2 (fails on staffing).

**Staffing realism.** W2 needs a founder, a senior VB6 migration engineer, a verifier and a fractional cloud specialist, which means hiring before the first sale. VB6-veteran availability and rates were not researched. W1 needs none of that: the founder builds the recorder, replay, diff and reconciliation, the translator owns the code change, and a VB6 specialist reviews part-time.

**Verification as the product.** The evidence favours it over delivery. Translation cost is heading toward zero (T7), verification was already 56% of effort before LLMs, and platform tools only check builds and existing tests. It also lets SIs get sign-off without losing revenue to us. **What is unproven is the decisive part:** I found no evidence that anyone pays separately for verification. That is the kill risk, and a 30-day test can settle it.


## T7. Economics check

**Finding:** at real 2026 prices, tools and models are about 2-25% of delivery cost. **Labor drives margin. This is a services business until hours per accepted workflow fall across engagements.** The report's arithmetic is correct, but its price inputs fail.

**Real unit costs:**
- **AWS Transform:** $0.035 per agent-minute. AWS's own 50k-LOC .NET example takes about 2,800 minutes, which is about $98, or $0 inside the free .NET minutes [P](https://aws.amazon.com/transform/pricing/).
- **Q Developer:** $0.003/LOC, so 15k LOC costs $45 [P](https://aws.amazon.com/q/developer/pricing/).
- **VBUC:** $0.12-0.15/LOC, so 15k LOC costs $1,800-2,250 [P](https://www.gapvelocity.ai/press/byteinsight-for-clarion-plus-vb6-promo).
- **Claude list prices:** Opus 5.5 $4/$20, Sonnet 5.5 $2/$10 and Fable 5.2 $8/$40 per MTok [P](https://platform.claude.com/docs/en/about-claude/pricing).
- **GPT-5.3-Codex:** $1.75/$14. This comes from a cloudzero.com search snippet whose exact URL was not captured, so it is [S/U].
- **Agent tokens per LOC:** no evidence found.

So the right question is break-even, not an estimate. On Opus 5.5 uncached, $1,000 buys 250M input or 50M output tokens. Model cost passes 10% of a $30k pilot only above about 750M input tokens. The report's $750-1,000 allowance is adequate.

| Scenario (USD) | Revenue | Labor (report's $100/h; rate unsourced) | Tools + model | Contribution |
|---|---:|---:|---:|---:|
| A. Report's paid assessment | 10,000 | 45-75 h = 4,500-7,500 | 100-1,000 | 1,500-5,400 (15-54%) |
| B. Market-anchored assessment (T3) | 0 | 4,500-7,500 | 100-1,000 | **−4,600 to −8,500** (an acquisition cost) |
| C. Funded assessment/POV via an Azure partner, if eligible | 23,300-38,900 ([S](https://www.codify.com/blog/your-azure-project-just-got-a-major-co-investment-from-microsoft/); unconfirmed after Jul 2026) | not modelled; same hours as D | 100-1,000 | depends on hours; see D |
| D. Recommended evidence pilot | 25,000-40,000 | at a 50% margin, 95-200 h after ≤3,000 tools | ≤3,000 | 12,500-20,000 at the 50% target |
| E. Report's $60k pilot (never costed) | 60,000 | at a 50% margin, 270-290 h | 1,000-3,000 | 30,000 at target |

**Calibration.** SiS review and testing ran about 4.9 h per 1k LOC: 4,700 h for 950k LOC in 2009 [S→V](https://www.infoq.com/news/2009/12/Migrating-VB6-to-.NET/). At that rate a 15k-LOC slice needs about 74 h before the harness, reconciliation and cutover. Scenario D's 95-200 h works only if the harness is reused, and that reuse is the product hypothesis to measure.

**Where the report fails:**
1. It prices a standalone assessment at $10k despite $0 and funded anchors.
2. The $60k pilot is never costed.
3. "200 qualified firms" and the $100/h rate are unsourced.
4. The $225k bookings scenario is non-recurring and capacity-bound. Nine assessments plus 2.25 pilots need about 620-1,330 founder-hours (rows A and D/E).
5. Its SiS logic that "conversion is 44%" is right (3,650/8,350). But AI makes conversion nearly free, so verification's share of the remaining effort rises toward 100%. This strengthens W1.

The rest of its arithmetic holds.

**Product or services?** Services in disguise for at least the first engagements: labor is about 75-98% of cost in rows A-E. It becomes a product only if hours per accepted workflow fall materially from engagement 1 to engagement 5 at comparable quality (go/no-go metric in verdict.md).

## T8. Go-to-market gap

**Finding:** current buyers sit at tool or support cliffs and inside translator-led programs. Most partners compete on delivery and become allies only for an evidence product.

**Ten current buyer types or communities:**
1. VB Migration Partner users, orphaned on 31 Dec 2026 [P](https://www.vbmigration.com/search_gcse/).
2. Enterprise VB6 shops evaluating twinBASIC (issue #2569, 30 Nov 2026). They are on a competing path but still need proof of equivalence [P](https://github.com/twinbasic/twinbasic/issues/2569).
3. Owners of .NET 8/9 apps, out of support since 10 Nov 2026, reached through .NET user groups and Microsoft partners [S](https://pulsechronicles.com/article/top-10-legacy-application-modernization-services).
4. Owners of desktop LOB apps (VB6, PowerBuilder, Delphi) after Windows 10's end of support [S](https://www.abtosoftware.com/blog/what-is-legacy-system-modernization).
5. Appeon PowerBuilder subscribers moving to PB 2025 R2 [V](https://www.appeon.com/products/powerbuilder/migrating-to-pb).
6. US federal programs under GAO-25-107795, e.g., the VA COBOL replacement [P](https://sam.gov/opp/dc92502ec0e542a388bcfc34d1331a96/view). The way in is as a verification subcontractor to the primes.
7. Japanese financial institutions facing the Fujitsu mainframe exit [S](https://planetmainframe.com/2026/12/mainframe-modernization-across-four-markets/), plus the Japan Post Bank program [S](https://xabcnews.com/reads/cc3bb9ad-a7ba-456f-a373-749fae2a24e2?lang=en).
8. VMware exiters: 86% are reducing their footprint and 4% have finished [V](https://www.channeldive.com/news/broadcom-vmware-migrations-costs-cloudbolt-report/812735/). They rehost first and modernize next.
9. Banks and insurers with COBOL/Oracle Forms that need on-prem AI (Kodesage's segment) [S](https://thenextweb.com/news/kodesage-6-6m-seed-legacy-software-modernisation).
10. Customers of AWS Transform or Copilot modernization (e.g., Toyota NA) who need independent equivalence evidence [V](https://www.ciodive.com/news/ai-shifts-mainframe-modernization-strategy/825677/).

Indian GCCs and NASSCOM members: no evidence found. Test them in interviews.

**Five channel partners:**

| Partner | Role | Ally or competitor | Source URL (tag) |
|---|---|---|---|
| Microsoft "App Modernization on Microsoft Azure" specialists | Gate to Azure funding | Compete on delivery; **ally** as buyers of evidence packs | https://learn.microsoft.com/en-us/partner-center/membership/specializations [P]; https://partner.microsoft.com/en-us/partnership/specialization/app-modernization-on-microsoft-azure [P] |
| AWS Transform and mainframe-competency SIs (Cognizant, Capgemini, DXC, IBM) | Run translation at scale | Competitors on delivery. Ally for verification is an inference with no evidence | https://aws.amazon.com/transform/partners/ [V] |
| ISG-ranked Indian SIs (LTM, Tech Mahindra, HCLTech; earlier Mphasis, Hexaware) | Reachable from Delhi | Competitors; **best subcontract target** for verification | https://www.businesswire.com/news/home/20260417107063/en/U.S.-Enterprises-Accelerate-Mainframe-Modernization [P]; https://www.businesswire.com/news/home/20250325338472/en/U.S.-Firms-Embrace-GenAI-to-Migrate-Update-Mainframes [P] |
| GAPVelocity (VBUC) and fecher (vbPORTER) | Converter vendors | Competitors in W2. Natural **allies** in W1, because their output needs acceptance evidence | https://www.gapvelocity.ai/press/byteinsight-for-clarion-plus-vb6-promo [P]; https://codedistrict.com/blog/vb6-migration-guide [S] |
| Code Architects (VB Migration Partner) | Orphaned customer base | **Ally/referral**. Whether its services continue is [U] | https://www.vbmigration.com/search_gcse/ [P] |

VB6/.NET delivery competitors include Legacyleap [V](https://www.legacyleap.ai/blog/gen-ai-powered-vb6-to-dot-net-modernization/), QServices [V](https://www.qservicesit.com/services/application-modernization) and ModLogix [V](https://modlogix.com/blog/vb6-is-still-alive-in-2025-but-should-you-keep-it/).

## Challenge

**(a) The report is too cautious; build the platform now.** Translation is collapsing toward zero. AWS charges $0.035 per agent-minute [P](https://aws.amazon.com/transform/pricing/), agents come bundled with Copilot [P](https://blog.github.com/changelog/2026-02-04-claude-and-codex-are-now-available-in-public-preview-on-github/), and Anthropic's COBOL post [P](https://claude.com/blog/how-ai-helps-break-cost-barrier-cobol-modernization) knocked about 13% off IBM's share price [S](https://www.cnbc.com/2026/02/23/ibm-is-the-latest-ai-casualty-shares-are-tanking-on-anthropic-cobol-threat.html). Whoever owns orchestration and evidence across these free translators captures the value, and that window closes once the platforms ship their own verification. Investors back platforms, not boutiques, and a services-first solo founder hits a capacity ceiling and never builds a data flywheel.

**(b) The report is still too ambitious.** Its wedge (W2) needs a VB6 cutover veteran and a team before any revenue. It prices a $10k assessment where others charge $0 [V](https://www.legacyleap.ai/blog/gen-ai-powered-vb6-to-dot-net-modernization/), and it sells migration into a crowded field. The VB6 runtime has no end date [P](https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-basic-6/visual-basic-6-support-policy), so buyer urgency varies case by case, and SOC 2 and source-access approvals stall a solo founder. A cheaper test is to subcontract verification hours to one SI that is already translating, with no product at all.

**What I believe: (b), narrowed into a verification pivot, without (a)'s platform.** (a) is right that translation is commoditizing and that owning a layer matters. But its multi-agent evidence cuts the other way: GitHub giving agent choice away is exactly why neutrality is not sellable. No buyer evidence supports multi-cloud. (b) is right about staffing and price anchors. So: build only the evidence harness for one stack, sell it through the translators, and prove repeat demand before any platform.

## Not covered (retrieval stopped at the 80% line)

- OpenAI's official prices
- TRACTOR scores
- The Windows versions Microsoft names for VB6
- Code Architects' reason for retiring the tool
- Konveyor GA status
- Pulumi, OpenTofu and KubeVela
- SI rate cards
- A neutral strategy split
- UK and Indian tenders
- Standalone verification spend (open-questions.md)
