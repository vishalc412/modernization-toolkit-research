# Report: stress-test of the prior desk report (10 Dec 2026)

Findings come first, and the prior report is not restated (see `work/digest.md`).
- **Tags:** [P] primary, [V] vendor-claim, [S] secondary, [U] unverified. All accessed 2026-12-10; full list in `sources.md`.
- **NEF** = no evidence found.
- **Retrieval stopped** at 48/60 searches and 31/40 fetches (`work/log.md`).

## Bottom line
The evidence supports a **narrow, services-led wedge built around verification**, not an "every language, cloud, model" platform:
- **Agent choice is commoditised.** GitHub already runs Claude and Codex side by side.
- **Cloud neutrality is unproven** in production.
- **Conversion is increasingly free** from hyperscalers.

What stays scarce is **evidence that a migrated slice behaves like the old one**, and that scarcity grows with codebase size. **Decision: PIVOT.**

## T1. Claim verification

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| 1a | AWS Transform $0.035/agent-minute | **CONFIRMED** | Billed in 1-minute increments. Assessment, Windows, mainframe and VMware agents are **free**. AWS-managed .NET gets 50,000 free minutes a month. Future capabilities "may" become paid. [P] [pricing](https://aws.amazon.com/transform/pricing/) |
| 1b | Q Developer $0.003/line | **CONFIRMED, narrower** | Applies above an allowance of 1,000 LOC/user/month (Free) or 4,000 (Pro, pooled), and to **Java upgrades only**. [P] [pricing](https://aws.amazon.com/q/developer/pricing/) |
| 2 | RepoTransBench 32.8% | **CHANGED** (32.8% headline confirmed; benchmark scope changed) | The TSE 2026 version has 1,897 samples across 13 language pairs, averaging 2,394 LOC (v1 had 100 repos). The 32.8% comes from the paper's own RepoTransAgent, scored by execution tests (compile plus functional). **No legacy languages** are included. Dynamic-to-static translation scores under 10%. Backbone model: NEF. [P] [arXiv 2412.17744](https://arxiv.org/html/2412.17744) |
| 3 | SiS 8,350 h; 3,400 review; 1,300 test | **UNVERIFIABLE** | vbmigration.com was blocked to our fetcher. Snippets confirm 950k lines, 9 months, 8,350 h and 56% for test plus review [S [InfoQ](https://www.infoq.com/news/2009/12/Migrating-VB6-to-.NET/)]. The 3,400/1,300 split and the €750k figure: NEF. The source is a 2009 case, so stale. |
| 4 | Code Architects retired its tool, and why | **UNVERIFIABLE** | The retirement date and reason: NEF. The company still sells VB migration services [V [site](https://codearchitects.com/en/software-development/visual-basic-applications-migration/)]. |
| 5 | Rocket acquired OpenText AMC | **CONFIRMED** | The $2.275B deal closed per a release dated 1 May 2024 [P [release](https://www.rocketsoftware.com/en-us/news/rocket-software-closes-2275b-acquisition-opentexts-application-modernization-and-connectivity)]. |
| 6 | VB6 runtime statement | **CONFIRMED** | The IDE has been unsupported since 2008. Runtime files are "supported for the lifetime of supported Windows versions", and Windows 11 is listed. [P [statement](https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-basic-6/visual-basic-6-support-policy)] |
| 7 | Konveyor / OpenRewrite scope | **CHANGED** | Open-source OpenRewrite covers Java, Kotlin, Groovy and config formats only. C#, JS, Python and COBOL are available via Moderne under a source-available licence. [P [docs](https://docs.openrewrite.org/reference/supported-languages)] Konveyor's Kantra analyses Go, .NET, Node.js and Java. Its AI tool, Kai, is "experimental". [V [site](https://konveyor.io/), [operator](https://github.com/konveyor/operator)] |

Implication: the free tier matters more than the prices. Neither Konveyor nor open-source OpenRewrite covers VB6, Delphi or PowerBuilder.

## T2. Current demand (2025–2026)

**Finding: demand is real and funded, but only one pool is reachable for a solo founder. Buyers say they want lift-and-shift first; how often they modernize after rehosting is NEF.**

1. **Big public programmes go to primes.**
   - Deloitte won FAA ATLAS: ceiling $488.2M, 6 Nov 2026 [S [Nextgov](https://www.nextgov.com/modernization/2026/11/deloitte-wins-488m-faa-modernization-challenge-contract/417128/)].
   - CACI won a VA contract of up to $308M [V [CACI](https://investor.caci.com/2026-07-08-CACI-Delivers-Network-Modernization-and-Sustainment-to-the-Department-of-Veteran-Affairs)].
   - Deloitte won a $278.5M Navy contract [S [GovConWire](https://www.govconwire.com/articles/deloitte-488m-faa-atlas-legacy-it-modernization-contract)].
   - The Technology Modernization Fund has put ~$1.03B into 68 projects [P [GAO](https://www.gao.gov/products/gao-26-107737)].
   - A solo founder can reach these only as a subcontractor.
2. **VMware exits are phased rehosts.**
   - CloudBolt (Feb 2026): 86% are reducing VMware use [S [CIO](https://www.cio.com/article/4133938/some-enterprises-are-dropping-vmware-just-not-all-at-once-2.html)].
   - A Rimini-commissioned survey: 90% are exploring alternatives [S [Register](https://www.theregister.com/virtualization/2026/10/07/nine-in-10-vmware-customers-eye-the-exit-as-licensing-bills-bite/5301591)].
   - AWS's VMware migration agent is free (T1).
3. **Desktop line-of-business apps are the wedge pool.**
   - One vendor, GAPVelocity, logged 1,105 inquiries from Aug 2025 to Aug 2026. 67.6% concerned VB6, and the median VB6 app was 124k LOC [V [GAPVelocity](https://www.gapvelocity.ai/blog/new-research-visual-basic-6-drives-two-thirds-of-legacy-modernization-demand)]. This is competitor lead data, not deals.
   - Dated triggers: Windows 10 support ended 14 Oct 2025 [P [MS Learn](https://learn.microsoft.com/en-us/dotnet/framework/install/on-windows-and-server)]. .NET 8 ended 10 Nov 2026 [S [Loadsys](https://www.loadsys.com/blog/net-8-end-of-support/)]. Windows Server 2016 ends 12 Jan 2027 [S [Metwaves](https://www.metwaves.com/blog/net-framework-4-8-end-of-life)].
   - The VB6 runtime itself has no deadline.
4. **Mainframe buyers are short of talent.** 70% struggle to hire and 74% rely on third parties [V [Kyndryl](https://www.prnewswire.com/news-releases/kyndryl-survey-reveals-that-mainframe-modernization-projects-deliver-2-3x-return-on-investment-302549099.html)].

**Mix.**
- No strategy dominates; replatform leads at 20% [V, 2024, [Konveyor](https://konveyor.io/modernization-report/)].
- Red Hat: 85% of apps are modernized in 2–3 steps [V [Red Hat](https://www.redhat.com/en/resources/app-modernization-report)].
- A "32% rehost" figure could not be traced [U [AspireNXT](https://www.aspirenxt.com/post/lift-and-shift-migration-done-right-the-first-time)].
- Azure's Cloud Adoption Framework advises rehosting a workload that will stay unchanged for ≥2 years [S [Consilien](https://consilien.com/news/lift-and-shift-vs-refactor)].

**Test result:** buyers state a step-wise intent, but nothing measures whether they follow through [S [DZone](https://dzone.com/articles/post-migration-modernization)]. For a VB6 desktop client, lift-and-shift mostly means virtual-desktop hosting (my inference). That is a weak Phase 1 product.

**SI offerings.** The named SI platforms appear only in listicles [S [Keyhole](https://keyholesoftware.com/top-ai-driven-legacy-modernization-services/)]. Accenture and ServiceNow launched a legacy-migration offering [V [ServiceNow](https://newsroom.servicenow.com/press-releases/details/2026/ServiceNow-and-Accenture-launch-AI-powered-services-to-accelerate-the-shift-from-legacy-risk-platforms-to-agentic-AI/default.aspx)]. HFS reports buyers are sceptical of "50% faster" claims [S [HFS/EY](https://www.ey.com/content/dam/ey-unified-site/ey-com/en-gl/about-us/analyst-relations/documents/ey-gl-horizons-report-legacy-application-modernization-services-10-2025.pdf)]. SI prices: NEF.

## T3. Pricing reality

**Finding: paid assessments are publicly priced above the report's assumption, but hyperscaler partners can make them free to the buyer.**

| Offer (seller list price, [V], undated) | Price | Scope |
|---|---|---|
| [Simform](https://marketplace.microsoft.com/en-cy/product/simform.app-modernization-assessment) | US$3,600 | assessment |
| [Covenant App Health Check](https://marketplace.microsoft.com/es-ve/product/ctp.covenant-app-health-check) | ~$8,900 fixed | 2 weeks, one app |
| [ABCloudz](https://marketplace.microsoft.com/en-us/marketplace/consulting-services/abcloudzinc1621371814530.app_modernization) | $22,050 | assessment |
| [SoftwareOne](https://marketplace.microsoft.com/en-us/marketplace/consulting-services/software-one.application_modernization_advisory) / [WinWire](https://marketplace.microsoft.com/en-us/marketplace/consulting-services/winwire-1937601.application-modernization-assessment) | $25,000 each | assessment |
| [PlainConcepts](https://marketplace.microsoft.com/en-us/marketplace/consulting-services/plainconcepts1591019990435.app-modernization-assess) | A$20,233 | assessment |
| [Perficient](https://marketplace.microsoft.com/en-us/product/perficient.perficient_azure_app_mod) | $50,000 | 30 days |
| [MNP](https://marketplace.microsoft.com/en-us/marketplace/consulting-services/t4g.mnp_appmodernization_poc) | CA$40,000 | **PoC sprint** |
| [iWebCoder](https://iwebcoder.com/legacy-application-modernization) | from $12,000 | small VB6/ASP rebuilds |

**Free or funded alternatives:**
- The AWS Transform assessment is free [P [pricing](https://aws.amazon.com/transform/pricing/)].
- AWS's migration programme (MAP) assessment phase is marketed as "75%-100% funded by AWS" [V [Loka](https://aws.amazon.com/marketplace/pp/prodview-t55at3nnoxhso)], and it requires a partner [S [Tech42](https://www.tech42consulting.com/faqs/what-is-aws-map-funding)].
- Microsoft funds assessments via partners [P [Frontier Accelerate](https://azure.microsoft.com/en-us/solutions/frontier-accelerate), [ISV Success](https://learn.microsoft.com/en-us/partner-center/membership/faq-isvsuccess)].
- Google RaMP: not covered.

**Revised prices:**

| Offer | Revised price | Anchor |
|---|---|---|
| Single-app assessment (2 weeks) | **$8.5k–$10k** | Covenant |
| Portfolio assessment | **$20k–$25k** | Four listings |
| Pilot | **$35k–$45k fixed** | MNP |

The report's **$60k pilot has no comparable**. Sell via a funded partner where possible.

## T4. Startup landscape 2023–2026

**Finding: money flows to code understanding, mainframe work and deterministic refactoring. No startup was found claiming multi-cloud plus multi-agent plus interview-led intake. This is not proven absent: 13 candidates were unchecked.**

| Company | Sells | Funding / status |
|---|---|---|
| [CoreStory](https://www.businesswire.com/news/home/20251028246851/en/CoreStory-Raises-$32-Million-Series-A-to-Modernize-the-Worlds-Legacy-Software-with-AI-for-Code-Intelligence) | Legacy code intelligence | $32M Series A, Oct 2025 [P] |
| [Moderne](https://moderne.ai/press/moderne-secures-30m-to-drive-billions-in-enterprise-code-modernization-savings) | OpenRewrite platform; LST used by Amazon Q, Copilot | $30M Series B, Feb 2025 [P] |
| [Mechanical Orchard](https://www.mechanical-orchard.com/insights/mechanical-orchard-secures-50-million-to-safely-transition-large-organizations-off-risky-legacy-software) | Mainframe service + Imogen | $50M Series B, Aug 2024 [P, stale] |
| [Hypercubic](https://siliconangle.com/2026/08/18/hypercubic-raises-5-3m-map-rewrite-legacy-cobol-apps-ai-agents/) | COBOL rewrite agents (YC) | $5.3M seed, Aug 2026 [S] |
| [Code Metal](https://www.cnbc.com/2025/11/12/ai-startup-code-metal-raises-36-million-in-funding-round-led-by-accel.html) | Edge/defence code translation | $36.5M, Nov 2025 [S] |
| [Kodesage](https://www.eu-startups.com/2025/01/kodesage-raises-e2-3-million-to-revolutionise-legacy-software-modernisation-with-ai/) | Legacy documentation, in-customer deployment | €2.3M pre-seed 2025; [$6.6M seed](https://app.dealroom.co/news/note/kodesage-raises-6-6m-to-drag-enterprise-legacy-software-into-the-ai-era-without-it-leaving-the-building) [S] |
| [Grit.io](https://x.com/morgantepell/status/1910389128878846406) | AI codemods | Acquired by Honeycomb Apr 2025 [P]; sunset [reported](https://tracxn.com/d/companies/grit/__SJADmlRUOigWPK0a4p-58mk9mDAxKy13QuUdvRwtmPI) [S] |
| [Cognition Devin](https://cognition.com/blog/devin-annual-performance-review-2025) | Horizontal agent; [MongoDB modernizations](https://www.streetinsider.com/Corporate+News/MongoDB+and+Cognition+launch+tool+to+speed+legacy+code+migration/27118067.html) | Goldman, Santander, Nubank [V] |
| [Modelcode (Morph)](https://blog.modelcode.ai/p/top-legacy-application-modernization-platforms) | Behaviour-checked milestone migrations | Funding NEF [V] |
| [Legacyleap](https://www.legacyleap.ai/blog/legacy-code-modernization/) | Modernization | Funding NEF [V] |

**Lessons (my inference):**
- Standalone tooling gets absorbed (Grit).
- Horizontal agents now sell migrations (Devin).
- Funded entrants sell understanding and evidence.
- The closest analogue is Modelcode. Pivots and shutdowns: NEF.

## T5. Neutral-layer prior art

**Finding: being agent-neutral is a feature someone else already ships; being cloud-neutral is a cost centre; equivalence evidence is the only candidate moat.**

- **(a) Agent abstraction ships in a real product.** GitHub Agent HQ was announced Oct 2025 [P [GitHub](https://blog.github.com/news-insights/company-news/welcome-home-agents/)]. It added Claude and Codex on 4 Feb 2026 [P [GitHub](https://blog.github.com/news-insights/company-news/pick-your-agent-use-claude-and-codex-on-agent-hq/)]. It is in **public preview** on paid plans [P [Docs](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents)], with model selection since Apr 2026 [S [blog](https://codex.danielvaughan.com/2026/04/16/codex-as-github-coding-agent-agent-hq-model-selection-cloud-review/)]. OpenRewrite also provides tools for "LLM coding agents" [P [rewrite](https://github.com/openrewrite/rewrite)].
- **(b) Cloud-neutral blueprints.**
  - Crossplane graduated from the CNCF in Nov 2025 [P [CNCF](https://www.cncf.io/announcements/2025/11/06/cloud-native-computing-foundation-announces-graduation-of-crossplane/)], with Nike and SAP among adopters [P [TOC](https://github.com/cncf/toc/issues/1788)].
  - Same app on 2+ clouds: NEF.
  - Radius is still a Sandbox project and Azure-led [P [CNCF](https://www.cncf.io/projects/radius/)]; a reviewer calls it "not worth adopting" off Azure [S [review](https://devopsboys.com/blog/radius-application-platform-kubernetes-review-2026)].
  - Score is a Sandbox project [S [ITNEXT](https://itnext.io/cncf-sandbox-projects-score-radius-a-better-together-story-from-a-workload-spec-to-kubernetes-73a5708728c6)].
  - Each cloud's module still needs its own identity, network and restore tests.
- **(c) Behavioural-equivalence tooling.** Google Dual Run (built with Santander [S [TechCrunch](https://techcrunch.com/2022/10/11/google-cloud-announces-dual-run-to-ease-mainframe-migration-to-cloud/)]) runs a 6–12-month parallel phase on supported mainframe stacks [V [white paper](https://services.google.com/fh/files/misc/google-cloud-dual-run-white-paper-mainframe-mod.pdf), stale]. A desktop or .NET equivalent: NEF.
- **(d) Accuracy on large estates.**
  - RepoMod-Bench (Feb 2026; authors at Modelcode): agent pass rate falls from **91.3% (<10k LOC) to 15.3% (>50k LOC)** [P [arXiv 2602.22518](https://arxiv.org/abs/2602.22518)].
  - COBOL→Java on 326 small programs: rule-based tools pass 86.4% of tests, an LLM 55.2% [P [UCL](https://discovery.ucl.ac.uk/id/eprint/10231229/1/main.pdf)].

## T6. Scope vs wedge (lead analysis)

**Finding: the evidence supports one wedge, not the universal platform.** Scores are 1–5, where 5 is best; for competition, 5 means least competition.

| Candidate | Pain | Competition | Reach | Ability | Total |
|---|---|---|---|---|---|
| **A. Verified slice modernization of Microsoft-stack apps (VB6/WinForms/.NET Fx + SQL Server), ISVs and mid-market, customer's cloud** | 4 (VB6 demand, Win10/Server 2016 dates) | 3 (GAPVelocity, TSRI, $12k shops; no desktop verifier found) | 3 | 3 (needs VB6 subcontractor) | **13** |
| B. Verification-as-a-service for SIs and in-house teams | 2 (no evidence of separate purchase) | 4 (Dual Run is mainframe-only) | 2 | 5 | **13** |
| C. .NET Framework → .NET 10 upgrades | 4 | 1 (free Copilot / AWS .NET) | 4 | 4 | **13** |
| D. VB6-only on Azure (report's wedge) | 3 | 3 | 3 | 2 | 11 |
| E. PowerBuilder / Delphi / Clarion | 3 (PB median app ~1M LOC [V [GAPVelocity](https://www.gapvelocity.ai/blog/new-research-visual-basic-6-drives-two-thirds-of-legacy-modernization-demand)]) | 3 ([PowerServer](https://www.appeon.com/products/powerserver), [Delphi 13](https://www.gapvelocity.ai/blog/delphi-pros-cons-and-what-modernization-means)) | 2 | 2 | 10 |
| F. VMware-exit rehost | 4 | 1 | 3 | 2 | 10 |
| G. COBOL / mainframe | 5 | 1 | 1 | 1 | 8 |

**Recommended wedge: A.** It widens the report's VB6 wedge to the whole Microsoft desktop estate, which has the same buyer. It uses the customer's existing cloud. It is differentiated by B's verification harness, with **free incumbent converters plus Claude or Codex as executors**. A, B and C tie on points; A is the only one with both a paying buyer and an uncovered gap.

**Runners-up:**
- **B** becomes the product if buyers prefer their SI to execute.
- **C** is a door-opener only inside A, because the conversion itself is free.

**Verification as the product** is the right core but an unproven SKU. Test it by quoting it standalone to two partners.

**Staffing.** You are not the VB6 cutover architect the report assumes, and hiring one before revenue is unrealistic. Subcontract that role (needs-vishal #4).

## T7. Economics check (lead analysis)

**Finding: the report's arithmetic is right but its inputs fail. Model cost is ≤8% of price and labor decides margin, so this is a services business until reuse cuts hours.**

**Inputs.**
- *Token prices* (per million input/output, secondary sources):
  - Claude Sonnet 5.5 $2/$10 and Fable 5.2 $8/$40 [S [Sentra](https://www.sentra.app/articles/claude-api-pricing)].
  - GPT-6.2 Sol $2/$10 and Astra $8/$40 [S [Layer3](https://www.layer3labs.io/guides/gpt-6-2-pricing)].
  - Price parity gives no reason to switch agents.
- *AWS Transform custom work:* $0.035/min [P [pricing](https://aws.amazon.com/transform/pricing/)].

**Assumptions (not evidence).**
- *Assessment tokens:* a 124k-LOC app at ~10 tokens per line, re-read 5–25 times, means 5–30M tokens in and 0.5–2M out: **$15–$320**.
- *Pilot tokens:* 50–300M in and 3–15M out: **$130–$3,000**.
- *Labor:* $100/h (the report's rate) or $40/h (a hypothetical Delhi rate; no rate data was found).

| Scenario | Price | Labor | Model | Pre-sales 20 h | Contribution |
|---|---:|---:|---:|---:|---:|
| Report base, 45 h | 10,000 | 4,500 | 750 | 0 | 4,750 (47.5%) |
| Single app, 120 h @ $100 | 8,900 | 12,000 | 300 | 2,000 | **−5,400 (−61%)** |
| Single app, 120 h @ $40 | 8,900 | 4,800 | 300 | 800 | 3,000 (34%) |
| Portfolio, 200 h @ $100 | 24,000 | 20,000 | 1,000 | 2,000 | 1,000 (4%) |
| Portfolio, 200 h @ $40 | 24,000 | 8,000 | 1,000 | 800 | 14,200 (59%) |
| Pilot, 500 h @ $100 | 40,000 | 50,000 | 3,000 | 0 | **−13,000 (−33%)** |
| Pilot, 420 h @ $40 + 80 h specialist @ $100 | 40,000 | 24,800 | 3,000 | 0 | 12,200 (31%) |

**Where the report fails:**
1. Its 45 hours cannot deliver three roles over 10 days plus a replayed scenario. 80–160 h is realistic. At $100/h, a 50% margin on $8.9k allows only ~41 h.
2. It does not cost pre-sales or source-access delays.
3. The $60k pilot has no cost table and no comparable.
4. "200 firms" is unsourced, and the figure ignores funded assessments.
5. The model allowance is ~2–65× the modelled token cost.
6. $225k a year of bookings cannot fund the report's own four or more roles. Even at $40/h, one full-time person costs ~$80k.

**Product or services?** Services in disguise. Tooling is 0.2–8% of price and labor is 33–125%. It becomes a product only if the harness gets an assessment under ~40 h.

## T8. Go-to-market gap

| # | Current buyer type / community | Evidence | Relationship |
|---|---|---|---|
| 1 | VB6 app owners in finance, ops, manufacturing | [GAPVelocity](https://www.gapvelocity.ai/blog/legacy-code-research-report) [V] | Buyer |
| 2 | Microsoft-stack ISVs | [ISV Success](https://learn.microsoft.com/en-us/partner-center/membership/faq-isvsuccess) modernization scenarios [P] | Buyer; program is an ally |
| 3 | Windows Server 2016 / .NET Fx owners (Jan 2027) | [Covenant](https://marketplace.microsoft.com/es-ve/product/ctp.covenant-app-health-check) [V] | Buyer |
| 4 | PowerBuilder shops | [Appeon survey 2025](https://www.powerbuilder.eu/powerbuilder-blog/690-appeon-powerbuilder-survey-2025) [S] | Buyer; Appeon partly competes |
| 5 | Delphi shops | [Delphi 13](https://www.gapvelocity.ai/blog/delphi-pros-cons-and-what-modernization-means) [V]; [1.8% proficiency](https://isdelphidying.com/) [S] | Buyer |
| 6 | Clarion shops | Clarion drew more inquiries than Delphi [V [GAPVelocity](https://www.gapvelocity.ai/blog/legacy-code-research-report)] | Buyer |
| 7 | California SOS, California ABC, Oregon pension | [RFI 26-004](https://starbridge.ai/rfp/request-for-information-rfi-26-004-cbc-online-modernization), [RFI 25-0166](https://govtribe.com/file/government-file/rfi-25-0166-lsr-attachments-dot-pdf), [RFP](https://www.govcb.com/government-bids/RFP-FOR-CONSULTANT-SERVICES-FOR-AND-23379626.htm) [S] | Buyer, via primes |
| 8 | US federal (FAA, VA, TMF) | [Nextgov](https://www.nextgov.com/modernization/2026/11/deloitte-wins-488m-faa-modernization-challenge-contract/417128/), [GAO](https://www.gao.gov/products/gao-26-107737) | Primes compete or subcontract |
| 9 | VMware-exit organisations | [CIO](https://www.cio.com/article/4133938/some-enterprises-are-dropping-vmware-just-not-all-at-once-2.html) [S] | Rehost buyer; commodity |
| 10 | Japanese firms under METI's legacy push | [AityTech](https://aitytech.com/blog/guides/legacy-dragon-beyond-cobol-vb6-powerbuilder/) [S, stale] | Buyer; language barrier |

India BFSI/GCC and UK/EU public sector: NEF.

**Channel partners:**

| Partner | Role |
|---|---|
| [Microsoft ISV Success/AMMP](https://azure.microsoft.com/en-us/blog/migrate-and-modernize-with-azure-to-power-innovation-across-the-entire-digital-estate/) [P] | **Ally**: funding and co-sell |
| [SoftwareOne ISV program](https://www.softwareone.com/en-us/partner-programs/isvs) [V] | **Ally or competitor**: possible verification subcontract buyer |
| [Invisory](https://invisory.co/resources/blog/microsoft-cloud-partner-programs-what-isvs-need-to-know/) [S] | **Ally**: marketplace listing |
| [GAPVelocity](https://www.gapvelocity.ai/blog/legacy-code-research-report) [V] | **Competitor** on conversion; possible verification buyer (untested) |
| [Appeon](https://www.appeon.com/products/powerserver) [P] | **Hybrid**: "not a code conversion solution" |

## Challenge

**(a) The report is too cautious; build the platform now.**
- GitHub shipped an agent-neutral layer in about four months [P [GitHub](https://blog.github.com/news-insights/company-news/pick-your-agent-use-claude-and-codex-on-agent-hq/)].
- Tokens at $2/$10 make execution nearly free.
- 1,105 inquiries a year at one vendor suggest demand may exceed boutique capacity (my inference).
- Investors are funding adjacent layers (CoreStory, Hypercubic).
- Each quarter spent on hand-delivered assessments lets Copilot and AWS close the verification gap, and services-first founders rarely escape services.
- One strong AI engineer could build a thin platform: job contract, executor adapters, evidence store and replay runner. That platform would itself sell.

**(b) The report is still too ambitious.**
- Wedge A needs VB6, COM and desktop skills you lack.
- It competes with free, partner-funded assessments and $12k rebuild shops.
- Agent pass rates collapse above 50k LOC, so delivery risk and liability fall on a solo founder in Delhi who needs US/EU source access.
- The report's $225k a year doesn't fund its own staffing.
- The better move may be to sell verification to firms like GAPVelocity, or to join one.

**What I believe: (b).** It changes the sequence, not the test. Building the platform first means months on the layer GitHub gives away. Instead:
- Build only the harness each engagement needs.
- Sell the evidence assessment and subcontract conversion.
- Revisit the platform once hours fall and a second customer repeats the pattern.

## Not covered (80% budget stop)
- Primary token-price tables.
- AWS Marketplace prices.
- Google RaMP.
- Pulumi, OpenTofu and KubeVela.
- Dual Run status in 2025–26.
- India demand and rates.
- The SiS split.
- Code Architects' reason.
- Kai release dates.
- 13 startups.
- Per-LOC prices.
