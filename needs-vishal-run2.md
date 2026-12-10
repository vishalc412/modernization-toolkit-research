# needs-vishal — decisions parked for your judgment

Each section is meant to be filed as a GitHub issue labelled `needs-vishal`. Work proceeded on the stated assumption; nothing is blocked.

## 1. Accept a services-first company for the first 12 months?
- **Context:** T7 shows model/compute cost is ≤8% of any realistic assessment or pilot price (0.2–8% across scenarios); labor hours decide margin. Every comparable seller (Covenant, WinWire, Perficient, MNP) sells fixed-fee consulting, not software.
- **Options:** (a) services-first, fixed-fee assessments + verified pilots, productize only the evidence harness; (b) raise and build the neutral platform now; (c) license-only tool.
- **Assumption used:** (a). Verdict and 30-day plan assume a services-led wedge with a reusable harness.

## 2. First target cloud: Azure only, or Azure + AWS?
- **Context:** Microsoft-stack apps (VB6/.NET Framework + SQL Server) skew to Azure, but AWS Transform gives free Windows/.NET modernization (50,000 agent-min/month for AWS-managed .NET transformations) and Pitney Bowes chose AWS for the same source stack.
- **Options:** Azure only; AWS only; both from day one.
- **Assumption used:** destination = whatever the paying customer already runs; first reference built on Azure. No second-cloud module until a funded customer requires it.

## 3. Join a hyperscaler partner program to unlock funded assessments?
- **Context:** AWS MAP Assess is marketed by partners as 75–100% AWS-funded; Microsoft's Azure Accelerate / "Frontier Accelerate" funds work through qualified partners. A non-partner selling a paid assessment competes with "free to the buyer".
- **Options:** pursue Microsoft partner designation; pursue AWS partner tiers; sell through an existing funded partner as subcontractor; ignore.
- **Assumption used:** sell first through one existing funded partner (subcontract/resell) and start the cheapest partner registration in parallel; do not depend on funding in the 30-day plan.

## 4. Staffing the legacy specialist (VB6/COM/desktop cutover)
- **Context:** The prior report's "modernization architect with delivered VB6/.NET cutovers" is not your profile (agentic AI, RAG, MCP, Azure/AWS, integration). Hiring one full-time before revenue is unrealistic for a solo founder.
- **Options:** hire; per-engagement contractor; partner with a specialist firm (fecher, GAPVelocity, TSRI, Code Architects services) for the legacy half.
- **Assumption used:** per-engagement contractor or specialist partner; you own interviews, verification harness, agent orchestration and the Azure/.NET target.

## 5. Which buyer geography first?
- **Context:** Delhi base gives a delivery-cost advantage, but source-code access, procurement and time zone favor local presence. No evidence was collected on Indian buyer demand or rates.
- **Options:** US/UK vertical ISVs (remote, via marketplace/partners); India BFSI/GCC estates; both in interviews.
- **Assumption used:** interview both in the first 30 days; sell to whichever produces a dated trigger and a signed assessment first.

## 6. Assessment price points
- **Context:** Public Azure Marketplace assessment prices: $3,600 to $50,000; one-app two-week fixed fee $8,900 (Covenant). Only PoC price found: CA$40,000 (MNP).
- **Options:** $9.5k single-app evidence assessment; $24k multi-app portfolio assessment; free assessment funded by a partner program.
- **Assumption used:** $9.5k single app (2 weeks), $24k portfolio (up to 5 apps, 4 weeks), pilot quoted $35k–$50k fixed after assessment. All three are tests, not findings.

## 7. Permitted model providers / data path for customer source
- **Context:** Agent neutrality only matters if customers restrict where source may go. Frontier price tiers are at parity (Claude Sonnet 5.5 and GPT-6.2 Sol both reported at $2/$10 per MTok, secondary sources), so price is not a reason to switch agents.
- **Options:** customer-chosen enterprise endpoint (Azure OpenAI / Bedrock / Anthropic / OpenAI); local models only; your own API keys.
- **Assumption used:** customer's own enterprise endpoint by default; executor abstraction kept to a thin job contract, not a product feature.
