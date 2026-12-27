---
type: Solution
source: 'agent-run:autonomous-loop-2026-08-06'
created: '2026-08-06'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[Status alone decides what belongs in the instrument queue]]

**The idea.** `computeNextWork` excludes any Solution whose status is `shipped` when it builds `solutionsMissingInstruments`. One predicate, no judgement: a solution the operator has recorded as built is not owed a command that fails today, because no such command exists.

**Why this one.** It is the cheapest of the three and it matches what the queue is actually for. `solutionsMissingInstruments` exists to hand a builder something to build; a shipped solution has nothing left to build, so its presence in that list is noise by definition. The same argument already applies elsewhere in the tool — `retiredFromDuplicateScan` shows the sweep is willing to withhold `deferred` nodes from one analysis while every gate still counts them — so this is an existing pattern applied to a status it was not applied to.

**How it compares to its siblings.**
- "Ask a shipped solution for its observed exit code instead of an instrument" keeps the node in the queue and changes the demand. It collects more — a shipped solution ends up with a recorded run — at the cost of a second queue shape and a second thing the pass must know how to answer. This one collects nothing extra and costs a line.
- "Refuse an instrument that passes on arrival" moves the guard to the write boundary and leaves the queue noisy. It catches the bad answer everywhere, including for solutions nobody marked shipped, which is a strictly larger net; but it needs to execute a command to know, which is a much bigger mechanism than a status check.

**Where this fails, stated so it can be judged rather than assumed.** It trusts `status: shipped` completely, and nothing in the tool verifies that status against the repository — a human or an agent sets it from prose. So a solution marked shipped in error disappears from the queue silently, and the tree loses the one prompt that would have surfaced it. The tree already holds a human-required test on exactly this risk ("Audit every shipped solution against the repository before trusting the exclusion"), which is the honest cost of the cheap option. It also does nothing for the 20% figure's real cause if some of the 39 unshown queue entries are unshipped-but-unbuildable for other reasons.

**Cost.** A status predicate in `computeNextWork` and one spec. Comparable to the annotation that would otherwise be written on each shipped node every pass.

⚠️ Unvalidated. Proposed by an unattended pass that was itself being handed the unsatisfiable work, which is a reason to trust the observation and discount the conviction.

## Definition of done

"Filter the queue on shipped and count what is still unsatisfiable"

```
npx vitest run test/ost/instrument-queue-excludes-shipped.test.ts
```

Red today: this pass observed five `status: shipped` solutions sitting in the live `solutionsMissingInstruments` queue, so the exclusion is demonstrably absent. Green when `computeNextWork` filters them out and the survivors are entries a spec could settle.

The test title is quoted rather than linked because it is already wikilinked once by its parent Assumption, and a second link would fail `check`'s single-backlink rule.

## 2026-12-27 — this exclusion is live, and the definition of done above is out of date

"Red today" no longer holds. `solutionsMissingInstruments` drops a solution marked `shipped` when its `## History` gives a reason for the promotion (`trustsShippedStatus` in `src/eval/shipped-audit.ts`). A bare status change stays in the queue, which answers the risk named above that the status would be trusted completely. The spec is `test/ost/shipped-status-audit.test.ts`, read in full this firing and not run.

The command above names `test/ost/instrument-queue-excludes-shipped.test.ts`. It was logged green on 2026-08-18 and is not in the repository now.

**For a human:** decide whether this node should be marked `shipped`. Its test also asks that at most 10% of what remains be unsatisfiable by any spec, and that half is not met: the notes on "Route the humans-required solution into the ask queue instead of dropping it from the instrument queue" found none of the 25 shown entries instrumentable.

"A shipped solution leaves the instruments queue, because built behaviour cannot carry a red-now command" is the same mechanism under a different need. It was not merged, because that would leave "Each pass leaves me more to check than it started with" with two solutions.
