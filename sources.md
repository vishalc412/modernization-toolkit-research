# Sources (this run)

Accessed: all 2026-12-10. Tags: [primary] = vendor docs/pricing/filings/repos/papers/official releases; [vendor-claim] = a supplier's own marketing or case claim; [secondary] = press, blogs, analysts (used as pointers); [unverified] = could not be confirmed.
Retrieval: "fetched" = page read via web_fetch; "snippet" = read from a web_search result (so the quote comes from the search engine's extract of that page). In report.md and verdict.md each claim links inline to its URL; this file is the consolidated list. Prior-report sources that were not re-checked are not listed. They stay cited in /inputs/prior-report.md.
Running totals and per-thread counts: /mnt/session/outputs/work/log.md. Raw per-thread notes: /mnt/session/outputs/work/notes/.

| # | URL | Accessed | Tag | Used for | Retrieval |
|---|---|---|---|---|---|
| 1 | https://aws.amazon.com/transform/pricing/ | 2026-12-10 | [primary] | T1, T3, T7: AWS Transform pricing ($0.035/agent-min; no-cost agents; 50k free .NET minutes) | fetched (WR-1) |
| 2 | https://aws.amazon.com/q/developer/pricing/ | 2026-12-10 | [primary] | T1, T7: Q Developer $0.003/LOC; 1k/4k LOC allowances | fetched (WR-1) |
| 3 | https://platform.claude.com/docs/en/about-claude/pricing | 2026-12-10 | [primary] | T7: Claude API list prices | fetched (WR-1) |
| 4 | https://developers.openai.com/api/docs/pricing | 2026-12-10 | [primary] | T7: OpenAI pricing page (fetched; table not captured) | fetched (WR-1) |
| 5 | cloudzero.com GPT-5.3-Codex pricing article (exact URL not captured by the subagent; treat as [secondary/unverified]) | 2026-12-10 | [secondary] | T7: GPT-5.3-Codex $1.75/$14 per MTok | snippet (WR-1) |
| 6 | https://www.rocketsoftware.com/en-us/news/rocket-software-closes-2275b-acquisition-opentexts-application-modernization-and-connectivity | 2026-12-10 | [primary] | T1: Rocket/AMC close, $2.275B, 1 May 2024 | snippet (WR-8) |
| 7 | https://www.rocketsoftware.com/en-us/insights/acquisition-opentext-amc | 2026-12-10 | [primary] | T1: AMC scope (COBOL and host connectivity) | snippet (WR-8) |
| 8 | https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-basic-6/visual-basic-6-support-policy | 2026-12-10 | [primary] | T1: VB6 runtime/IDE support statement | snippet (WR-8) |
| 9 | https://learn.microsoft.com/en-us/lifecycle/announcements/visual-basic-6-support-announcement | 2026-12-10 | [primary] | T1: original VB6 support announcement | snippet (WR-8) |
| 10 | https://aicoservices.com/insights/vb6-end-of-support/ | 2026-12-10 | [secondary] | T1: claims Windows 11 / Server 2025 are named | snippet (WR-8) |
| 11 | https://www.vbmigration.com/search_gcse/ | 2026-12-10 | [primary] | T1: VB Migration Partner 'has come to an end'; support until 31 Dec 2026 | snippet (WR-8) |
| 12 | https://www.vbmigration.com/end-of-life/ | 2026-12-10 | [primary] | T1: EOL page (fetch refused, no content) | fetch refused (WR-8) |
| 13 | https://arxiv.org/pdf/2412.17744 | 2026-12-10 | [primary] | T1, T5: RepoTransBench abstract and results direction | snippet (WR-2) |
| 14 | https://doi.org/10.1109/tse.2025.3645056 | 2026-12-10 | [primary] | T1: RepoTransBench TSE 2026 publication | snippet (WR-2) |
| 15 | https://github.com/DeepSoftwareAnalytics/RepoTransBench | 2026-12-10 | [primary] | T1: benchmark languages | snippet (WR-2) |
| 16 | https://nzjohng.github.io/publications/papers/tse2026.pdf | 2026-12-10 | [primary] | T1: prior-report link (fetch failed, file >20MB) | fetch failed (WR-2) |
| 17 | https://www.infoq.com/news/2009/12/Migrating-VB6-to-.NET/ | 2026-12-10 | [secondary relaying vendor-claim] | T1, T7: SiS hours and cost | fetched (WR-2) |
| 18 | https://www.vbmigration.com/casestudies/sis.aspx | 2026-12-10 | [vendor-claim] | T1: SiS 650K-line wording | snippet; fetch refused (WR-2) |
| 19 | https://github.com/konveyor/kai | 2026-12-10 | [primary] | T1, T5: Kai scope | fetched (WR-2), content lost |
| 20 | https://konveyor.github.io/blog/2024/kai-roadmap-2024/ | 2026-12-10 | [primary] | T1: Kai 2024 pre-alpha status | snippet (WR-2) |
| 21 | https://hackmd.io/@konveyor/ByH5hfa_0 | 2026-12-10 | [primary] | T1: Kai roadmap | snippet (WR-2) |
| 22 | https://konveyor.io/ | 2026-12-10 | [primary] | T1: Kantra languages (Go, .NET, Node.js, Java) | snippet (WR-8) |
| 23 | https://github.com/konveyor/kai/releases/tag/v0.11.1 | 2026-12-10 | [primary] | T1: Kai v0.11.1 | snippet (WR-8) |
| 24 | https://www.qaware.de/en/blog/cloud-migration-tooling | 2026-12-10 | [secondary] | T1: Konveyor + OpenRewrite usage | fetched (WR-2) |
| 25 | https://moderne.ai/openrewrite | 2026-12-10 | [vendor-claim] | T1: OpenRewrite native languages | snippet (WR-8) |
| 26 | https://github.com/openrewrite/rewrite | 2026-12-10 | [primary] | T1: extra-language parsers under Moderne Source Available licence | snippet (WR-8) |
| 27 | https://docs.openrewrite.org/reference/supported-languages | 2026-12-10 | [primary] | T1: Moderne-only languages incl. C#, COBOL | snippet (WR-8) |
| 28 | https://docs.moderne.io/user-documentation/recipes/lists/latest-versions-of-every-openrewrite-module/ | 2026-12-10 | [primary] | T1: proprietary recipe modules; authenticated downloads | snippet (WR-8) |
| 29 | https://docs.moderne.io/releases/proprietary-recipe-changelog/ | 2026-12-10 | [primary] | T1: OpenRewrite v8.77.0 reference (Oct 2026) | snippet (WR-8) |
| 30 | https://xabcnews.com/reads/cc3bb9ad-a7ba-456f-a373-749fae2a24e2?lang=en | 2026-12-10 | [secondary] | T2: NTT Data / Japan Post Bank 257.4B yen | snippet (WR-3) |
| 31 | https://migrationcost.com/mainframe-modernisation-cost | 2026-12-10 | [secondary] | T2: GAO-25-107795 cost figures relayed | snippet (WR-3) |
| 32 | https://sam.gov/opp/dc92502ec0e542a388bcfc34d1331a96/view | 2026-12-10 | [primary] | T2, T8: VA COBOL mainframe replacement solicitation | snippet (WR-3) |
| 33 | https://www.ciodive.com/news/ai-shifts-mainframe-modernization-strategy/825677/ | 2026-12-10 | [vendor-claim] | T2: Toyota NA 40M LOC COBOL via AWS Transform | snippet (WR-3) |
| 34 | https://keyholesoftware.com/top-ai-driven-legacy-modernization-services/ | 2026-12-10 | [secondary] | T2: Wipro devNXT | snippet (WR-3) |
| 35 | https://www.startupbooted.com/leading-application-modernization-companies-for-enterprise-digital-transformation | 2026-12-10 | [secondary] | T2: Deloitte Ascend, TCS MasterCraft | snippet (WR-3) |
| 36 | https://devops.com/a-blog-post-about-cobol-just-cost-ibm-30-billion-heres-what-actually-happened | 2026-12-10 | [secondary] | T2: IBM WCA4Z adoption claim | snippet (WR-3) |
| 37 | https://www.ey.com/content/dam/ey-unified-site/ey-com/en-gl/about-us/analyst-relations/documents/ey-gl-horizons-report-legacy-application-modernization-services-10-2025.pdf | 2026-12-10 | [secondary] | T2: provider capability trends | snippet (WR-3) |
| 38 | https://www.theregister.com/virtualization/2026/10/07/nine-in-10-vmware-customers-eye-the-exit-as-licensing-bills-bite/5301591 | 2026-12-10 | [secondary] | T2: VMware exit intent (Rimini/Unisphere) | snippet (WR-3) |
| 39 | https://www.channeldive.com/news/broadcom-vmware-migrations-costs-cloudbolt-report/812735/ | 2026-12-10 | [vendor-claim] | T2: CloudBolt 86% reducing, 4% completed | snippet (WR-3) |
| 40 | https://planetmainframe.com/2026/12/mainframe-modernization-across-four-markets/ | 2026-12-10 | [secondary] | T2: GAO-25-107795 pointer; Fujitsu FY2030/2035 | snippet (WR-3) |
| 41 | https://www.redhat.com/en/resources/app-modernization-report | 2026-12-10 | [vendor-claim] | T2: 85% of apps modernized in 2-3 iterative steps | snippet (WR-3) |
| 42 | https://konveyor.io/modernization-report/ | 2026-12-10 | [vendor-claim] | T2: 15% straight to refactor; 47% replatform first; 38% rehost first (2024) | snippet (WR-3) |
| 43 | https://techchannel.com/modernization/kyndryl-2025-modernization-report/ | 2026-12-10 | [vendor-claim] | T2: Kyndryl iterative over wholesale; $7.2M avg | snippet (WR-3) |
| 44 | https://www.kyndryl.com/ie/en/about-us/news/2025/09/mainframe-modernization-delivers-big-roi | 2026-12-10 | [vendor-claim] | T2: Kyndryl release (fetched, empty) | fetched empty (WR-3) |
| 45 | https://www.flexera.com/blog/finops/flexera-2026-state-of-the-cloud-report-the-convergence-of-cloud-and-value/ | 2026-12-10 | [vendor-claim] | T2: dependencies are the top migration barrier | snippet (WR-3) |
| 46 | https://biztechbridge.com/insights/application-modernization-technology | 2026-12-10 | [unverified] | T2: unsourced 50/25/25 split (not relied on) | snippet (WR-3) |
| 47 | https://tech-stack.com/blog/application-modernization-trends-from-legacy-systems-to-cloud-native/ | 2026-12-10 | [secondary] | T2: 59% of budgets go to existing legacy | snippet (WR-3) |
| 48 | https://aws.amazon.com/marketplace/pp/prodview-t55at3nnoxhso | 2026-12-10 | [vendor-claim] | T3: MAP Assess 75-100% AWS-funded | snippet (WR-4) |
| 49 | https://opsiocloud.com/blogs/aws-migration-acceleration-program/ | 2026-12-10 | [secondary] | T3: MAP credit mechanics | snippet (WR-4) |
| 50 | https://stratus10.com/aws-migration-assessment-program | 2026-12-10 | [vendor-claim] | T3: AWS funds assessment for eligible orgs | snippet (WR-4) |
| 51 | https://www.codify.com/blog/your-azure-project-just-got-a-major-co-investment-from-microsoft/ | 2026-12-10 | [secondary] | T3: Azure Assessment/POV funding $23.3k-$38.9k (Aug 2025) | fetched (WR-4) |
| 52 | https://www.hbs.net/microsoft-funding | 2026-12-10 | [secondary] | T3: Microsoft funding changed 1 Jul 2026 | snippet (WR-4) |
| 53 | https://azure.microsoft.com/en-us/solutions/azure-accelerate | 2026-12-10 | [primary] | T3: Frontier Accelerate for Azure: funded assessment, no amount | fetched x2 (WR-9) |
| 54 | https://marketplace.microsoft.com/en-us/marketplace/consulting-services/kainskepsolutionsprivatelimited1701080983492.application_modernization | 2026-12-10 | [vendor-claim] | T3: free modernization assessment listing | snippet (WR-4) |
| 55 | https://azuremarketplace.microsoft.com/en-us/marketplace/consulting-services/rda.appmod | 2026-12-10 | [vendor-claim] | T3: marketplace listing (fetch empty) | fetched empty (WR-4) |
| 56 | https://marketplace.microsoft.com/en-us/product/cloudservus1646283525257.application-modernization-assessment | 2026-12-10 | [vendor-claim] | T3: ~2-week assessment listing, price not shown | fetched empty (WR-4) |
| 57 | https://aws.amazon.com/marketplace/pp/prodview-f3d52kqclnoxo | 2026-12-10 | [vendor-claim] | T3: 'Pricing is based on your specific requirements' | snippet (WR-4) |
| 58 | https://aws.amazon.com/marketplace/pp/prodview-7xpvl66sj4ajs | 2026-12-10 | [vendor-claim] | T3: fixed-price mainframe assessment, no number | snippet (WR-4) |
| 59 | https://www.gapvelocity.ai/press/byteinsight-for-clarion-plus-vb6-promo | 2026-12-10 | [primary] | T3, T7: VBUC $0.15 -> $0.12 per LOC | snippet (WR-4) |
| 60 | https://www.legacyleap.ai/blog/gen-ai-powered-vb6-to-dot-net-modernization/ | 2026-12-10 | [vendor-claim] | T3, T8: $0 assessment in 3-5 days; .NET 8/9 EOS | snippet (WR-4, WR-7) |
| 61 | https://codedistrict.com/blog/vb6-migration-guide | 2026-12-10 | [secondary] | T3, T7: $2-5/LOC tool-assisted, $5-13 rewrite | fetched (WR-4) |
| 62 | http://blogs.artinsoft.net/erick_nassar_blog/archive/2008/12/15/How-much-does-a-VB-to-NET-migration-costs.aspx | 2026-12-10 | [secondary] | T3: 2008 $1-2/LOC (stale) | snippet (WR-4) |
| 63 | https://cloud.google.com/solutions/cloud-migration-program | 2026-12-10 | [vendor-claim] | T3: RaMP funding 20% of projected ARR, $2M cap | snippet (WR-9) |
| 64 | https://cloud.google.com/consulting/ramp-rapid-migration-and-modernization-program | 2026-12-10 | [vendor-claim] | T3: RaMP credits up to 30% of migration costs | snippet (WR-9) |
| 65 | https://cloud.google.com/blog/products/cloud-migration/accelerate-your-migration-to-google-cloud-with-ramp | 2026-12-10 | [vendor-claim] | T3: 2022 'free assessment' (stale) | snippet (WR-9) |
| 66 | https://raw.githubusercontent.com/DARPA-TRACTOR-Program/Reports/refs/heads/main/First_TRACTOR_Evaluation_Report.pdf | 2026-12-10 | [unverified] | T5: TRACTOR evaluation (unreadable) | fetch failed (WR-9) |
| 67 | https://siliconangle.com/2026/08/18/hypercubic-raises-5-3m-map-rewrite-legacy-cobol-apps-ai-agents/ | 2026-12-10 | [secondary] | T4: Hypercubic seed | snippet (WR-5) |
| 68 | https://www.hypercubic.ai/insights/hypercubic-raises-usd5-3m-to-build-the-future-of-mainframe-modernization | 2026-12-10 | [primary] | T4: Hypercubic seed | snippet (WR-5) |
| 69 | https://thenextweb.com/news/kodesage-6-6m-seed-legacy-software-modernisation | 2026-12-10 | [secondary] | T4: Kodesage seed, on-prem | snippet (WR-5) |
| 70 | https://www.mechanical-orchard.com/insights/mechanical-orchard-secures-50-million-to-safely-transition-large-organizations-off-risky-legacy-software | 2026-12-10 | [primary] | T4: Mechanical Orchard Series B (2024) | snippet (WR-5) |
| 71 | https://www.prnewswire.com/news-releases/honeycomb-acquires-grit-and-expands-leadership-team-to-accelerate-customer-value-and-enterprise-growth-302425700.html | 2026-12-10 | [primary] | T4: Honeycomb acquires Grit (Apr 2025) | snippet (WR-5) |
| 72 | https://fintech.global/2025/02/12/moderne-raises-30m-series-b-to-accelerate-ai-powered-code-transformation/ | 2026-12-10 | [secondary] | T4: Moderne Series B | snippet (WR-5) |
| 73 | https://www.techbuzz.ai/articles/code-metal-raises-125m-series-b-for-ai-powered-defense-code-overhaul | 2026-12-10 | [secondary] | T4: Code Metal Series B | snippet (WR-5) |
| 74 | https://www.legacyleap.ai/ | 2026-12-10 | [vendor-claim] | T4: Legacyleap rehost/refactor offering | snippet (WR-5) |
| 75 | https://claude.com/blog/how-ai-helps-break-cost-barrier-cobol-modernization | 2026-12-10 | [primary] | T4: Anthropic COBOL modernization post (23 Feb 2026) | snippet (WR-5) |
| 76 | https://www.cnbc.com/2026/02/23/ibm-is-the-latest-ai-casualty-shares-are-tanking-on-anthropic-cobol-threat.html | 2026-12-10 | [secondary] | T4: IBM share drop | snippet (WR-5) |
| 77 | https://www.thoughtworks.com/en-us/insights/articles/claude-code-cobol-modernization-reality | 2026-12-10 | [secondary] | T4: Thoughtworks assessment of Claude Code on COBOL | snippet (WR-5) |
| 78 | https://blog.github.com/changelog/2026-02-04-claude-and-codex-are-now-available-in-public-preview-on-github/ | 2026-12-10 | [primary] | T5: Claude and Codex in Copilot subscription | snippet (WR-6) |
| 79 | https://blog.github.com/news-insights/company-news/pick-your-agent-use-claude-and-codex-on-agent-hq/ | 2026-12-10 | [primary] | T5: more agents coming (Google, Cognition, xAI) | snippet (WR-6) |
| 80 | https://docs.github.com/en/copilot/concepts/agents/about-third-party-coding-agents | 2026-12-10 | [primary] | T5: third-party agents in public preview | snippet (WR-6) |
| 81 | https://codex.danielvaughan.com/2026/04/16/codex-as-github-coding-agent-agent-hq-model-selection-cloud-review/ | 2026-12-10 | [secondary] | T5: model selection for third-party agents (Apr 2026) | snippet (WR-6) |
| 82 | https://www.cncf.io/announcements/2025/11/06/cloud-native-computing-foundation-announces-graduation-of-crossplane/ | 2026-12-10 | [primary] | T5: Crossplane graduation | snippet (WR-6) |
| 83 | https://itnext.io/cncf-sandbox-projects-score-radius-a-better-together-story-from-a-workload-spec-to-kubernetes-73a5708728c6 | 2026-12-10 | [secondary] | T5: Score and Radius are CNCF Sandbox | snippet (WR-6) |
| 84 | https://docs.cloud.google.com/mainframe-dual-run/docs/dual-run-overview | 2026-12-10 | [primary] | T5: Google Dual Run equivalence | snippet (WR-6) |
| 85 | https://cloud.google.com/blog/products/infrastructure-modernization/dual-run-by-google-cloud-helps-mitigate-mainframe-migration-risks | 2026-12-10 | [vendor-claim] | T5: Dual Run (2023, stale) | snippet (WR-6) |
| 86 | https://www.mechanical-orchard.com/platform | 2026-12-10 | [vendor-claim] | T5: 'proving equivalence at every step' | snippet (WR-6) |
| 87 | https://www.mechanical-orchard.com/insights/whats-new-in-imogen-the-summer-2026-release | 2026-12-10 | [vendor-claim] | T5: Imogen Summer 2026 release | snippet (WR-6) |
| 88 | https://www.hfsresearch.com/research/hfs-services-as-software-hot-tech-mechanical-orchard/ | 2026-12-10 | [secondary] | T5: equivalence is the core stall | snippet (WR-6) |
| 89 | https://arxiv.org/abs/2609.25121 | 2026-12-10 | [primary] | T5: TRACTOR benchmark design (no scores) | fetched (WR-6) |
| 90 | https://discovery.ucl.ac.uk/id/eprint/10231229/1/main.pdf | 2026-12-10 | [primary] | T5: small-scale COBOL->Java hybrid pipeline | snippet (WR-6) |
| 91 | https://eurokommerz.at/blog/cobol-modernisation-with-a-local-llm/ | 2026-12-10 | [secondary] | T5: COBOLEval function-sized tasks | snippet (WR-6) |
| 92 | https://github.com/twinbasic/twinbasic/issues/2569 | 2026-12-10 | [primary] | T8: enterprise VB6 users on twinBASIC | snippet (WR-7) |
| 93 | https://nolongerset.com/twinbasic-update-june-30-2026/ | 2026-12-10 | [secondary] | T8: twinBASIC activity | snippet (WR-7) |
| 94 | https://www.appeon.com/products/powerbuilder/migrating-to-pb | 2026-12-10 | [vendor-claim] | T8: PowerBuilder subscription-only | snippet (WR-7) |
| 95 | https://softwaremodernizationservices.com/legacy-system-modernization/ | 2026-12-10 | [secondary] | T8: Win10 EOS driver; editorial cost ranges | snippet (WR-7) |
| 96 | https://www.abtosoftware.com/blog/what-is-legacy-system-modernization | 2026-12-10 | [secondary] | T8: Windows 10 support ended 14 Oct 2025 | snippet (WR-7) |
| 97 | https://pulsechronicles.com/article/top-10-legacy-application-modernization-services | 2026-12-10 | [secondary] | T8: .NET 8/9 end of support 10 Nov 2026; Vention | snippet (WR-7) |
| 98 | https://www.commercepundit.com/blog/legacy-system-modernization/ | 2026-12-10 | [secondary] | T8: GAO federal O&M ~$83B | snippet (WR-7) |
| 99 | https://www.businesswire.com/news/home/20260417107063/en/U.S.-Enterprises-Accelerate-Mainframe-Modernization | 2026-12-10 | [primary] | T8: ISG 2026 mainframe leaders (56 providers) | snippet (WR-7) |
| 100 | https://www.businesswire.com/news/home/20250325338472/en/U.S.-Firms-Embrace-GenAI-to-Migrate-Update-Mainframes | 2026-12-10 | [primary] | T8: ISG 2025 leaders incl. LTIMindtree, Mphasis, Hexaware | snippet (WR-7) |
| 101 | https://aws.amazon.com/mainframe/partner-solutions/ | 2026-12-10 | [vendor-claim] | T8: AWS mainframe competency partners | snippet (WR-7) |
| 102 | https://aws.amazon.com/mainframe/ | 2026-12-10 | [vendor-claim] | T3, T8: mainframe assessment and transformation at no cost | snippet (WR-7) |
| 103 | https://aws.amazon.com/transform/partners/ | 2026-12-10 | [vendor-claim] | T8: SIs endorsing AWS Transform | snippet (WR-7) |
| 104 | https://learn.microsoft.com/en-us/partner-center/membership/specializations | 2026-12-10 | [primary] | T8: App Modernization on Microsoft Azure specialization | snippet (WR-7) |
| 105 | https://partner.microsoft.com/en-us/partnership/specialization/app-modernization-on-microsoft-azure | 2026-12-10 | [primary] | T8: specialization prerequisites | snippet (WR-7) |
| 106 | https://www.qservicesit.com/services/application-modernization | 2026-12-10 | [vendor-claim] | T8: VB6/.NET specialist competitor | snippet (WR-7) |
| 107 | https://modlogix.com/blog/vb6-is-still-alive-in-2025-but-should-you-keep-it/ | 2026-12-10 | [vendor-claim] | T8: VB6 specialist competitor | snippet (WR-7) |
| 108 | https://upengroup.com/legacy-application-modernization/ | 2026-12-10 | [secondary] | T8: AWS Transform .NET CLI GA 9 Sep 2026; Copilot app mod GA Sep 2025 | snippet (WR-7) |
| 109 | https://swimm.io/blog/swimm-2-0-the-understanding-platform-for-ai-modernization | 2026-12-10 | [vendor-claim] | T4: Swimm 2.0 understanding platform (Mar 2026) | snippet (WR-10) |
| 110 | https://www.rtinsights.com/the-problem-with-mainframes-cobol-and-why-ai-can-help-modernization/ | 2026-12-10 | [secondary] | T4: Swimm raised $33.3M (May 2025, stale) | snippet (WR-10) |
| 111 | https://www.altexsoft.com/infographics/legacy-modernization-tools-compared/ | 2026-12-10 | [secondary] | T4: Phase Change deterministic COBOL logic extraction | snippet (WR-10) |
| 112 | https://www.gartner.com/reviews/market/ai-augmented-code-modernization-tools | 2026-12-10 | [secondary] | T4: EvolveWare Intellisys in Gartner market listing | snippet (WR-10) |
| 113 | https://www.in-com.com/blog/top-cobol-modernization-vendors-in-2025-2026-from-legacy-to-cloud/ | 2026-12-10 | [secondary] | T4: Astadia fixed-cost mainframe services | snippet (WR-10) |
| 114 | https://axonactive.com/blog/how-dedicated-teams-are-changing-cobol-modernization-in-2026/ | 2026-12-10 | [secondary] | T5(d): Claude Code COBOL comprehension 69-86% small vs 24-35% large (relaying Swimm/TechChannel) | snippet (WR-10) |
| 115 | https://butlermindhub.com/blogs/ai-mainframe-modernization-platforms-2026 | 2026-12-10 | [unverified] | T4: unnamed startup claim (not used) | snippet (WR-10) |
