---
type: AssumptionTest
created: '2026-12-31'
evidence: assertion
threshold: 0 of 3 fixture firings select a stuck target while a waiting spec exists
instrument: npx vitest run test/automation/stuck-target-yields-to-spec-first.test.ts
sight: grounded
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

**What the spec asserts.** It runs the script's selection step, with no model call, on three fixtures that each hold a waiting spec:
1. One stuck target. The spec is chosen.
2. Two stuck targets. The spec is chosen.
3. One stuck target, with an earlier refused attempt recorded against a different spec. The untried spec is chosen.

Two controls keep it from passing trivially. With one target that is not stuck, that target is chosen. With one stuck target and no waiting spec, the stuck target is still chosen.

**Why it should fail today.** By the builder's account, fixture 1 picks the stuck target. The spec file does not exist yet, so the first run will read `no-spec`, which is the weak kind of failure and permits no build. The selection step may have to be made callable on its own before this can be written.

**What a pass does not settle.** Whether the specs written this way are any good, or whether the firing was worth its cost.

## Instrument Log
- 2026-12-31 **no-spec** (exit none) `npx vitest run test/automation/stuck-target-yields-to-spec-first.test.ts` — test/automation/stuck-target-yields-to-spec-first.test.ts does not exist — no spec was collected, so nothing was measured
