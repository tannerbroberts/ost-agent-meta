---
type: AssumptionTest
created: '2026-12-31'
evidence: assertion
threshold: no more than 4 of 10 firings go to the failing target
instrument: npx vitest run test/automation/stuck-target-backoff.test.ts
sight: grounded
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

**What the spec asserts.** It simulates ten firings in a row on a fixture with one target that fails every time, making no model call, and counts how often that target is selected. Skipping one, two, then four firings puts the attempts at firings 1, 3, 6 and 11, so three are expected and the bar leaves room for one more.

It then repeats the run with a prose note added to the solution after the second failure, and the same bar must hold. This is the half that could prove the belief wrong. A last case changes the test's bar, and the target must become selectable at once.

**Why it should fail today.** By the builder's account a lone stuck target is selected on every firing, so the count would be 10 of 10. The spec file does not exist yet, so the first run will read `no-spec`, the weak kind of failure.

**What a pass does not settle.** Whether the freed firings do anything useful, and whether any stuck target ever succeeds on a later try.

## Instrument Log
- 2026-12-31 **no-spec** (exit none) `npx vitest run test/automation/stuck-target-backoff.test.ts` — test/automation/stuck-target-backoff.test.ts does not exist — no spec was collected, so nothing was measured
