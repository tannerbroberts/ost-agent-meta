---
type: AssumptionTest
created: '2026-12-30'
evidence: assertion
lane: humans-required
threshold: >-
  1 of 1 operator says yes to agent verdicts, not only to verdicts a person
  recorded
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

**The question, with the real case attached.** "On 2026-12-30 the agent judged the test under 'A shipped CLI command must appear in an automation script or be declared unwired' refuted: 92 of 118 against a bar of 39. Should that verdict alone have stopped the next build, or only once you had confirmed it?"

**How to read the answer.** Yes to the agent's verdict supports the assumption. "Only once I confirm" refutes it and narrows the solution to person-recorded verdicts.

**What this does not settle.** Saying yes is not the same as being content after a wrong refutation has blocked something. The solution's kill condition covers that: it asks how many suspending verdicts a person later overturned.

A person outside the building is the measurement here: The operator owns the rule about what an agent's verdict may do to a gate, so only they can say whether it covers stopping a build.
