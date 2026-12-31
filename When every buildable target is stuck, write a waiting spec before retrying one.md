---
type: Solution
source: 'TRANSCRIPT:0f069d58-9bd4-4715-82f6-6fed21cd630f'
created: '2026-12-31'
evidence: assertion
killIf: >-
  Firings that write a spec while a target is stuck mostly end with that spec
  refused, so the time is still wasted
killBy: '2027-02-15'
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[Selection can tell that every buildable target is stuck and go to spec-writing instead]]
[[Most specs waiting behind a stuck target can be written and accepted without a person]]

**Variation dimension: who does the work. The loop does, by doing different work.**

**The idea.** When the only buildable targets are ones the loop has already marked stuck, it treats the build list as empty and moves on to writing a missing spec. The stuck target is tried again only when no spec is waiting.

**Against its siblings.** This is the only one that turns the stuck time into finished work, and it needs no opinion about whether the stuck idea is wrong. It saves no money: every firing still spends a model call. "Each failed retry of a stuck target doubles the wait before the next one" saves some, and "A firing with only stuck targets asks the operator one question and spends nothing" saves the most.

**Where it fails.** Once the waiting specs run out, the loop returns to retrying the stuck target every firing. It only delays that part of the problem. Writing specs also creates more buildable targets, some of which may get stuck in turn.

**Where it came from.** The builder proposed it in two reports (`0f069d58`, `1abffb71`) and noted that it needs no ruling on whether an agent's verdict may stop a build.

The three candidates here were written in one context, not by separate blind ideators, so they may be less varied than they look.

## Definition of done

"With one stuck target and one waiting spec, the next firing picks the spec"

    npx vitest run test/automation/stuck-target-yields-to-spec-first.test.ts

The spec is unwritten as of 2026-12-31, so today's failure would be `no-spec`. The assertions it needs are on the test. Passing it does not show that the waiting specs can be finished; a second test, answered by the operator, covers that.
