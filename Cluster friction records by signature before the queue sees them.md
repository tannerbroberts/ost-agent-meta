---
type: Solution
source: 'agent-run:autonomous-loop-2026-08-06'
created: '2026-08-06'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[A mechanical signature groups the redundant records without burying the singleton]]
[[A signature can group the friction records without collapsing distinctions that matter]]
[[Friction shapes are separable by a mechanical signature]]

**The idea.** The transcript harvester stops emitting one record per session. It groups friction events by signature — tool name plus error class, so "permission denied on a declared MCP tool" is one signature however many sessions hit it — and emits one record per signature, carrying the count and the contributing session ids.

**Why this one.** It attacks the problem where it is made rather than where it is felt. The 65 records are not 65 observations; this pass read four of them and found four repeating shapes. A queue that showed "permission denied on a declared tool — 41 events across 18 sessions" would be both smaller and more informative than what it shows now, and the operator's original ask — usage feeding back automatically — is better served by a frequency than by a diary.

**How it compares to its siblings.**
- "Let a friction record corroborate an existing opportunity" is the more valuable end state but needs a judgement per record and a new edge type. This one needs no judgement at all: the signature is mechanical, so it works unattended and on a surface with no reasoning budget left.
- "Record a read-and-skipped judgement" is pure disposal. This one preserves the count, which is the part worth keeping.
- Clustering and corroboration compose well — cluster first, attach the cluster — and if both ship this one should ship first because it makes the second one's per-item judgement cost fall by an order of magnitude.

**Where this fails, stated so it can be judged rather than assumed.** A signature is a guess about what makes two events the same, and the interesting friction is often the singleton. The `clarifying_question` in session `2a4bcf6e` — an unattended firing stopping to ask a human which of three ways to proceed — appears once and matters more than the fortieth permission denial; a frequency-ranked queue buries it. Clustering also destroys the narrative inside a session, and some of these records are only legible as a sequence: read three retries followed by a denial and you can see what the agent was trying to do, which a bag of counts loses. Worst case it makes the queue tidy and the tree blind to exactly the events worth reading.

**Cost.** A signature function and a change to the harvester's emit step. The cheapest of the three, and the only one that changes nothing about the tree's data model.

⚠️ Unvalidated. Nobody has confirmed that a count is what the operator wants from self-observation rather than a readable account of what went wrong.

## Definition of done

"Run the signature over the real 65 and check the singleton survives"

```
npx vitest run test/adapters/friction-signature-clustering.test.ts
```

Red today: the harvester emits one record per session and computes no signature anywhere — this pass's 65-item queue is the evidence. Green when the corpus collapses to ≤8 clusters AND session `2a4bcf6e`'s lone `clarifying_question` is still individually listed. Both halves, or re-cut the signature rather than tuning it.

The test title is quoted rather than linked because it is already wikilinked once by its parent Assumption, and a second link would fail `check`'s single-backlink rule.

## Evidence — the queue this solution targets is now 234 records deep (unattended sweep, 2026-08-17)

`ost_next_work` reported 236 unmapped evidence items this pass, 234 of them auto-captured `TRANSCRIPT:<session-id>` friction records of the shape "Session `<id>` (this vault's own unattended firings — nobody was watching) produced N friction events (tool_error ×A, retry ×B)" — sampled several, including the largest (`TRANSCRIPT:1c8a3722-b8a5-4828-b57e-c45b1566cf6d`, 9 events). All are self-generated observed-class evidence of the same already-well-mapped need (tool friction during unattended firings), differing only in session id and counts. This pass did not create an Opportunity per record: doing so would be exactly the "redundant records" failure this solution and its sibling assumption already name, at 234x the scale the two assumption tests beneath this solution were written against. Left unmapped rather than duplicated; they will keep re-surfacing every pass at this volume until either this clustering solution ships or a human decides individual friction transcripts should stop being ingested as separately-trackable evidence at all. The two genuinely distinct items in this pass's unmapped batch (a backgrounded-session note already cited elsewhere, and a build-loop falsification note) were handled individually rather than through this backlog.

## Evidence — queue still 290 records deep (unattended sweep, 2026-08-18)

`ost_next_work` reports 291 unmapped evidence items this pass; the overwhelming majority remain the same self-generated `TRANSCRIPT:<session-id>` friction records this solution targets, now well past the 234-record count observed on 2026-08-17. Same decision as the prior pass: not duplicating them into individual Opportunities. The backlog keeps growing at roughly one record per unattended firing and will keep doing so until this clustering solution ships or a human decides to stop ingesting individual friction transcripts as separately-trackable evidence.

## Evidence — queue now 317 records deep (unattended sweep, 2026-08-19)

`ost_next_work` reports 317 unmapped evidence items this pass, up from 290 on 2026-08-18 and 234 on 2026-08-17 — roughly 27-56 new records per day, almost entirely self-generated `TRANSCRIPT:<session-id>` friction records this solution targets. Same decision as the two prior passes: not duplicating them into individual Opportunities. This pass also confirmed directly (via a denied `Glob` on the product repo, see "The agent's repo sight fails mid-pass...") that this unattended surface cannot write or run the instrument above even if it wanted to — building this solution needs an attended session with repo write access, not another discovery pass. The backlog will keep growing at this rate until either this solution ships or a human decides to stop ingesting individual friction transcripts as separately-trackable evidence.

