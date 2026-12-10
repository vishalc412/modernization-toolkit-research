# Verdict: PIVOT (10 Dec 2026)

**Decision: PIVOT.** Do not build the "every language, cloud, model" platform. Pivot to **independent cutover evidence**: record, replay, diff and reconcile one workflow so its owner can sign off a migration that someone else translated. Detail is in report.md. Each tag below links to its source, and every source is listed in sources.md (accessed 2026-12-10).

**Wedge.** Microsoft-stack line-of-business apps (VB6, WinForms or .NET Framework on SQL Server) moving to .NET 10/Azure. Sell to vertical software vendors, and to the partners and SIs who translate with Copilot, AWS Transform, Claude Code or a converter. It scores 15/20, against 12 for .NET delivery and 10 for the report's VB6-delivery wedge (report T6). Translation is near-free: $0.035 per agent-minute, with 50k free .NET minutes a month [P](https://aws.amazon.com/transform/pricing/). Even before LLMs, review and testing took 56% of effort on the SiS migration [S→V](https://www.infoq.com/news/2009/12/Migrating-VB6-to-.NET/). No equivalence product for desktop or .NET apps was found.

**For**
1. **Value has moved to proof.** GitHub bundles Claude and Codex into Copilot [P](https://blog.github.com/changelog/2026-02-04-claude-and-codex-are-now-available-in-public-preview-on-github/), so executor choice is free. HFS finds that clients "cannot prove the new system behaves exactly like the one it replaces" [S](https://www.hfsresearch.com/research/hfs-services-as-software-hot-tech-mechanical-orchard/).
2. **The gap is open.** Existing equivalence tools are either mainframe-only, like Google Dual Run [P](https://docs.cloud.google.com/mainframe-dual-run/docs/dual-run-overview), or bundled with a vendor's own delivery, like Mechanical Orchard [V](https://www.mechanical-orchard.com/platform).
3. **It fits a solo applied-AI architect** and needs no VB6 cutover veteran. It also turns SIs and converter vendors into channels rather than rivals: ISG-ranked Indian SIs [P](https://www.businesswire.com/news/home/20260417107063/en/U.S.-Enterprises-Accelerate-Mainframe-Modernization), and GAPVelocity [P](https://www.gapvelocity.ai/press/byteinsight-for-clarion-plus-vb6-promo).

**Against**
1. **No evidence found that anyone pays for verification as a separate line item.**
2. **The price anchor is $0.** AWS MAP Assess is "75%-100% funded" [V](https://aws.amazon.com/marketplace/pp/prodview-t55at3nnoxhso). Azure funds assessments through partners [P](https://azure.microsoft.com/en-us/solutions/azure-accelerate). Legacyleap offers a "$0 Assessment" [V](https://www.legacyleap.ai/blog/gen-ai-powered-vb6-to-dot-net-modernization/).
3. **Urgency is idiosyncratic.** The VB6 runtime is still supported [P](https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-basic-6/visual-basic-6-support-policy). VB6 delivery is crowded: Legacyleap, GAPVelocity, fecher, QServices [V](https://www.qservicesit.com/services/application-modernization), and twinBASIC [P](https://github.com/twinbasic/twinbasic/issues/2569).

**Biggest kill risk:** buyers accept "it builds and UAT passed", and hyperscaler tools add good-enough validation for free. Independent evidence then never gets its own budget line.

**30-day plan**
1. **Days 1-10:** 10 interviews using open-questions.md.
   - 5 software-vendor owners on VB6/WinForms.
   - 3 partners: a Microsoft app-modernization specialist [P](https://learn.microsoft.com/en-us/partner-center/membership/specializations), an Indian SI, and GAPVelocity or fecher.
   - 2 VB Migration Partner users, whose support ends 31 Dec 2026 [P](https://www.vbmigration.com/search_gcse/).
2. **Days 1-15:** build a demo on a public VB6/WinForms + SQL Server sample. It records scenarios, replays them against a C# version translated by Claude, Codex or Copilot, and produces a difference report plus a business-level data reconciliation.
3. **Days 10-25:** offer a fixed-price **cutover evidence pilot** for one workflow to 5 qualified buyers and 3 partners.
   - Test two prices, **$25k and $40k**. The band follows a 2025 figure for Azure POV funding, unconfirmed after 1 Jul 2026 [S](https://www.codify.com/blog/your-azure-project-just-got-a-major-co-investment-from-microsoft/).
   - Pair it with a free 3-5-day inventory.
4. **Days 15-30:** confirm Microsoft partner eligibility for funded assessments (needs-vishal #2). Log hours, tokens and objections.

**Go/no-go at day 30**
- **GO** (to 2 delivered pilots by day 90) requires all four:
  - ≥8 interviews held.
  - ≥3 interviewees name a dated trigger and a budget owner.
  - ≥1 signed PO or LOI for a paid evidence pilot of ≥$15k.
  - ≥1 partner puts the evidence pack into a live deal.
- **PIVOT to delivery** (runner-up W3 or W2, through a partner) if buyers want the migration done rather than evidence, and ≥2 will pay for delivery.
- **SKIP** if 0 of 10 will pay separately for evidence and no partner will subcontract it.
- **Day-90 product test:** hours per accepted workflow fall ≥30% from pilot 1 to pilot 2 at the same acceptance criteria. If not, run it openly as a specialist service.
