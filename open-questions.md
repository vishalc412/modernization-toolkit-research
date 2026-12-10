# Open questions: 10-question interview script

**Purpose.** These questions cover what desk research could not settle (report.md "Not covered", and verdict "Against" #1-3). Each one tests the PIVOT's kill risk: **will anyone pay separately for cutover evidence?**

**Use.** About 30 minutes per interview. Ask about past behavior before showing anything. Record verbatim answers, plus any document offered (SOW, invoice, defect log).

**Audience.** One product owner and one maintainer for the same application where possible. Partners answer the bracketed variants.

| # | Question (ask in this order) | What it decides | Kill or go signal |
|---|---|---|---|
| 1 | "Walk me through the last change to this app that failed or slipped. What broke, who found it, and what did it cost?" | Whether behavior risk is felt and costed | Go: a named incident with a cost. Kill: "nothing ever breaks" |
| 2 | "Which date makes doing nothing unacceptable: a support end (e.g., .NET 8/9, Windows 10, VB Migration Partner on 31 Dec 2026), a customer contract, a departing maintainer? Who owns that date?" | Trigger and budget owner (T2 found no VB6-specific budget evidence) | Go: a dated trigger plus a named owner |
| 3 | "If the code were translated for free tomorrow (Copilot, AWS Transform, Claude Code), what would still stop you shipping it?" | Whether verification, not translation, is the bottleneck | Go: "proving it behaves the same / data matches / sign-off". Kill: "nothing, we'd ship" |
| 4 | "How did you, or would you, decide the new version is safe to take traffic? Who signs, and what evidence do they need?" | Acceptance authority and evidence format | Go: the signer needs more than a build plus UAT |
| 5 | "Have you ever paid anyone specifically to test, reconcile or prove equivalence, separate from the build? How much, and from which budget?" [Partner: "Would you subcontract that to an independent party on a live deal?"] | **The kill risk.** No evidence of standalone verification spend was found | Go: any past spend or a named budget line. Kill: "it's always inside the SI's price" |
| 6 | "Did you use, or were you offered, a free or hyperscaler-funded assessment (AWS MAP, Azure Frontier Accelerate, a partner's $0 assessment)? What did it miss?" | How to position against the $0 anchor (T3) | Go: the funded assessment left an evidence gap |
| 7 | "For one workflow, would you pay a fixed $25k (or $40k) for recorded scenarios, a replay against the new build, a difference report and a data reconciliation you keep, whoever does the migration?" | Price test (T3 recommendation) | Go: yes, a PO or LOI path, or a named lower number with a reason |
| 8 | "Is the cloud and the AI tool already decided? Would a choice of cloud or agent change who you buy from?" | Tests the neutrality hypothesis (T5 says it is a feature) | Confirms or refutes "neutral is not a buying criterion" |
| 9 | "Can source, a runnable legacy build and sanitized data be made available? Under what conditions: on-prem, your VPC, SOC 2, an approved model provider?" | Feasibility of source access and the security gate for a solo vendor | Kill: SOC 2 Type II is required before any access |
| 10 | "Who else in your network has this problem right now? Would you introduce me?" [Partner: "Which of your current deals would this fit?"] | Pipeline and reachability, including Indian GCCs/SIs (no evidence found) | Go: ≥1 warm introduction |

**After each interview:**
- Score Q2, Q3, Q5 and Q7 as yes, no or unclear.
- The go/no-go thresholds are in verdict.md.
- Record negative interviews too.
