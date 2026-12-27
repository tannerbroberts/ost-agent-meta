---
type: AssumptionTest
status: unvalidated
created: '2026-08-03'
evidence: assertion
threshold: At least 6 of 10 have a check expressible without a model's judgement.
instrument: npx vitest run test/ost/regretted-write-invariants.test.ts
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

The assumption is that regretted writes are mostly mechanically detectable — that for a typical bad write there exists a check, expressible over the call's arguments and the tree's state, which would have refused it. If most regrets turn on judgement instead, the refusal set cannot grow to meet them.

**Risk category: feasibility.**

**Design.** Collect the last ten writes a human considered mistakes, from the annotations and history already in the vault. For each, write down the check that would have caught it, and mark whether that check is expressible over information available at call time without a model's opinion.

**Why it is small.** The material already exists in the vault, and the output is ten yes-or-no judgements with the proposed check written next to each.

**What it will not cover.** It looks only at regrets that were noticed and recorded. Bad writes nobody has spotted are absent from the sample by construction, and they may be exactly the kind no check would catch.

## History
- 2026-08-04 instrument: (none) → npx vitest run test/ost/regretted-write-invariants.test.ts — The threshold — "at least 6 of 10 have a check expressible without a model's judgement" — becomes a property of committed code the moment the checks are written: the spec commits the ten regretted writes already recorded in this vault's annotations and history as fixtures, replays each against the pre-write invariant set, and asserts at least six are refused on information available at call time. It fails today because no pre-write invariant set exists and no regretted write is committed as a fixture.

## Instrument Log
- 2026-08-06 **red** (exit 1) `npx vitest run test/ost/regretted-write-invariants.test.ts` — No test files found, exiting with code 1
- 2026-08-20 **green** (exit 0) `npx vitest run test/ost/regretted-write-invariants.test.ts` — Duration  638ms (transform 219ms, setup 0ms, collect 370ms, tests 34ms, environment 0ms, prepare 31ms)

## 2026-12-27 — read this before recording a result: the green does not measure the 6-in-10 bar

The spec was read in full, not run. Its eight replays are real: each makes the regretted call, or one like it, and would fail if the guard were removed. The rate is the weak part.

- **The threshold check cannot fail.** The last test sets `mechanicallyCaught = 8` and `totalFixtures = 10` by hand, then asserts 8 >= 6 and 10 = 10. Nothing counts the replays.
- **The ten are not "the last ten writes a human considered mistakes".** By the spec's own comments, regrets 5 to 8 come from source comments and another spec's notes about defects that already had a guard. A case found through its guard will always count as caught. Regret 8 is described as an injection route found by reviewers, not as a write someone regretted.
- **Regrets 1 and 2 are nearly one case:** both are empty or `undefined` content refused by the same check.
- **The two misses were chosen on purpose,** as the spec says, so 8 of 10 is a result of the selection.

**What would answer the question.** List regretted writes from this vault's Issues and History sections in date order, take the last ten without looking at whether a guard exists, and only then mark each one. That is the design this node already describes.

**Limits.** The provenance of each regret is taken from the spec's comments and was not traced back. No instrument, result, rung or status changed.
