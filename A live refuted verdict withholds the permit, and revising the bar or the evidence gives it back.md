---
type: AssumptionTest
created: '2026-12-30'
evidence: assertion
threshold: >-
  All 5 of 5 fixture cases return the stated permit, with zero permits cleared
  on a live refuted test
instrument: npx vitest run test/eval/refuted-permit.test.ts
sight: grounded
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

**What the spec calls.** `buildPermit` from `src/eval/buildable.ts`, on small fixture trees whose tests are all observed red. No model, no network.

**The five cases:**
1. One test, live `refuted` verdict: not cleared, and the reason names the test and the word "refuted".
2. Same tree, bar changed after the verdict: cleared.
3. Same tree, new evidence added after the verdict: cleared.
4. Two red tests, one refuted: cleared, and the permit names the other test.
5. One red test with no verdict: cleared, as today.

**Why it should fail today.** Case 1 is the one that matters. `permitFrom` consults no verdict, so it should return cleared. Case 4 also fails if the refuted test comes first. Cases 2, 3 and 5 should already pass and guard against over-blocking. This is read from the source, not run.

**State of the instrument.** The spec file does not exist, so the first observation will be `no-spec`. That is the weaker kind of red; it becomes a real one when case 1 is written and fails.

**What a green does not settle.** That refuted verdicts are right, that the operator wants this, or that the loop saves anything. Case 3 passing also means any new evidence, relevant or not, gives the permit back; whether that is too easy a release is a separate question.

## Instrument Log
- 2026-12-30 **no-spec** (exit none) `npx vitest run test/eval/refuted-permit.test.ts` — test/eval/refuted-permit.test.ts does not exist — no spec was collected, so nothing was measured
