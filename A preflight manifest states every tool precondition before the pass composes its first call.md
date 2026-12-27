---
type: Solution
source: 'TRANSCRIPT:1744f10a-e7ce-4e46-a573-a1d99c44960c'
created: '2026-08-06'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[A generated manifest can only carry the rules the schemas know, and the refusal that bit hardest is not one of them]]
[[Most refusals are expressible as conditions knowable before the call]]

**The idea.** The run reads one machine-generated manifest at startup that states, per tool, the preconditions a caller cannot otherwise see: that a write requires a prior read of the same path, that a response is refused above a size, that a parameter set is closed, that an evidence rung is capped by provenance. The cost of each rule is paid once, at composition time, instead of a turn at a time in the middle of unattended work.

**Why this shape.** The parent opportunity's census establishes that the refusal text is already correct and already names the remedy — the run complies the same turn, every time. So the constraint is not clarity, it is arrival time. A manifest changes when the rule reaches the caller, and changes nothing about what the rule says.

**How it differs from its siblings.** This one teaches. "The surface satisfies a precondition it could have satisfied itself" removes the rule instead of teaching it, and "Every response that can be refused for size states its size first" makes one class of limit observable rather than declaring all of them. This is the broadest and the cheapest to author, and it is also the weakest: a manifest is only as good as the caller's willingness to read it before acting.

**Where this fails, stated so it can be judged.** A run that receives a manifest may still compose the colliding call — the corrections header this vault's own unattended runs already carry is a partial instance of this idea, and sessions still hit refusals it did not cover. A manifest also has to be generated from the surface rather than written by hand, or it becomes a second statement of the rules that drifts from the first, which is the failure recorded under "A guard derived the rule it was checking, so it agreed with the bug for 23 releases".

**Cost.** Generation from the existing tool schemas plus a startup read. No new refusal, no new state.

⚠️ Unvalidated. Agent-originated, from the agent's own transcripts — usability evidence, not evidence that anyone wants this.

## Definition of done

"Measure what fraction of recorded refusals a schema-derived manifest could have named"

```
npx vitest run test/preflight/manifest-covers-observed-refusals.test.ts
```

Green means a manifest generated from the tool schemas alone names a rule covering at least 60% of the distinct refusal classes in the captured transcript corpus. Below that bar the solution's cost argument is refuted rather than refined, because the rules that actually bite would be living outside the schemas it generates from.

Named in plain text rather than linked: the test's one wikilink is held by its parent assumption, "A generated manifest can only carry the rules the schemas know, and the refusal that bit hardest is not one of them".

### Merged from "Publish the preconditions of every call so they can be checked before it is made" — 2026-12-27

Merged from "Publish the preconditions of every call so they can be checked before it is made". What it adds:

**Rules a caller can evaluate, not only read.** Each refusal is published as a condition over things known in advance: this parent exists, this layer may sit under that one, this source has earned at most this rung, this heading is reserved. Conditions that cannot be expressed outside the tool will still be discovered by refusal, so the improvement is partial.

**A second definition of done.** "Try to express every refusal this tool can issue as a precondition, and count the ones that resist"

```
npx vitest run test/mcp/refusal-precondition-coverage.test.ts
```

Green means the refusals that can be written as a caller-checkable precondition cover at least 70% of the refusals actually fired, weighted by the usage traces and not counted flat. A flat count would be dominated by rare paths.

**How the two tests differ.** The one above this section asks how much of the recorded friction a manifest generated from schemas alone could name. This one asks how much of this tool's own refusals could be expressed at all. The first can fail while the second passes, which would mean the rules are expressible but not from the schemas.

**What this one leaves open.** It covers this tool's refusals only, not the harness's. It does not test drift: a separate check would have to show that the published rules and the enforced rules stay in step.

## History
- 2026-08-05 unlinked "Try to express every refusal this tool can issue as a precondition, and count the ones that resist" — moved under "Most refusals are expressible as conditions knowable before the call" — the belief this test measures now has a node of its own
- 2026-12-27 merged "Publish the preconditions of every call so they can be checked before it is made" into this node and deleted its file — Same mechanism: publish the preconditions of each call as data the caller reads before composing. Both name drift between the published copy and the enforced rules as the main risk. They differ only in which refusals their tests count, and both tests are kept. (carried 1 reserved section(s) across)
