---
type: AssumptionTest
status: unvalidated
created: '2026-08-03'
evidence: assertion
threshold: Median time on the last ten is at least half the median on the first ten.
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

The assumption is that an operator facing a queue of drafts actually reads them. Faced with forty, they will approve in bulk — and bulk approval is indistinguishable from automation while feeling like oversight, which is worse than automating openly.

**Risk category: usability.**

**Design.** Present the operator with forty drafts from a real pass, one at a time, and record time spent on each and whether it was edited or rejected. Do not tell them what is being measured. Compare the first ten against the last ten.

**Why it is small.** The drafts exist — this pass alone produced far more than forty. The measurement is a timestamp per decision.

**What it will not cover.** One operator on one occasion, who knows the tree well and is unusually invested in it. Someone less invested would degrade faster, not slower, so this is close to the best case.

A human runs this and records the result.

## Issues
- 2026-12-31 2026-12-31 unattended sweep: examined for an instrument, and it cannot take one. The bar compares how long a person spends on the first ten and last ten drafts, so the person is the measurement. A weakness in the bar for whoever runs it: time spent stands in for reading, and someone can linger without reading or read quickly once practised. The design already records edits and rejections, but the bar ignores them. What a person should do: `ost-agent lane "Queue forty drafts for approval and record how long the operator spends on each" --set humans-required`. This surface cannot set the lane.