### Merged from "The transcript adapter rolls near-identical sessions into one record before storing them" — 2026-12-27

From "The transcript adapter rolls near-identical sessions into one record before storing them" (source `TRANSCRIPT:3b9eaea5-d098-4f47-ad0a-65871012d639`), what it adds:

**The change lands in `adapters/transcript.ts`,** keyed on tool name plus error class, one record per signature per window. The window is a second arbitrary choice: an event straddling it appears twice with two partial counts.

**The loss is chosen by whoever writes the signature.** Two denials of one tool, one a misconfiguration and one a real capability gap, collapse before any reader sees them. One record per session is crude but faithful.

**It does nothing for records already stored,** which were written under the old scheme.

**The count, totalled on 2026-08-28 over 458 stored records** (literal substring counts, no code run; record shares overlap and do not sum):

| Friction shape | Events | Records | Share of corpus |
|---|---|---|---|
| "File has not been read yet" | 374 | 206 | 45% |
| "but you haven't granted it yet" | 209 | 110 | 24% |
| "Blocked: sleep" | 35 | 32 | 7% |
| "could not be parsed as JSON" | 24 | 19 | 4% |

These four are 642 of 1,064 tool errors (60%), which supports the claim that many records are one observation. It does not show these shapes are the right grouping: the denial family is where a careless signature destroys meaning. "The queue groups identical friction shapes into one item with a count" refers to this distribution by the merged node's title.

**Second definition of done, carried across with its assumption and test**

"Feed the signature two denials of one tool and two different error classes and require two groups not one"

```
npx vitest run test/adapters/transcript-rollup.test.ts
```

Recorded as `no-spec` when written; not re-checked at the merge. Write the separating assertion first: a permission denial and an `InputValidationError` on the same tool must not merge. Both strings exist in the stored corpus, so the fixture can be transcribed.

### Merged from "The queue groups identical friction shapes into one item with a count" — 2026-12-27

From "The queue groups identical friction shapes into one item with a count" (agent-ideated 2026-08-07), what it adds:

**The signature is stated more exactly:** tool name plus the normalised refusal text, with paths and ids stripped. It claims only that two near-identical refusals are the same observation. It says nothing about needs.

**It does not clear the backlog.** Grouped items are still unmapped items, so corroboration still has nowhere to go. The count is also visible only while the entry is unmapped, a weaker place for it than on the opportunity itself.

**Real fixture strings, located 2026-08-28 in 458 stored records.** The collapse half: "File has not been read yet. Read it first before writing to it.", which arrives from both Write and Edit. The keep-apart half: "Claude requested permissions to use X, but you haven't granted it yet", where X takes at least eight values (`ost_check`, `ost_status`, `ost_debt`, `ost_flag_humans_required`, `ost_ingest_inbox`, `ost_next_work`, `WebFetch`, `WebSearch`). The hardest neighbour is "requested permissions to read from …", which a normaliser that strips paths could fold into that family. This shows the fixture can be built, not that a correct normaliser exists.

**Third definition of done, carried across with its assumption and test**

"One normaliser collapses the read-before-write family and keeps three permission denials apart"

```
npx vitest run test/adapters/friction-signature.test.ts
```

It was written without sight of the repository, so its first red was an absent file. Not re-checked at the merge.

**For a human or a builder:** this node now holds three feasibility beliefs about one signature function, each with its own spec path. They pull against each other on one point. "A mechanical signature groups the redundant records without burying the singleton" counts denials split by tool name as too fine, while "Friction shapes are separable by a mechanical signature" requires them kept apart. Settle that before writing any of the specs.

## History
- 2026-12-27 merged "The transcript adapter rolls near-identical sessions into one record before storing them" into this node and deleted its file — Same mechanism stated twice: the transcript harvester stops writing one record per session and writes one per signature (tool name plus error class) carrying a count and the contributing session ids. Both bodies were read; same place, same key, same output. They became siblings when their parent opportunities were merged today.
- 2026-12-27 merged "The queue groups identical friction shapes into one item with a count" into this node and deleted its file — Same mechanism: at ingest, friction events are keyed on tool name plus normalised error, and one entry per key carries the count and contributing sessions. Same parent, and both rest on whether one signature can collapse repeats without merging different refusals. Both bodies and their assumptions were read.

## 2026-12-27 — correction: two of the three specs here once ran green, and neither is in the repository now

The merge note above says `test/adapters/friction-signature.test.ts` was red on an absent file and was not re-checked. That is out of date. The Instrument Logs beneath this node record `friction-signature-clustering` green on 2026-08-17 and `friction-signature` green on 2026-09-02. So the "Red today" line in the first definition of done is out of date too.

Neither spec is in the product repository's `test/adapters/`, no module in `src/adapters/` is named for a signature, and `ost_ingest_inbox` still captures one record per session. `transcript-rollup.test.ts` is not there either.

**For a builder:** look for this work on an unmerged branch before writing it again. The wider count, 52 greens whose spec is missing, is on "A measured bar is only re-taken when a pass feels like it, so a fix reads as working long after it stopped".
