---
type: Solution
source: >-
  INBOX:2026-12-30-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or.md
created: '2026-12-30'
evidence: assertion
killIf: >-
  Suspended permits turn out to be mostly wrong refutations: a person overturns
  more than half of the verdicts that suspended one
killBy: '2027-03-31'
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[The permit can read a test's live verdict and tell a refuted red from an unbuilt one]]
[[The operator would let a verdict the agent recorded stop a paid build with nobody watching]]

**Variation dimension: where it lives. The stop sits in the permit itself and is driven by a verdict already on the tree.** Its siblings put it in the loop's own state (a count), in the builder's report, or in the kind of spec.

**The idea.** When the live answer on a test is `refuted`, that test's red stops licensing a build. The refusal names the test and the verdict. The permit returns when the verdict stops being live, which already happens when new evidence lands or the bar is changed, or when a later verdict replaces it. If the solution has another test that is red and not refuted, that one can still license work.

**What prompted it.** The build loop's note of 2026-12-30 reports a third paid pass on "A shipped CLI command must appear in an automation script or be declared unwired" after its test had been judged refuted (92 of 118 commands need an exemption, the bar allows 39). The builder's account is that the permit still read CLEARED, and that discovery's own "do not build" note changed the node file and so reset the loop's stuck counter. The builder suggested this candidate.

**What the code shows, read and not run.** `permitFrom` in `src/eval/buildable.ts` refuses a `deferred` solution, then picks the first test observed red and not green. No verdict is consulted in that path. `answerOf` in `src/eval/evidence-debt.ts` already returns a test's live verdict. The stuck counter lives in the build script, which this pass could not read, so the reset is the builder's report only.

**Against its siblings.**
- "After two builds leave an instrument red on an assertion, the loop files the target as disputed and stops selecting it" needs no judgement, but lets go when the node file changes. Writing down why not to build changes the file.
- "The builder files a structured disconfirmation that the loop carries into the tree beside the red" records why the idea lost and stops nothing by itself.
- "Replay-style instruments are a distinct kind whose red is a finding, not a permit" acts before any verdict exists, but depends on classifying specs correctly.

**Where it fails.** It does nothing until somebody records a verdict, so the first wasted build still happens. A wrong refutation blocks good work quietly. And most verdicts here would be the agent's, so an unattended pass gains the power to stop a build, though not to start one.

**Cost.** One check in the permit and one refusal message.

Unvalidated. One operator's loop, one observed case; this says nothing about demand.

## Definition of done

"A live refuted verdict withholds the permit, and revising the bar or the evidence gives it back"

    npx vitest run test/eval/refuted-permit.test.ts

The spec is unwritten as of 2026-12-30, so today's failure would be `no-spec`. The assertion it needs is stated on the test.
