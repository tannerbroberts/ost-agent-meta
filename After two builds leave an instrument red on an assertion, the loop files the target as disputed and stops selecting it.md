---
type: Solution
source: 'agent-ideation:2026-08-20-unattended-sweep'
created: '2026-08-20'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[The per-target attempt count survives between firings and is consulted when a target is selected]]

**Variation dimension: automated versus manual. A count, with no judgement anywhere in it.**

**The idea.** When two builds in a row end on the same failing assertion (not a `no-spec`, not a compile failure; `src/ost/instrument.ts` already keeps those apart), the loop marks the target `disputed` in its own state and stops selecting it. It says so in the report. Discovery then sees a target the loop has stood down from and can propose `deferred` or a reframing. The marker is in loop state, not in the tree, so no tree invariant moves.

**Two rules added on 2026-12-31, because the existing stuck count leaks without them.**
1. **Only a change to the test's command or its bar releases the target.** The first version released it on any change to the node file. By the builder's account, a "do not build" note was enough to restart the builds.
2. **The hold applies even when nothing else is buildable.** By the builder's later account, the count reads 7 on an unchanged node and the loop picks the target anyway, because it falls back to a stuck target when the list is otherwise empty.

**Why two is enough.** Two builds that end on the same failing assertion, with the definition unchanged, are a repeatable measurement: either the idea is wrong or the definition is. Neither is a reason for a third model call.

**Against its siblings.** It trusts nobody: not the builder's account ("The builder files a structured disconfirmation that the loop carries into the tree beside the red"), not a classification of the spec ("Replay-style instruments are a distinct kind whose red is a finding, not a permit"), and not a recorded verdict ("A refuted verdict suspends the build permit until the test or the solution is revised").

**A near neighbour under another need.** "Each failed retry of a stuck target doubles the wait before the next one" also acts on the count, but keeps retrying ever more rarely. This one stops until the definition changes.

**Where it fails.** It cannot tell a refuted idea from a badly built one; it can only say "stop spending here". A solution that genuinely needs three attempts is stood down after two.

**Cost.** Smaller than first thought, since the script already keeps a stuck-target table: a different release key, and no fallback for disputed targets. That table's code was not read to its end, so the size is a guess.

## Definition of done

"Replaying the PR #130 sequence, the preflight refuses the third selection of a twice-red unchanged target"

    npx vitest run test/loop/disputed-target-exclusion.test.ts

The spec was unwritten as of 2026-08-20 and has not been re-checked. It covers the third selection. It does not yet cover the two rules above: a prose edit must not release the target, and a disputed target must stay out when it is the only one. Whoever writes the spec should add both. Passing it settles that exclusion is feasible; the number two, and what the marker means to discovery, stay open.

## Evidence
- 2026-12-30 INBOX:2026-12-30-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or.md — This candidate releases a target when its node's file hash changes. The builder reports that discovery's "do not build" note changed the node file and reset the loop's existing stuck counter, so a third paid build followed. The proposed release rule would let go in the same case. The counting half is not contradicted; a release rule keyed to the instrument or its bar would avoid this. [bears: contradicts]

## Standing
- 2026-12-31 **revise** (reviewed by agent:mcp) — The node claims that a count of failed builds can stop the loop spending on a target. Two contrary reports together show the count exists and still does not stop it, for two different reasons: the hold is released when any text in the node file changes, and a lone stuck target is selected again through a fallback. Neither shows that stopping on a count is a bad idea; both show the rule as written would leak. So the idea stays and its release rule and its scope change. I would call this wrong if a build still repeated with both leaks closed. Both reports come from the builder; the selection code was not read to its end. [contrary: 2] [weighed: INBOX:2026-12-30-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or.md; TRANSCRIPT:1abffb71-50be-4ce8-95dc-4d30f425efa5]

## History
- 2026-12-31 body edited — Two builder reports show the count already exists and still leaks: a prose change releases the target, and a lone stuck target is re-selected by a fallback. The release rule and scope are changed to close both; the old text said the count was probably not persisted.
