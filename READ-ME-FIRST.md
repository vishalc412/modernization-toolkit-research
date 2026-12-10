# Modernization toolkit research: final package (10 Dec 2026)

Two independent Managed Agents runs, same brief, same inputs:
- **Run 1** `sesn_01LZaauaJFv4j6qnjUDHpXnP`: $7.21 list cost, 48/60 searches, 23/40 fetches. Primary deliverables in this folder.
- **Run 2** `sesn_01TReFLob3HMpuApUPxUFfdL`: $6.08 list cost. Files suffixed `-run2`.

## Where the runs agree (high confidence)
- **Decision: PIVOT.** Do not build the "every language, cloud, model" platform.
- **Wedge:** Microsoft-stack line-of-business apps (VB6 / WinForms / .NET Framework on SQL Server), target = the cloud the customer already runs.
- **Product shape:** verification / replay evidence for one workflow, delivered as a service with a reusable harness. Conversion done by free or cheap tools (AWS Transform, Copilot, Claude/Codex, converters).
- **Neutrality** (multi-agent, multi-cloud) is a feature, not a moat: agent choice is already bundled for free, and no buyer evidence asks for multi-cloud.
- **Economics:** model/tool cost is a small share of price; labor hours decide margin. Services business until hours per accepted workflow fall.
- **Kill risk:** buyers take free or partner-funded hyperscaler assessments and never pay separately for verification evidence.
- **Staffing:** you do not need a full-time VB6 cutover veteran; use a contractor or specialist partner for the legacy half.

## Where they differ
| | Run 1 | Run 2 |
|---|---|---|
| Offer framing | "Cutover evidence pilot" for one workflow; sold through SIs/converters as channel | "Evidence assessment" for a single app, sold direct to owners |
| First price test | $25k and $40k pilot + free 3-5 day inventory | $9.5k two-week single-app assessment; pilot $35k-$50k |
| Day-30 GO bar | >=1 PO/LOI >= $15k, >=1 partner using the pack in a live deal | >=2 paid assessments >= $8.5k (>=1 direct), <50% lost to free assessments |

My read: run 1's channel-first framing fits the kill risk better (it sells to whoever is already translating, so the free-assessment anchor matters less). Run 2's lower entry price is the useful fallback if pilots don't close.

## Spot-check (done after the runs, 10 Dec 2026)
- AWS Transform pricing ($0.035/agent-minute; .NET up to 50,000 free minutes/month; assessment, Windows, mainframe, VMware agents free): **confirmed** on the live pricing page.
- RepoMod-Bench (arXiv 2602.22518, Feb 2026): pass rates fall from **91.3% under 10K LOC to 15.3% above 50K LOC**: **confirmed** (run 2's wording "above 50k" is right; the small-repo threshold is <10K LOC).
- VB Migration Partner support ending 31 Dec 2026: **not re-verified** (vbmigration.com returned 502). Treat as [unverified] until checked.

## Known gaps in the package
- Run 1 report is ~3,650 words (brief asked ~3,000). Run 2 is ~2,800.
- No evidence found that anyone pays for verification as a separate line item. Only interviews can settle this (open-questions.md).
- Not covered: OpenAI official prices, SI rate cards, Indian/UK tender data, Pulumi/OpenTofu/KubeVela detail, Konveyor GA status.
- needs-vishal items are in needs-vishal.md (run 1) and needs-vishal-run2.md (run 2, 7 items, more detailed). Not filed as GitHub issues yet.
