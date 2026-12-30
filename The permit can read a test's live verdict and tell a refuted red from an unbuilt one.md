---
type: Assumption
created: '2026-12-30'
evidence: assertion
authorship: machine
---
#Assumption #unvalidated #evidence/assertion
[[A live refuted verdict withholds the permit, and revising the bar or the evidence gives it back]]

**Risk category: feasibility.** The belief is that the verdict already on a test is enough for the permit to decide: refuse while a `refuted` answer is live, clear again once it is not, and leave solutions without a refutation alone.

**Why it could be false.** A verdict stops being live when evidence is added or the bar changes, so an unrelated piece of evidence could hand the permit back by accident. A solution with several tests also needs the permit to skip only the refuted one. And the permit is computed for every solution during a sweep that has a time budget, so reading verdicts there has to stay cheap.

**What was read.** `answerOf` in `src/eval/evidence-debt.ts` returns the live verdict, and `buildable.ts` already imports `hasVerdict` from the same file. Read, not run.
