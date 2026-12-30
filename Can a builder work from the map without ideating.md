---
type: AssumptionTest
status: unvalidated
source: 'agent:P4_assumptions'
created: '2026-07-24'
evidence: assertion
authorship: machine
---
#AssumptionTest #unvalidated #feasibility #evidence/assertion

**Assumption under test (feasibility):** A builder can take a work item straight from the map and complete it without doing its own top-level ideation — and can hand something back that the cartographer can use as evidence.

**Proposed test:** Hand a builder one work item drawn from this tree, with the map as its only brief and an explicit rule that it may not choose a different problem. Count clarification requests. Then have a human judge whether what it filed back is evidence or a feature request.

**Size:** one work item, one session.

**Pre-committed threshold:** completed with ≤1 clarification AND ≥1 item filed back that a human classifies as evidence. Many clarifications mean the map is not a sufficient brief — which is a finding about the map, not the builder, and belongs back in the tree.

**Decides:** whether the two-loop split is buildable now or waits on a richer map.

Proposed by the agent — a human judges the handback. No results recorded here.

## History
- 2026-07-24 evidence: (none) → assertion — retro-labeled: sources are founder notes, the agent's own sessions, or model ideation — no external party involved; floor rung per the ladder's own rule

## 2026-12-30 unattended sweep: examined for an instrument, and it cannot take one

The bar needs a person to classify what the builder filed back as evidence or a feature request, and a count of clarification requests from one session. No spec in the product repository reaches either. The repair is a person's: `ost-agent lane "Can a builder work from the map without ideating" --set humans-required`.

**A cheap way to run it now.** A real handback already exists, so no new session has to be staged: `INBOX:2026-12-30-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or.md`. It carries a measured finding (92 of 118 commands need an exemption, bar 39) and also a suggested node, so it is a fair case for the evidence-or-request judgement. The number of clarifications is not stated in it, and an unattended builder has nobody to ask, so a zero there would mean little.

No verdict, lane or rung was set.
