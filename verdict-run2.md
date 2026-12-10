# Verdict — 10 Dec 2026

**Decision: PIVOT.** Drop the "every language, cloud, model" platform. Sell **evidence-first, verified slice modernization** for Microsoft-stack line-of-business apps as a service with a reusable harness. Build no general platform yet. Tags: [P] primary, [V] vendor-claim, [S] secondary. All sources accessed 2026-12-10.

**Recommended wedge.** Target vertical ISVs and mid-market owners of VB6 / WinForms / .NET Framework apps on SQL Server. Deploy to the cloud the customer already uses. The deliverable is a priced, replay-verified migration boundary. Free incumbent converters plus Claude or Codex do the conversion, under your verification harness.

**Why this wedge:**
- **Largest inbound pool.** 747 of 1,105 inquiries at one vendor concerned VB6, with a median app of 124k LOC [V [GAPVelocity](https://www.gapvelocity.ai/blog/new-research-visual-basic-6-drives-two-thirds-of-legacy-modernization-demand)].
- **Dated triggers.** Windows 10 support ended 14 Oct 2025 [P [Microsoft](https://learn.microsoft.com/en-us/dotnet/framework/install/on-windows-and-server)]. Windows Server 2016 support ends 12 Jan 2027 [S [Metwaves](https://www.metwaves.com/blog/net-framework-4-8-end-of-life)].
- **No desktop equivalence product found.** Google Dual Run is mainframe-only [V [white paper](https://services.google.com/fh/files/misc/google-cloud-dual-run-white-paper-mainframe-mod.pdf)].

**Top 3 reasons for:**
1. **A paid market exists.** List prices include a ~$8.9k single-app assessment [V [Covenant](https://marketplace.microsoft.com/es-ve/product/ctp.covenant-app-health-check)], $22k–$50k portfolio assessments [V [ABCloudz](https://marketplace.microsoft.com/en-us/marketplace/consulting-services/abcloudzinc1621371814530.app_modernization), [Perficient](https://marketplace.microsoft.com/en-us/product/perficient.perficient_azure_app_mod)] and a CA$40k PoC [V [MNP](https://marketplace.microsoft.com/en-us/marketplace/consulting-services/t4g.mnp_appmodernization_poc)].
2. **Agent conversion collapses at scale.** Pass rates fall from 91.3% to 15.3% above 50k LOC [P [RepoMod-Bench](https://arxiv.org/abs/2602.22518)]. So verification and slicing are where the value is.
3. **It fits your skills.** Agents, MCP, evidence pipelines and cloud targets are your strengths. Tokens are ≤8% of price (report.md T7, an estimate).

**Top 3 reasons against:**
1. **Hyperscalers give assessment away.**
   - AWS Transform's assessment and Windows agents are free [P [AWS](https://aws.amazon.com/transform/pricing/)].
   - AWS's MAP Assess phase is marketed as "75%-100% funded" [V [Loka](https://aws.amazon.com/marketplace/pp/prodview-t55at3nnoxhso)].
2. **Labor sets the margin.** At $100/h, a realistic 120-hour assessment loses 61% (T7 scenario, assumption). Until hours fall, this is a services business.
3. **You lack VB6/COM cutover skills.** A subcontractor or partner is mandatory.

**Single biggest kill risk.** Buyers take free or funded hyperscaler assessments and won't pay separately for verification evidence.

**30-day plan:**
- **Days 1–10.** Hold 12 interviews (open-questions.md): 8 owners or ISVs and 4 partners. Source them via [ISV Success](https://learn.microsoft.com/en-us/partner-center/membership/faq-isvsuccess), Azure Marketplace sellers, the Appeon and Delphi communities, and SoftwareOne. Pre-book a VB6 subcontractor.
- **Days 8–20.** Offer a $9.5k two-week single-app evidence assessment to at least 6 qualified owners. Quote verification-only work to 2 partners.
- **Days 15–30.** Deliver any signed assessment by hand and log hours by activity. Build only what it needs: capture, replay, diff. Register as a Microsoft partner.

**Go / no-go at day 30:**

| Metric | GO | NO-GO / pivot |
|---|---|---|
| Interviews with a trigger ≤12 months away and a named budget owner | ≥4 of 12 | ≤1 |
| Paid assessments at ≥$8.5k, or a partner verification subcontract | ≥2 (≥1 direct) | 0 after 6 offers |
| Buyers who decline because a funded or free assessment covers them | <50% | ≥50%: sell verification to partners only, or SKIP |
| Source access within 15 days of signing | ≥1 | none |
| Hours spent on the first single-app assessment | ≤80 h, with a path to ≤40 h | >160 h: price as consulting |

Assumptions are parked in work/needs-vishal.md. Evidence is in report.md; the full source list is in sources.md.
