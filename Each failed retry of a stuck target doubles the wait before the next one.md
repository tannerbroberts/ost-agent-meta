---
type: Solution
source: 'agent-ideation:2026-12-30-unattended-sweep'
created: '2026-12-31'
evidence: assertion
killIf: >-
  Over a month of retries, no stuck target ever ships on a later attempt, so
  retrying at all is the waste
killBy: '2027-03-01'
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[Doubling the wait after each failure frees most firings without a person choosing which target to drop]]

**Variation dimension: automated versus manual. Fully automatic, with no person and no judgement about the idea.**

**The idea.** After a target fails, the loop skips it for one firing, then two, then four, up to a ceiling. The skipped firings go to whatever else is available, or end without a model call. A change to the test's command or its bar resets the wait. A change to the solution's prose does not, because a note saying "do not build this" would otherwise restart the retries.

**Against its siblings.** It keeps working when there is no other work to do, which "When every buildable target is stuck, write a waiting spec before retrying one" does not. It never needs an answer, unlike "A firing with only stuck targets asks the operator one question and spends nothing". What it gives up is speed: a target that failed because the machine was busy also waits.

**Where it fails.** It never concludes anything. A dead idea is still retried now and then forever, only more cheaply. The ceiling is another number somebody has to choose.

Written in the same context as its siblings, not blind.

## Definition of done

"Over ten simulated firings a target that always fails is tried no more than four times"

    npx vitest run test/automation/stuck-target-backoff.test.ts

The spec is unwritten as of 2026-12-31, so today's failure would be `no-spec`. The assertions it needs are on the test.
