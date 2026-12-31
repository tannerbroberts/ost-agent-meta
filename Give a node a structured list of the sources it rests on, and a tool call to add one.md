---
type: Solution
source: 'agent-ideation:2026-08-22-unattended-sweep'
created: '2026-08-22'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[A node can carry several sources without breaking the readers that assume it carries exactly one]]

**Variation dimension: what is measured — this candidate measures a declaration, where its sibling measures a mention.** The single-valued `source:` field becomes a list, and a tool call adds an id to a node that already exists. Mapping becomes a typed transition a pass performs on purpose, recorded in History like every other typed transition on this surface, rather than a side effect of how a paragraph was worded.

**Why this shape.** It fixes the root fact rather than working around it. The reason corroboration does not drain the queue is that a node can hold exactly one `source`, and every pass that appends a fifth corroborating record to a node is asserting a many-to-one relationship the data model cannot express. Making the field a list makes the model match what the tree has actually been doing since roughly its second week. It also composes with the believability ladder in a way prose cannot: `ost_set_evidence` caps a node's rung by what its source has earned, and a node resting on eight independent transcripts is a different claim from one resting on one — a distinction the current model erases and this one can carry.

**Compared to its siblings.** Strictly more expensive than "Count a source citation in a node's prose as a mapping" — a schema change, a migration for every existing node, a new tool on an already-large surface, and every reader that assumes `source` is a string. It buys unambiguity: a declared source cannot be a passing mention or a negation, so the sibling's silent-wrong-drain failure cannot occur. Against "Let a pass explicitly dispose of an evidence record it has read", it only drains records that genuinely corroborate something; records read and judged irrelevant still accumulate.

**What would make this the wrong pick.** It adds a write the agent must remember to make, so the queue drains only as well as passes are disciplined — and a pass that appends the corroboration prose and forgets the call leaves the tree in exactly today's state while believing it is done. It is also the one candidate here that touches the write boundary and the frontmatter schema, which is where this product's guards live; a migration over ~1,400 nodes is not a small blast radius for a counter.

⚠️ Unvalidated. Agent-ideated from this pass's own tool output.

## Definition of done

"Give one node two sources and check every reader of the source field still answers"

```
npx vitest run test/evidence/multi-source-node.test.ts
```

Green means a list-valued `source` does not break the five surfaces that read the field, and — the harder half — that none of them silently reports the first source as the whole truth. It is a `no-spec` red today. It settles the mechanical blast radius only: what rung a node resting on sources of differing standing should be capped at is a design question left open by a green run, and is stated as such on the assumption beneath this.

## 2026-12-30: the first half appears to be built, so what is left is the tool call

`source` can now be a list, in frontmatter and in `ost_create_node` (read in the product's `CHANGELOG.md` and `src/ost/cited-sources.ts`). Existing single-string nodes are read unchanged, so the migration over about 1,400 nodes that this body counts as a cost was not needed.

**What remains is the part that would drain the queue here**: a call that adds a source to an existing node. Nearly every record waiting in this vault restates a need that already has a node, and a list that can only be set at creation does not help those. The candidate is therefore much cheaper than its body says: one tool over a field that already holds lists. The open design question is the same as before, whether a pass should be able to clear its own work list this way.

**Its instrument needs a look before anyone builds.** "Give one node two sources and check every reader of the source field still answers" tests the half that now exists, not the missing call. It could pass on arrival once its spec is written.

**Limits.** Source read, nothing run. I did not find out whether `ost_merge_nodes` carries a merged node's sources onto the survivor: `src/ost/vault.ts` is cut off before that function on this surface.

## Issues
- 2026-12-31 2026-12-31 (UTC) unattended sweep: the missing half appears to have shipped in another form. The 2026-12-30 section says what remains is a call that adds a source to an existing node. `ost_add_evidence` does that job: it records the id on the node, and 15 records attached this way left the unmapped queue (2771 to 2756). It writes an evidence line, not the `source` field this candidate proposed. For a human: decide whether this candidate is now met or should be deferred before anyone builds it. No status changed; nothing was run.
