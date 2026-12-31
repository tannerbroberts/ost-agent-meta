---
type: AssumptionTest
created: '2026-12-31'
evidence: assertion
lane: humans-required
threshold: >-
  at least 6 of the last 10 attempts end with a spec the loop accepted and
  recorded as red
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

**What to do.** List the last ten times the build loop tried to write a missing spec. For each, note whether the loop accepted the spec and recorded a red, or refused it, and why.

**Who is counted.** Attempts, not specs: a spec tried three times counts three times, because each attempt costs a firing. If fewer than ten attempts exist, the answer is inconclusive rather than scaled up.

**The bar is my guess.** Six of ten is where I judged that bringing this work forward beats retrying a target that has failed every time. Change it before counting, not after.

**What it does not settle.** Whether accepted specs go on to become shipped work.

A person outside the building is the measurement here: The operator has to count these, because the attempts are recorded in the build loop's state directory and git branches on their own machine, which neither the repository's tests nor this surface can read.
