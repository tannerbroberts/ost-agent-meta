---
type: Solution
status: unvalidated
created: '2026-08-03'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[Every reader of the tree can be made to honour a retraction, and there are few enough to do it]]

Nothing is deleted; a later append declares an earlier node retracted, names the reason, and every consumer of the tree — the sweep, the gates, the duplicate scan, the counts — reads that declaration and excludes the node. The history stays complete and legible, and the live tree stops carrying the mistake.

The vault already does a version of this: a `deferred` node is withheld from the duplicate scan while still counting toward every gate. Retraction is that mechanism made explicit and made total, so a node can be taken fully out of circulation without anything being lost.

**Compared to the alternatives.** This is the only option that helps after the fact, which makes it the only real answer to the need as stated — preview and a wider refusal set both act before the write and do nothing for what is already on disk. The price is that every reader must be taught to honour retraction, and a reader that forgets is worse than no retraction at all, because the node now looks handled while still being counted.

**What would make this the wrong pick.** If retraction is cheap to invoke, it becomes an undo button, and append-only stops meaning anything in practice. Who may retract, and on what grounds, is the design question — and it probably belongs to a human, not to the pass that made the write.

## Definition of done

"Audit every consumer of the tree for whether it would honour a retraction flag"

```
npx vitest run test/ost/retraction-consumers.test.ts
```

**Already green: a builder should not pick this up as unbuilt.** The test's Instrument Log records red on 2026-08-04 (no spec file yet) and green later the same day. Green means one planted retracted node is excluded by every node-reading path the spec covers.

**What was built, read in the spec on 2026-12-27.** `retractNode` in `src/ost/results.ts` takes the name of the person retracting and a reason. The heading is reserved: the spec's header says it plants attempts to author it through every mutating tool, drop it through an edit, and copy it onto a live node through a merge. So the design question above was answered as this node guessed: a human retracts, an agent cannot.

**What a green spec does not settle.** This node used to say that a reader written next year would not know retraction exists. The spec now covers that: it pins the list of modules that read nodes, and fails if anything outside `src/ost/` parses a node file itself. The list stands at 12 and the test's bar is "at most 12", so the next module that reads nodes will fail the spec even if it honours retraction. What remains open is whether anyone wants this: no recorded result says an operator has retracted a node or needed to.

**For a human.** Status still reads `unvalidated`. Whether to record this as shipped, and to file a result on the test, is yours. The read was capped partway through the spec, no test was run, and no release was checked.

## History
- 2026-08-05 unlinked "Audit every consumer of the tree for whether it would honour a retraction flag" — moved under "Every reader of the tree can be made to honour a retraction, and there are few enough to do it" — the belief this test measures now has a node of its own
- 2026-12-27 body edited — The Definition of done said "Red today: retraction does not exist", but the test's own Instrument Log has read green since 2026-08-04 and the spec imports retractNode. A builder reading the old text would rebuild existing work. The claim that nothing protects against future readers was also stale. The proposal and comparison paragraphs are unchanged.
